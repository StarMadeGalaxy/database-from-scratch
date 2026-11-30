# Database from scratch

A small database written in C as a university project in 2022. I built it to learn how a database stores records on disk, parses commands and works with memory.

The database stores postal package records in a custom binary file format (`.idb`). It has a command-line interface, a small GUI for registering packages, and a console Snake game.

This is an unfinished learning project, not a database for real or important data.

## Features

- Create, open and switch between database files.
- Insert package records and print all stored records.
- Fixed-size row serialization, a page cache and cursor-based row access.
- Save cached pages to disk when closing or switching databases.
- Register packages through a GUI built with raylib and raygui.
- Play Snake from the command line.

## Build and run

The supplied build scripts target 64-bit Windows and the Microsoft C compiler (MSVC). Linux support was started but is incomplete; macOS is not supported.

Install Visual Studio 2022 or its Build Tools with the C++ desktop development workload. Open the **x64 Native Tools Command Prompt for VS 2022** and run:

```bat
git clone https://github.com/StarMadeGalaxy/database-from-scratch.git
cd database-from-scratch\code
build.bat
cd ..\build
copy /Y ..\thirdparty\raylib\bin\raylib.dll .
database_entry_point.exe
```

The build script compiles the database, the GUI and the Snake console renderer. The raylib headers, import library and DLL, and the raygui headers are included in [thirdparty](thirdparty/).

You can also use `code\run.bat` from the `code` directory. The optional `shell.bat` script has a hard-coded Visual Studio Community installation path.

These build instructions are based on the checked-in scripts; a fresh Windows build has not been verified.

## Commands

The application starts with the `ilyuk_db>` prompt. No database is loaded initially.

### Database commands

| Command | Description |
| --- | --- |
| `READ <filename>.idb` | Open an existing database or create a new one. Closes the previous database first, if one is open. |
| `INSERT <id> <package_name> <street_name>` | Append a package record to the current database. |
| `SELECT` | Print every record in insertion order. |

Use uppercase database commands and lowercase `.idb` extensions. Do not include the angle brackets in actual commands. The parser splits input on spaces, so filenames, package names and street names cannot contain spaces in the CLI. Use underscores instead. Keep text fields at most 64 bytes each and IDs between 0 and 2,147,483,647; input validation is incomplete.

Example session (commands only):

```text
READ packages.idb
INSERT 0 Books Lenin_Street
INSERT 1 Electronics Park_Street
SELECT
$exit
```

To read the records again, restart the application, run `READ packages.idb` and then `SELECT`.

**Important:** use a new test file and keep the example small. Changes are written on normal database close, not after every insert. The current file format has a row-count bug for larger files (see below).

### Meta commands

| Command | Description |
| --- | --- |
| `$help` | Print the command list. |
| `$cls` | Clear the Windows console. |
| `$gui_start` | Open the package registration window. |
| `$ilyuk_game` | Start the console Snake game. |
| `$exit` | Close the current database, save cached pages and exit. Open a database first to avoid a known crash. |

The executable also accepts `--help`, which prints help and then starts the interactive prompt.

The built-in help mentions `$clear` for Linux, but this command is not implemented.

## Graphical interface

First open a database from the command line:

```text
READ packages.idb
$gui_start
```

Enter a package name and street name, then click **Register package**. The GUI uses the same INSERT execution code as the command line. The first generated ID is 0; subsequent IDs are based on the last stored row's ID plus 1, not the maximum ID in the table.

Close the window or press Esc to return to the command line. Use `SELECT` to view the records and `$exit` to save and quit.

The S/M/L package size selector, Add office, Add street and Office status controls are unfinished. Package size is not stored, and the three panels have no database operations behind them. There is no GUI for opening files or browsing stored rows.

The GUI has unsafe text-field handling in the current implementation. Use short text only (less than 64 bytes).

## Snake

Run `$ilyuk_game` to start the game. Use W, A, S and D to move and Esc to return to the database prompt. The console renderer is built as a separate DLL. This was another experiment from the same university project.

## How the database works

The main loop reads a command, parses it into a `Statement`, and executes that statement. Commands starting with `$` are handled separately.

Each database file contains a single table with a fixed schema:

| Field | Storage |
| --- | --- |
| ID | 8-byte unsigned integer |
| Package name | 65 bytes, including the null terminator |
| Street name | 65 bytes, including the null terminator |

A serialized row occupies 138 bytes. The pager uses 4 KiB pages, with 29 rows per page and a maximum of 100 cached pages (a nominal capacity of 2,900 rows). The actual safe capacity is lower because of the file format bug below.

