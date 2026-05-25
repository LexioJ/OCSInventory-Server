# OCS Inventory Server — Admin & Developer Reference

> Derived from direct source code analysis of `OCSInventory-Server`.  
> Intended as a human-readable and AI-readable supplement to the official docs.

---

## Table of Contents

1. [How It Works — The Big Picture](#1-how-it-works--the-big-picture)
2. [The Inventory Request Flow](#2-the-inventory-request-flow)
3. [The CHECKSUM Differential Update System](#3-the-checksum-differential-update-system)
4. [The Data Map (Map.pm)](#4-the-data-map-mappm)
5. [Section Options Reference](#5-section-options-reference)
6. [Field Options Reference](#6-field-options-reference)
7. [The Plugin System](#7-the-plugin-system)
8. [Creating a Server-Side Plugin](#8-creating-a-server-side-plugin)
9. [Package Deployment to Agents](#9-package-deployment-to-agents)
10. [Server Configuration Reference](#10-server-configuration-reference)
11. [Docker Deployment Guide](#11-docker-deployment-guide)
12. [Common Problems and Root Causes](#12-common-problems-and-root-causes)

---

## 1. How It Works — The Big Picture

OCS Inventory is a client-server system. The **agent** (running on Windows, Linux, macOS) collects hardware and software data, compresses it as XML, and sends it to the **server** via HTTP POST. The server parses the XML, compares it to what is already in the database, and writes only what changed.

```
┌─────────────────────────────────────────────────────────────┐
│  Windows Agent                                              │
│                                                             │
│  Core collectors + Drop plugins (VBS/PS1)                   │
│       │                                                     │
│       ▼                                                     │
│  Produces XML inventory → zlib compress → HTTP POST         │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼  POST /ocsinventory
┌─────────────────────────────────────────────────────────────┐
│  Apache + mod_perl (OCS Server)                             │
│                                                             │
│  1. Decompress + parse XML                                  │
│  2. PROLOG: identify device, check session                  │
│  3. INVENTORY: loop over all sections in DATA_MAP           │
│     └─ for each section: check CHECKSUM → update DB        │
│  4. Commit, call post-inventory hooks                       │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
                       MySQL Database
```

The server is entirely **mod_perl based** — all Perl modules are loaded once at Apache startup and stay resident in memory. This is why any change to Perl files requires an Apache restart.

---

## 2. The Inventory Request Flow

Understanding the processing order explains why things work (or don't).

### Apache Startup (happens once)

```
ocsinventory-server.conf loads modules in this order:

1. PerlModule Apache::Ocsinventory::Plugins
   └─ Reads OCS_PLUGINS_CONF_DIR → loads all plugin .conf files
      └─ Each plugin conf loads its Perl modules (including Map.pm)
         └─ Plugin Map.pm files MODIFY %DATA_MAP here

2. PerlModule Apache::Ocsinventory (core)
3. PerlModule Apache::Ocsinventory::Server::Inventory
   └─ Calls _init_map() → reads the now-complete %DATA_MAP
   └─ Calls _get_parser_ForceArray() → builds XML parser config
   └─ Both results are CACHED in memory for the server lifetime
```

**Key consequence:** Plugins must be loaded *before* `Apache::Ocsinventory::Server::Inventory`. The conf file already ensures this. Any change to a plugin file requires an Apache restart.

### Per-Request Flow (every agent check-in)

```
Agent connects → PROLOG exchange
  Server responds with: frequency, packages to deploy, plugin instructions

Agent sends INVENTORY (XML payload)
  │
  ├─ XML decompressed and parsed (ForceArray applied)
  │
  ├─ _context(): Is this device already in hardware table?
  │   YES → EXIST_FL = true  (most common case)
  │   NO  → EXIST_FL = false → INSERT new hardware row
  │
  ├─ _hardware(): Update the hardware table row
  │   └─ Stores agent's CHECKSUM via OR: DB_CHECKSUM = (new | old | 1)
  │
  ├─ for each section in DATA_MAP (where auto=1):
  │   ├─ Does XML contain this section? (CONTENT->{UPPERCASE_SECTION})
  │   │   NO  → skip (unless mandatory=1)
  │   │   YES → continue
  │   │
  │   └─ EXIST_FL=true AND OCS_OPT_INVENTORY_DIFF=1?
  │       YES → _has_changed(section)?
  │               NO  → SKIP ENTIRELY (most common cause of "missing data")
  │               YES → update DB
  │       NO  → always update DB
  │
  └─ Commit transaction → post-inventory hooks
```

---

## 3. The CHECKSUM Differential Update System

This is the most important concept to understand. It is the most common source of confusion when adding plugins.

### What CHECKSUM Is

The agent computes a `CHECKSUM` value by OR-ing together the bitmask of every section that **changed** since the last inventory. It sends this value in `<HARDWARE><CHECKSUM>18208</CHECKSUM></HARDWARE>`.

The server uses this to decide which sections to update:

```perl
# From Data.pm
sub _has_changed {
    my $section = shift;

    # mask=0 → always process (bypasses CHECKSUM entirely)
    return 1 if $DATA_MAP{$section}->{mask} == 0;

    # mask≠0 → only process if agent set this bit
    if ( defined $result->{CONTENT}->{HARDWARE}->{CHECKSUM} ) {
        return $DATA_MAP{$section}->{mask} & $result->{CONTENT}->{HARDWARE}->{CHECKSUM};
    }

    # No CHECKSUM sent → assume everything changed
    return 1;
}
```

### The Two Groups of Sections

| Mask Value | Meaning | Examples |
|---|---|---|
| Non-zero (e.g. 4096) | Core agent tracks this section; only written when agent reports it changed | networks, sounds, storages, cpus, usbdevices |
| **0** | **Always written on every inventory, no CHECKSUM check** | **bios, software, accountinfo, and ALL plugins** |

### Why Drop Plugins Must Use mask = 0

The Windows agent has a fixed set of sections it tracks in its CHECKSUM (hardware, memories, networks, etc.). When you add a drop plugin (VBS/PS1 script), the script sends new XML sections but the **agent has no mask value** for them — the agent does not know what bit to set.

Result: the plugin's section bit is never set in CHECKSUM → `_has_changed()` returns false → the section is **silently skipped every time for existing devices**.

Setting `mask => 0` in your plugin's Map.pm bypasses `_has_changed()` entirely. The section is always processed. This is not a workaround — it is how `bios`, `software`, and `accountinfo` work in core OCS.

### How CHECKSUM Is Stored

```perl
# From Hardware.pm — the server ACCUMULATES (ORs) the checksum
UPDATE hardware SET CHECKSUM = (agent_checksum | DB_checksum | 1)
```

The database CHECKSUM only ever gains bits, it never loses them through normal inventory. Only an admin action (or deleting the device) resets it. This is why deleting a device and re-adding it "fixes" a missing-data problem temporarily — EXIST_FL becomes false, CHECKSUM check is skipped, section is written once, but the problem returns on the next inventory.

### CHECKSUM_MAX_VALUE

```perl
# From Constants.pm — computed at startup as OR of all non-zero masks
sub get_checksum {
    my $checksum;
    for my $section (keys %DATA_MAP) {
        $checksum |= $DATA_MAP{$section}->{mask};  # mask=0 contributes nothing
    }
    return $checksum;
}
```

This value is used when an agent sends **no CHECKSUM at all** — the server treats all tracked sections as changed. Sections with `mask=0` are excluded because they are always processed regardless.

---

## 4. The Data Map (Map.pm)

`Apache/Ocsinventory/Map.pm` is the central registry that tells the server everything about every database table. It defines the hash `%DATA_MAP` which maps XML section names to database tables, their columns, and their behaviour.

### The Relationship: XML → %DATA_MAP → Database

```
Agent XML                   DATA_MAP key          Database table
─────────────               ────────────          ──────────────
<CONTENT>
  <NETWORKS>            →   networks          →   networks
    <MACADDR>…</MACADDR>      fields: MACADDR       column: MACADDR
  </NETWORKS>
  <PLUGINSLIST>         →   pluginslist       →   pluginslist
    <SCRIPTNAME>…         fields: SCRIPTNAME    column: SCRIPTNAME
  </PLUGINSLIST>
</CONTENT>
```

The mapping rule is simple: `uc($data_map_key)` must match the XML element name. The database table name equals the `%DATA_MAP` key (lowercase).

Every table must have:
- `ID` — INT, auto-increment, primary key
- `HARDWARE_ID` — INT, foreign key to `hardware.ID`
- One column per field defined in `fields`

### Where Plugins Extend It

Core sections are defined directly in `Map.pm`. Plugins extend it by modifying the hash from their own `Map.pm` file, loaded before the core server initialises:

```perl
# Plugin Map.pm — adds a new section
$Apache::Ocsinventory::Map::DATA_MAP{mysection} = { ... };

# Plugin Map.pm — patches one field of an existing section
$Apache::Ocsinventory::Map::DATA_MAP{usbdevices}{mask} = 0;
```

---

## 5. Section Options Reference

```perl
$Apache::Ocsinventory::Map::DATA_MAP{mysection} = {
    mask         => 0,
    multi        => 1,
    auto         => 1,
    delOnReplace => 1,
    sortBy       => 'NAME',
    writeDiff    => 1,
    cache        => 0,
    mandatory    => 0,
    fields       => { ... }
};
```

---

### `mask` — integer

Controls CHECKSUM-based differential updates.

| Value | Behaviour |
|---|---|
| `0` | Section is **always processed** regardless of CHECKSUM. Use this for all drop plugins. |
| power of 2 | Section is only processed when the agent sets this bit in its CHECKSUM. Reserved for sections the core agent tracks natively. |

**Rule:** Every section added by a VBS/PS1 drop plugin **must** use `mask => 0`.

The non-zero masks used by core sections:

| Section | Mask |
|---|---|
| hardware | 1 |
| memories | 4 |
| slots | 8 |
| registry | 16 |
| controllers | 32 |
| monitors | 64 |
| ports | 128 |
| storages | 256 |
| drives | 512 |
| inputs | 1024 |
| modems | 2048 |
| networks | 4096 |
| printers | 8192 |
| sounds | 16384 |
| videos | 32768 |
| virtualmachines | 131072 |
| cpus | 262144 |
| sim | 524288 |
| batteries | 1048576 |
| usbdevices | 2097152 |

---

### `multi` — 0 or 1

Whether this section produces one row per device (`0`) or many rows (`1`).

| Value | Behaviour | Example |
|---|---|---|
| `1` | Multiple rows. XML element is forced into an array by the parser. `HARDWARE_ID` links each row to the device. | networks (one row per NIC) |
| `0` | Single row. XML element parsed as a single hash. | bios (one record per machine) |

Also controls XML parsing: sections with `multi => 1` are automatically added to `ForceArray` at startup, ensuring correct parsing even when the agent reports only one item.

---

### `auto` — 0 or 1

Whether the generic inventory handler processes this section.

| Value | Behaviour |
|---|---|
| `1` | Handled automatically by the framework. Use this for all plugins. |
| `0` | Requires a dedicated Capacities module (e.g. download_history). |

Always set to `1` for plugin sections.

---

### `delOnReplace` — 0 or 1

Whether existing rows are deleted before inserting new inventory data.

| Value | Behaviour |
|---|---|
| `1` | `DELETE FROM table WHERE HARDWARE_ID=?` before inserting. Stale data is removed. |
| `0` | Rows are appended. Old data is never removed automatically. |

Almost always `1`. Without it, removed items (a disconnected USB device, an uninstalled program) persist in the database forever.

**Interaction with `writeDiff`:** When `writeDiff=1` and `OCS_OPT_INVENTORY_WRITE_DIFF=1`, `delOnReplace` is not used — `writeDiff` handles both insertion and removal of individual rows.

---

### `sortBy` — string (field name)

The column used in `ORDER BY` when reading existing rows for diff comparison.

```perl
sortBy => 'SERIAL',    # good for USB devices — serials are unique
sortBy => 'NAME',      # good for software or named items
sortBy => 'MACADDR',   # good for network interfaces
```

Must match one of the field names in `fields`. Only affects the accuracy of `writeDiff` row-matching. Choose a field that uniquely identifies a row within a device's dataset.

---

### `writeDiff` — 0 or 1

Controls whether the server does a row-level diff instead of full delete-and-replace.

| Value | Behaviour | Trade-off |
|---|---|---|
| `0` | Delete all rows, re-insert everything from XML on every inventory. | Simple, slightly more DB writes. |
| `1` | Compare XML rows vs DB rows. Only INSERT new rows, DELETE removed rows. | Fewer DB writes, more server-side CPU. |

`writeDiff => 1` requires `OCS_OPT_INVENTORY_WRITE_DIFF=1` in the server config. If that setting is off, the server falls back to full replace regardless of this flag.

Best used when a section has many rows that rarely change (e.g. software inventory).

---

### `cache` — 0 or 1

Whether a companion cache table is maintained for distinct value lookup.

| Value | Behaviour |
|---|---|
| `0` | No cache. Use this for all plugin sections. |
| `1` | A `<section>_<fieldname>_cache` table must exist. Maintained by the server. Used by the GUI for multi-criteria searches. |

Leave at `0` for plugins unless you are also adding GUI search integration.

---

### `mandatory` — 0 or 1

Whether the section is processed even when absent from the XML.

| Value | Behaviour |
|---|---|
| `0` | Skip section if agent sends no data for it (normal). |
| `1` | Always process, even if XML has no matching element. Useful to clear stale DB rows when an agent feature is disabled. |

---

## 6. Field Options Reference

Each entry under `fields` is a hash of zero or more options:

```perl
fields => {
    SIMPLE_FIELD  => {},                        # no options — just store the value
    CACHED_FIELD  => { cache    => 1 },
    FILTERED      => { filter   => 1 },
    COMPUTED      => { noXml    => 1 },
    TRANSIENT     => { noSql    => 1 },
    WITH_DEFAULT  => { fallback => 'Unknown' },
}
```

---

### `cache => 1`

Maintains a `<section>_<fieldname>_cache` table of distinct values seen across all devices. Requires `cache => 1` at the section level and the companion table to exist in the database. Used to power GUI drop-down filters. Not needed for plugins.

---

### `filter => 1`

Marks the field as subject to the inventory filter system. Only active when `OCS_OPT_INVENTORY_FILTER_ENABLED=1`. Allows admins to define rules that reject or rewrite field values before they reach the database. Useful for sanitising agent-reported data.

---

### `noXml => 1`

The field is written to the database but **never read from the XML**. Used for columns computed or set server-side (e.g. a `LASTSEEN` timestamp) rather than reported by the agent.

---

### `noSql => 1`

The field is read from the XML but **never written to the database**. Used for transient fields needed only during processing logic, or fields that control behaviour but should not be persisted.

---

### `fallback => 'value'`

The default value stored when the agent sends no data for this field. Without a fallback, a missing field stores an empty string `''`.

```perl
VERSION  => { fallback => '0.0'     },
LANGUAGE => { fallback => 'Unknown' },
STATUS   => { fallback => 'OK'      },
```

---

### `type => <reference>`

Maps the field to a normalisation table (`type_<section>_<field>`). The raw string value is replaced with an integer ID before storage. Used internally by the core framework for deduplication. Not used in plugin sections.

---

## 7. The Plugin System

OCS Inventory's plugin system allows adding new inventory sections, new request handlers, and new processing hooks without touching any core file.

### Directory Structure

```
$OCS_PLUGINS_CONF_DIR/
└── myplugin.conf           ← Apache PerlModule directives (loaded at startup)

$OCS_PLUGINS_PERL_DIR/
└── Apache/
    └── Ocsinventory/
        └── Plugins/
            └── Myplugin/
                ├── Map.pm  ← extends %DATA_MAP
                └── Main.pm ← registers handlers (optional)
```

### How Plugins Are Loaded

1. `ocsinventory-server.conf` loads `Apache::Ocsinventory::Plugins`
2. That module reads `$OCS_PLUGINS_CONF_DIR` and includes every `.conf` file it finds
3. Each `.conf` file contains `PerlModule` directives that load the plugin's Perl code
4. Plugin `Map.pm` files run at load time and modify `%DATA_MAP`
5. Only after all plugins are loaded does the core server read `%DATA_MAP` via `_init_map()`

### The OPTIONS_STRUCTURE — Handler Registration

Plugins that need to do more than add a data section register themselves in the global `@OPTIONS_STRUCTURE` array. This is how the server knows which functions to call at each stage.

```perl
push @{$Apache::Ocsinventory::OPTIONS_STRUCTURE}, {
    'NAME'                 => 'MYPLUGIN',
    'HANDLER_PROLOG_READ'  => \&my_prolog_read,   # called before reading prolog
    'HANDLER_PROLOG_RESP'  => \&my_prolog_resp,   # called when building prolog response
    'HANDLER_PRE_INVENTORY'  => \&my_pre_inv,     # called before processing inventory
    'HANDLER_POST_INVENTORY' => \&my_post_inv,    # called after inventory is stored
    'REQUEST_NAME'         => 'MYPLUGIN',         # handles <QUERY>MYPLUGIN</QUERY>
    'HANDLER_REQUEST'      => \&my_handler,       # custom request handler
    'HANDLER_DUPLICATE'    => \&my_duplicate,     # called when a device is merged
    'TYPE'                 => OPTION_TYPE_SYNC,   # SYNC or ASYNC
    'XML_PARSER_OPT'       => {
        'ForceArray' => ['MYXMLELEMENT']          # additional ForceArray entries
    }
};
```

Set any handler to `undef` if not needed.

| Type constant | Meaning |
|---|---|
| `OPTION_TYPE_SYNC` | Only called when an inventory is also being processed |
| `OPTION_TYPE_ASYNC` | Called on every agent connection (prolog + inventory) |

### Handler Return Values

| Handler | Return to continue | Return to abort |
|---|---|---|
| `HANDLER_PROLOG_READ` | `PROLOG_CONTINUE` | `PROLOG_STOP` |
| `HANDLER_PRE_INVENTORY` | `INVENTORY_CONTINUE` | `INVENTORY_STOP` |
| `HANDLER_POST_INVENTORY` | `1` | — |

### The CURRENT_CONTEXT

Every handler function has access to the current request state:

```perl
$Apache::Ocsinventory::CURRENT_CONTEXT{APACHE_OBJECT}  # Apache request object
$Apache::Ocsinventory::CURRENT_CONTEXT{DBI_HANDLE}     # database handle
$Apache::Ocsinventory::CURRENT_CONTEXT{DEVICEID}       # agent's device ID string
$Apache::Ocsinventory::CURRENT_CONTEXT{DATABASE_ID}    # device's integer ID in hardware table
$Apache::Ocsinventory::CURRENT_CONTEXT{XML_ENTRY}      # parsed XML as Perl data structure
$Apache::Ocsinventory::CURRENT_CONTEXT{EXIST_FL}       # 1 if device already in DB, 0 if new
$Apache::Ocsinventory::CURRENT_CONTEXT{LOCK_FL}        # 1 if device is locked
```

---

## 8. Creating a Server-Side Plugin

A minimal plugin for a new drop plugin section requires exactly two files.

### File 1: `myplugin.conf` → `$OCS_PLUGINS_CONF_DIR/`

```apache
PerlModule Apache::Ocsinventory::Plugins::Myplugin::Map
```

If the plugin also registers handlers:

```apache
PerlModule Apache::Ocsinventory::Plugins::Myplugin::Map
PerlModule Apache::Ocsinventory::Plugins::Myplugin::Main
```

### File 2: `Map.pm` → `$OCS_PLUGINS_PERL_DIR/Apache/Ocsinventory/Plugins/Myplugin/Map.pm`

```perl
package Apache::Ocsinventory::Plugins::Myplugin::Map;

use strict;
use Apache::Ocsinventory::Map;

$Apache::Ocsinventory::Map::DATA_MAP{myplugin} = {
    mask         => 0,        # always 0 for drop plugins
    multi        => 1,        # 1 = multiple rows per device
    auto         => 1,        # 1 = handled by generic framework
    delOnReplace => 1,        # 1 = remove stale rows on each inventory
    sortBy       => 'NAME',   # used for writeDiff row matching
    writeDiff    => 0,        # 0 = simple delete+replace (fine for small sections)
    cache        => 0,        # 0 = no cache table needed
    fields => {
        NAME        => {},
        VERSION     => { fallback => '' },
        DESCRIPTION => {},
        STATUS      => { fallback => 'Unknown' },
    }
};

1;
```

### Required Database Table

```sql
CREATE TABLE myplugin (
    ID          INT(11)      NOT NULL AUTO_INCREMENT,
    HARDWARE_ID INT(11)      NOT NULL,
    NAME        VARCHAR(255) DEFAULT NULL,
    VERSION     VARCHAR(255) DEFAULT NULL,
    DESCRIPTION VARCHAR(255) DEFAULT NULL,
    STATUS      VARCHAR(255) DEFAULT NULL,
    PRIMARY KEY (ID),
    KEY HARDWARE_ID (HARDWARE_ID)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### Patching an Existing Core Section

To change a single property of a core section without replacing its entire definition:

```perl
# Fix: Windows drop plugin doesn't set usbdevices bit in CHECKSUM
$Apache::Ocsinventory::Map::DATA_MAP{usbdevices}{mask}   = 0;

# Optional: improve diff accuracy by sorting on the most unique field
$Apache::Ocsinventory::Map::DATA_MAP{usbdevices}{sortBy} = 'SERIAL';
```

### A Complete Plugin with Handlers (`Main.pm`)

```perl
package Apache::Ocsinventory::Plugins::Myplugin::Main;

use strict;

BEGIN {
    if ($ENV{OCS_MODPERL_VERSION} == 1) {
        require Apache::Ocsinventory::Server::Modperl1;
        Apache::Ocsinventory::Server::Modperl1->import();
    } elsif ($ENV{OCS_MODPERL_VERSION} == 2) {
        require Apache::Ocsinventory::Server::Modperl2;
        Apache::Ocsinventory::Server::Modperl2->import();
    }
}

use Apache::Ocsinventory::Server::System;
use Apache::Ocsinventory::Server::Communication;
use Apache::Ocsinventory::Server::Constants;

push @{$Apache::Ocsinventory::OPTIONS_STRUCTURE}, {
    'NAME'                   => 'MYPLUGIN',
    'HANDLER_PROLOG_READ'    => undef,
    'HANDLER_PROLOG_RESP'    => undef,
    'HANDLER_PRE_INVENTORY'  => undef,
    'HANDLER_POST_INVENTORY' => \&myplugin_post_inventory,
    'REQUEST_NAME'           => undef,
    'HANDLER_REQUEST'        => undef,
    'HANDLER_DUPLICATE'      => undef,
    'TYPE'                   => OPTION_TYPE_SYNC,
    'XML_PARSER_OPT'         => { 'ForceArray' => [] }
};

sub myplugin_post_inventory {
    my $dbh      = $Apache::Ocsinventory::CURRENT_CONTEXT{DBI_HANDLE};
    my $deviceId = $Apache::Ocsinventory::CURRENT_CONTEXT{DATABASE_ID};
    my $xml      = $Apache::Ocsinventory::CURRENT_CONTEXT{XML_ENTRY};

    # example: read a value from the XML and do something with it
    # my $value = $xml->{CONTENT}->{MYPLUGIN}->{SOMEFIELD};

    return 1;
}

1;
```

---

## 9. Package Deployment to Agents

OCS has a built-in mechanism to push files to agents. It is **pull-based** — the server queues a deployment instruction and the agent downloads the file on its next check-in.

### How It Works

```
1. Admin creates a package in ocsreports and assigns it to computers/groups
   └─ Stored in: download_enable table

2. Agent sends PROLOG request
   └─ Server responds with package metadata:
      <OPTION>
        <NAME>DOWNLOAD</NAME>
        <PARAM TYPE="PACK"
               ID="1234567890"
               PACK_LOC="https://ocs-server/download/1234567890"
               POSTCMD="powershell.exe -File plugin.ps1"
               FORCE="0" />
      </OPTION>

3. Agent downloads file from PACK_LOC

4. Agent executes POSTCMD after successful download

5. Agent reports success/failure in next inventory:
   <DOWNLOAD><HISTORY><PACKAGE ID="1234567890" /></HISTORY></DOWNLOAD>

6. Server records result in download_history table
   └─ Package will not be re-sent to this device (unless FORCE=1)
```

### Enabling Package Deployment

```apache
# In ocsinventory-server.conf or DB config table:
PerlSetEnv OCS_OPT_DOWNLOAD 1
```

The agent also needs its download feature enabled in `ocsinventory.ini`.

### URL Substitution

In `PACK_LOC` and `INFO_LOC`, two placeholders are replaced at runtime:
- `$IP$` → replaced with the server's IP address from `download_servers` table
- `$NAME$` → replaced with the server's hostname

### Key Database Tables

| Table | Purpose |
|---|---|
| `download_enable` | Links packages to hardware IDs or groups — the deployment queue |
| `download_history` | Records which packages have been successfully deployed to which device |
| `download_servers` | Server addresses used for `$IP$`/`$NAME$` substitution |
| `devices` | Tracks per-device deployment state (SCHEDULE, FORCE, POSTCMD flags) |

### Deploying a PS1 Plugin Script

Set the `POSTCMD` in the package to place the script in the agent's plugin directory:

```powershell
powershell.exe -ExecutionPolicy Bypass -Command "Copy-Item plugin.ps1 'C:\Program Files\OCS Inventory Agent\Plugins\'"
```

Once deployed, the agent picks up the new plugin script on its next run without any reinstallation.

---

## 10. Server Configuration Reference

Configuration is set via `PerlSetEnv` in the Apache conf. Settings in the `config` database table override the Apache conf (unless `OCS_OPT_OPTIONS_NOT_OVERLOADED=1`).

### Core Settings

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_LOGLEVEL` | `0` | Enable server-side logging to `OCS_OPT_LOGPATH` |
| `OCS_OPT_LOGPATH` | `/var/log/ocsinventory-server` | Log directory (must be writable) |
| `OCS_OPT_FREQUENCY` | `0` | Inventory validity in days (0 = always accept) |
| `OCS_OPT_PROLOG_FREQ` | `12` | How often agents check in, in hours |
| `OCS_OPT_INVENTORY_ON_STARTUP` | `0` | Force inventory when agent service starts |
| `OCS_OPT_OPTIONS_NOT_OVERLOADED` | `0` | Prevent DB config from overriding Apache conf |
| `OCS_OPT_COMPRESS_TRY_OTHERS` | `1` | Accept compression formats beyond raw zlib |
| `OCS_OPT_TRUSTED_IP` | `127.0.0.1` | IPs allowed to submit inventory without session |

### Inventory Differential Update Settings

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_INVENTORY_DIFF` | `1` | Use CHECKSUM to skip unchanged sections (lower DB load). Disable to always rewrite everything. |
| `OCS_OPT_INVENTORY_WRITE_DIFF` | `1` | Row-level diff within sections (more CPU on server, fewer DB writes). Requires `writeDiff=1` in section definition. |
| `OCS_OPT_INVENTORY_TRANSACTION` | `1` | Wrap each inventory in a DB transaction |
| `OCS_OPT_INVENTORY_CACHE_ENABLED` | `1` | Maintain cache tables for GUI multi-criteria search |
| `OCS_OPT_INVENTORY_CACHE_REVALIDATE` | `7` | Days between full cache rebuilds |
| `OCS_OPT_INVENTORY_CACHE_KEEP` | `1` | Keep historical values in cache even if no device currently has them |

### Duplicate Detection

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_AUTO_DUPLICATE_LVL` | `15` | Bitmask of criteria used to detect duplicate devices (name, IP, MAC, serial, etc.) |
| `OCS_OPT_TRACE_DELETED` | `0` | Keep a history log when devices are removed or merged |
| `OCS_OPT_LOCK_REUSE_TIME` | `600` | Seconds before a stale device lock is released |

### Package Deployment Settings

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_DOWNLOAD` | `0` | **Master switch** — must be `1` to enable deployment |
| `OCS_OPT_DOWNLOAD_PERIOD_LENGTH` | `10` | Number of download cycles per period |
| `OCS_OPT_DOWNLOAD_CYCLE_LATENCY` | `60` | Seconds between download cycles (bandwidth control) |
| `OCS_OPT_DOWNLOAD_FRAG_LATENCY` | `60` | Seconds between fragment downloads |
| `OCS_OPT_DOWNLOAD_PERIOD_LATENCY` | `60` | Seconds between periods |
| `OCS_OPT_DOWNLOAD_TIMEOUT` | `7` | Days before agent gives up and reports ERR_TIMEOUT |
| `OCS_OPT_DOWNLOAD_EXECUTION_TIMEOUT` | `120` | Minutes before agent kills a hung post-command |
| `OCS_OPT_DOWNLOAD_GROUPS_TRACE_EVENTS` | `1` | Track group-assigned package events per device |

### Security and Filtering

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_SECURITY_LEVEL` | `0` | Authentication level (0 = none, 1 = basic auth) |
| `OCS_OPT_INVENTORY_SESSION_ONLY` | `0` | Require a PROLOG session before accepting inventory |
| `OCS_OPT_PROLOG_FILTER_ON` | `0` | Enable prolog-stage filter hooks |
| `OCS_OPT_INVENTORY_FILTER_ON` | `0` | Enable inventory-stage filter hooks |
| `OCS_OPT_INVENTORY_FILTER_ENABLED` | `0` | Enable the field-level `filter` option in section definitions |
| `OCS_OPT_INVENTORY_FILTER_FLOOD_IP` | `0` | Rate-limit new device registrations per IP |
| `OCS_OPT_INVENTORY_FILTER_FLOOD_IP_CACHE_TIME` | `300` | Window in seconds for flood detection |
| `OCS_OPT_DATA_FILTER` | `0` | Strip specific HARDWARE fields before storage |

### Groups and IP Discovery

| Setting | Default | Description |
|---|---|---|
| `OCS_OPT_ENABLE_GROUPS` | `1` | Enable computer group feature |
| `OCS_OPT_GROUPS_CACHE_REVALIDATE` | `43200` | Seconds between group membership recalculation |
| `OCS_OPT_GROUPS_CACHE_OFFSET` | `43200` | Random offset to stagger group recalculation across devices |
| `OCS_OPT_IPDISCOVER` | `2` | Number of agents per subnet assigned to discover network neighbours |
| `OCS_OPT_IPDISCOVER_MAX_ALIVE` | `14` | Days before an ipdiscover agent is considered dead |
| `OCS_OPT_IPDISCOVER_LATENCY` | `100` | Milliseconds between ARP requests |

### Plugin Paths (Required)

| Setting | Description |
|---|---|
| `OCS_PLUGINS_PERL_DIR` | Root directory where plugin Perl modules are installed |
| `OCS_PLUGINS_CONF_DIR` | Directory containing plugin `.conf` files |

---

## 11. Docker Deployment Guide

### Finding Plugin Paths in the Container

```bash
# Find the installed Perl module path
docker exec <container> find / -name "Map.pm" -path "*/Ocsinventory/*" 2>/dev/null

# Find the plugin directories from the Apache config
docker exec <container> grep -r "OCS_PLUGINS" /etc/apache2/ 2>/dev/null
```

### Deploying a Plugin via docker-compose Volumes

```yaml
services:
  ocsinventory:
    image: ocsinventory/ocsinventory-server:latest
    volumes:
      # Plugin Apache conf snippet
      - ./plugins/conf/myplugin.conf:/path/to/plugins/conf/myplugin.conf:ro

      # Plugin Perl module (directory structure must match package name)
      - ./plugins/perl/Apache/Ocsinventory/Plugins/Myplugin/Map.pm:/path/to/plugins/perl/Apache/Ocsinventory/Plugins/Myplugin/Map.pm:ro
```

After adding volumes, restart the container:

```bash
docker compose restart ocsinventory
```

### Recommended Repository Structure for Managing Plugins

```
your-repo/
├── docker-compose.yml
├── plugins/
│   ├── conf/
│   │   ├── usbdevices.conf
│   │   └── myplugin.conf
│   └── perl/
│       └── Apache/
│           └── Ocsinventory/
│               └── Plugins/
│                   ├── Usbdevices/
│                   │   └── Map.pm
│                   └── Myplugin/
│                       └── Map.pm
└── sql/
    └── myplugin_schema.sql
```

This keeps all customisations under version control and outside the container image, so OCS upgrades do not affect your plugins.

### Verifying a Plugin Loaded Correctly

```bash
# Check Apache error log for load-time errors
docker logs <container> 2>&1 | grep -i "myplugin\|error\|can't locate"

# Confirm the table is being written to after an agent check-in
docker exec <db-container> mysql -u ocs -p ocs_db \
  -e "SELECT COUNT(*) FROM myplugin;"
```

---

## 12. Common Problems and Root Causes

### Plugin data is collected by agent but never stored in DB

**Cause:** The server-side `Map.pm` plugin file is not loaded. The `%DATA_MAP` has no entry for the section, so the server silently ignores the XML element.

**Check:** Does the section exist in `%DATA_MAP` at runtime?  
**Fix:** Ensure the plugin `.conf` and `Map.pm` files are in the correct directories and Apache has been restarted.

---

### Plugin data stored on first inventory, then never updated again

**Cause:** The section uses a non-zero `mask` value. On the first inventory the device is new (`EXIST_FL=false`) so the CHECKSUM check is skipped. On all subsequent inventories the device exists and `_has_changed()` returns false because the agent never sets that bit in its CHECKSUM.

**Fix:** Set `mask => 0` in the plugin's Map.pm.

---

### Deleting the device from the DB "fixes" missing data temporarily

**Cause:** Same as above. Deleting the device resets `EXIST_FL` to false for the next inventory, bypassing the CHECKSUM check once. The problem returns on the second inventory.

**Fix:** `mask => 0`.

---

### Data is stored but stale rows from previous inventories remain

**Cause:** `delOnReplace => 0` or `writeDiff => 1` with `OCS_OPT_INVENTORY_WRITE_DIFF=0`.

**Fix:** Set `delOnReplace => 1`. If using `writeDiff => 1`, ensure `OCS_OPT_INVENTORY_WRITE_DIFF=1` is set.

---

### Only the first item of a multi-value section is stored

**Cause:** The XML element is not in `ForceArray`. When `multi=1` is set, the element should be added automatically at startup — but only if the plugin's `Map.pm` is loaded *before* `Apache::Ocsinventory::Server::Inventory`. If the plugin loads after, `_get_parser_ForceArray()` has already run without the new section.

**Fix:** Verify the plugin `.conf` is in `OCS_PLUGINS_CONF_DIR` and loaded via `Apache::Ocsinventory::Plugins`, which runs before `Inventory`. Restart Apache.

---

### Apache fails to start after adding a plugin

**Cause:** Syntax error in the plugin Perl file, wrong package name, or module not found (wrong directory structure vs. package name).

**Check:**
```bash
docker logs <container> 2>&1 | grep -i "error\|can't locate\|compilation"
```

The package name in the `.pm` file must exactly match its path under `OCS_PLUGINS_PERL_DIR`:

```
File: .../Plugins/Myplugin/Map.pm
Package: Apache::Ocsinventory::Plugins::Myplugin::Map   ← must match
```

---

### Package deployment not working

**Cause 1:** `OCS_OPT_DOWNLOAD` is `0` (default). Set it to `1`.  
**Cause 2:** Agent-side download is disabled in `ocsinventory.ini`.  
**Cause 3:** Package assigned in ocsreports but `download_enable` table has no matching row for the device's `HARDWARE_ID`.

---

*This document was compiled from direct source code analysis of `OCSInventory-Server`. All behaviour described is derived from reading `Map.pm`, `Data.pm`, `Update.pm`, `Hardware.pm`, `Inventory.pm`, `System.pm`, `Plugins.pm`, `Download.pm`, `Config.pm`, and related modules.*
