# tablex

tablex is a fast, native, cross-platform database client written in Rust with GPUI and GPUI Kit. It is one app for macOS, Windows and Linux that brings browsing, querying, editing and comparing data into a single workspace, and it is built to stay responsive on large tables. Results travel as Apache Arrow from the database driver to a virtualized grid, so scrolling stays smooth.

The macOS build is the primary one; the Windows and Linux builds are previews.

## Databases

PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, DuckDB, ClickHouse, MongoDB and Redis. Each database has its own driver plugin, which the app downloads, verifies and loads at run time from its Driver Manager, so the app itself stays small.

![tablex with a SQL editor, query results and the connection tree](preview0.png)

## Work with your data

- A connection tree with folders, bookmarks, search, row counts and sizes, SSH tunnels, and production safeguards such as read-only connections and confirmations.
- A data grid with in-place editing, staged changes that you review and apply or discard, filters, cell and row detail panes, copy and export.
- SQL and MongoDB editors with syntax highlighting, completion, saved scripts and a query history across every connection.
- CSV, JSON and Parquet files opened as tables.
- Tabs, split panes with drag and drop, and a command palette that reaches every action from the keyboard.
- Dark and light themes, and an interface available in English and Vietnamese.

## MongoDB documents

Collections open in the same grid, or as a list of documents with each document shown as formatted JSON in the shell or canonical form. Filter and sort with MongoDB queries and move through documents from the keyboard.

![A MongoDB collection shown as a document list with the selected document in JSON](preview1.png)

## Diagrams

Open a diagram of a schema or database to see tables, columns and the relationships between them. Zoom, search for a table or column, choose which columns to show, and export the result.

![A database diagram of ten tables and their relationships](preview2.png)

## Compare data and schemas

Compare Data matches the rows of two tables, on the same or on different connections, by primary key or by key columns you choose. The result lists the rows that are different, only in the source and only in the target. Check the rows you want and preview, copy, save or open the statements that make the target match the source, or run them after a review step. They run in one transaction; when a target table uses a storage engine that cannot roll back, such as MyISAM, tablex warns before anything runs.

Schema Compare lists the differences in tables, views, indexes and keys and gives the statements that make the target schema match. PostgreSQL, SQL Server, SQLite and DuckDB apply them in one transaction. MySQL, MariaDB and ClickHouse cannot roll back schema changes, so there the statements run one at a time and the ones that ran before a failure stay applied.

![Compare Data listing different rows and rows only in the source or the target](preview3.png)

## Assistant and MCP server

An optional assistant reads the schema and runs queries with the access you give each connection; every statement that changes data asks first. It works with Anthropic, OpenAI, OpenAI-compatible servers and Ollama. A standalone MCP server exposes your saved connections to other tools, with the same per-connection access rules.

## More

Data transfer between connections, import and export, backup and restore, user and privilege management, a process list, and update notices with background downloads.

The project is open source. Learn more on the [website](https://tablex-org.github.io) or in the [source repository](https://github.com/tablex-org/tablex).