INSERT appends a row through a cursor; SELECT walks the table from the beginning. Pages are loaded on demand and cached in memory. Full pages are written as 4 KiB blocks, and the final partial page is written only up to its last row.

This is a custom binary format, not a SQLite file or a SQL-compatible database.

### Source layout

| File or directory | Purpose |
| --- | --- |
| [database_entry_point.c](code/database_entry_point.c) | Main command loop |
| [database_repl.c](code/database_repl.c), [getline.h](code/getline.h) | Console input and help |
| [database_meta_commands.c](code/database_meta_commands.c) | Meta commands |
| [database_statement.c](code/database_statement.c) | Parsing and executing READ, INSERT and SELECT |
| [database_pager.c](code/database_pager.c) | File I/O and page cache |
| [database_cursor.c](code/database_cursor.c) | Row navigation and access |
| [database_package_row.c](code/database_package_row.c), [database_package_table.c](code/database_package_table.c) | Row serialization and table lifecycle |
| [database_gui/](code/database_gui/) | raylib/raygui interface |
| [snake_game/](code/snake_game/) | Snake logic and console renderer |
| [laboratory_work/](code/laboratory_work/) | Postal package and office data structures |
| [database_btree.c](code/database_btree.c) | Placeholder for a B-tree; not implemented |

The database uses a unity build: the entry point includes most implementation files directly. The GUI is compiled separately to avoid conflicts between Windows headers and raylib.

## Known bugs and limitations

The following issues were found by reading the source code. They have not been reproduced in a Windows runtime test.

| Issue | Details |
| --- | --- |
| Exit without a database | `$exit` calls `db_close(NULL)`, which dereferences a null pointer. ([meta commands](code/database_meta_commands.c), [table](code/database_package_table.c)) |
| Wrong row count after reopening | `db_open()` divides the file size by the row size, ignoring unused bytes in each full page. For example, 58 rows occupy two full 4 KiB pages; reopening reports 59 rows. This can produce garbage records and incorrect append positions. ([table](code/database_package_table.c), [pager](code/database_pager.c)) |
| Filename buffer overflow | READ allocates `strlen(filename)` bytes but copies the terminating null byte too. ([statements](code/database_statement.c)) |
| Weak input validation | `atoi()` accepts non-numeric or partially numeric IDs; out-of-range conversion is unsafe. Duplicate IDs are allowed. Command prefixes and extra arguments may be accepted accidentally (e.g. `SELECT anything` prints all rows). The CLI also accepts 65-byte strings despite needing space for a terminator. ([statements](code/database_statement.c)) |
| GUI buffer overflow / missing terminators | The GUI passes a text size of 128 to 65-byte buffers. Its row copies can also leave 64-byte strings without a null terminator. ([GUI](code/database_gui/database_raylib_gui.c)) |
| Table capacity not handled | The INSERT code does not check `TABLE_MAX_ROWS`. An insert beyond the page limit terminates the entire program instead of returning the table-full error, potentially losing unsaved rows. ([statements](code/database_statement.c), [pager](code/database_pager.c)) |
| Data loss and file validation | No transactions or crash recovery. Pages are flushed on close, so abnormal termination may lose changes. Existing files are not checked for valid database contents or record alignment; arbitrary or damaged files can produce invalid records or unsafe reads. ([pager](code/database_pager.c), [table](code/database_package_table.c)) |
| Console input and cursor handling | End-of-file is not handled safely; the custom getline can hang or misread input. Cursor row numbers are unsigned, so moving before the first row can wrap around, and moving back from the end does not reset the end flag. ([getline](code/getline.h), [REPL](code/database_repl.c), [cursor](code/database_cursor.c)) |
| Snake | Collision detection returns an uninitialized result when there is no collision; the map allocation uses the size of a pointer instead of a map element and cleanup leaks the map structure. ([logic](code/snake_game/code/snake_logic.c), [map](code/snake_game/code/snake_map.c)) |

## What is missing / what to improve

- Fix memory safety, input validation, row counting and error handling first.
- Store the row count or page metadata explicitly in the file format; add a format version and file validation.
- Add tests for opening, inserting, saving and reopening databases across page boundaries.
- Implement B-tree indexing, unique IDs, search, UPDATE and DELETE.
- Add support for multiple tables, configurable schemas and proper query parsing. There are no WHERE clauses, joins or general SQL support at the moment.
- Add transactions, reliable persistence and recovery before using the database for anything important.
- Finish the GUI and separate it, the Snake game and the platform-specific code from the database core.
- Clean up the build system and complete the Linux port. The current repository has Windows batch scripts only and no automated test suite.

