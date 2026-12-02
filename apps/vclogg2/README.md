# VCLogg2

VCLogg2 is a free, open-source, high-performance desktop log viewer and search tool for macOS, Windows, and Linux, built with Rust and GPUI Kit. Designed for inspecting large production and diagnostic log files, it keeps scrolling, filtering, and multi-file investigations responsive even on multi-hundred-megabyte logs.

## Built for large log files

Background indexing, on-demand decoding, and virtualized scrolling allow VCLogg2 to open and navigate large local log files without loading everything eagerly into the UI thread. Automatic character encoding detection, multiple tabs and windows, a sidebar for file trees or open tabs, and automatic session recovery keep complex troubleshooting workspaces organized.

## Current, global, and directory search

VCLogg2 supports literal keyword queries (including pipe-separated alternatives), Rust regular expressions, and fast in-pane quick find across three search scopes:

- **Current file**: Search within the active log, with optional start and end line boundaries to focus on a specific incident window.
- **Global (all open files)**: Search across all or selected open tabs at once, with collapsible per-file match groups.
- **Directory search**: Scan folders on disk with configurable file-type filters, subdirectory traversal, and hidden-directory toggles, opening matching files on demand.

## Multiple result sets and timeline merging

Instead of overwriting your previous query, VCLogg2 lets you keep multiple independent search result tabs open side by side. Each result set preserves its own query, result mode (Matches only, Marks only, or Marks and matches), scroll position, folded groups, and per-file search boundaries. Multi-file search results can also be merged into a new tab to inspect cross-service events along a unified timeline, and matching lines can be exported via streaming export.

## Custom highlighting, annotations, and live logs

Highlight log levels, trace IDs, client addresses, or custom patterns with configurable color rules so critical signals stand out immediately. Mark important lines with bookmarks and color labels, reuse saved or cloud-distributed filter rules, and follow actively growing log files with live refresh and tailing. VCLogg2 also offers light and dark themes, customizable typography and gutter styling, and English and Simplified Chinese interfaces.

[Official website](https://zhaiyanqi.github.io/vclogg2/) · [GitHub repository](https://github.com/zhaiyanqi/vclogg2)
