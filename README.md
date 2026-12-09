# Linnaea

A clearer task manager for Windows that classifies processes by what they actually do.

> **Status:** planning. Nothing to install yet; this document describes the intended design.

## Why

Windows Task Manager splits processes into *Apps*, *Background processes* and *Windows processes*. In practice, the second group becomes a drawer of dozens of unrelated entries. Linnaea aims to answer three questions at a glance:

- What is this process?
- Why is it running?
- Is it safe to close?

## Categories

| Category | Detected by |
|---|---|
| Open apps | Visible top-level window |
| Games | Path inside a game library, reinforced by 3D GPU usage |
| Browsers | Known executable, grouped with its process tree |
| Development | Editors, runtimes, containers, databases |
| Launchers and updaters | Known list and scheduled tasks |
| Drivers and hardware | Hardware vendor signature |
| Services | Service Control Manager |
| Windows core | Microsoft signature and system path |
| Unidentified | No valid signature, or an unusual path |

*Unidentified* does not mean malicious. Unsigned local builds land there too.

## How classification works

Rules are evaluated in order, and the first match wins:

1. User override
2. Service registration
3. Digital signature and path
4. Parent process
5. Visible window
6. Executable name
7. Otherwise, *Unidentified*

A parent is trusted only if it was created before its child, because Windows reuses process IDs.

## Planned features

- **Readable names:** the hosted service instead of `svchost.exe`
- **One row per app:** combined usage, expandable to individual processes
- **Origin:** what launched it, and whether it starts with Windows
- **Closing risk:** safe, may lose unsaved work, or may crash the system
- **History:** top consumers over the last 10 minutes

## Roadmap

- [ ] **v0.1:** read-only process list with categories, grouping and readable names
- [ ] **v0.2:** origin, startup detection and user overrides
- [ ] **v0.3:** usage history
- [ ] **v0.4:** end processes, with closing-risk warnings

## Tech stack

- C# and WPF
- `NtQuerySystemInformation` for single-call process snapshots
- Cached signature checks, to keep Linnaea's own CPU usage low

## Known limits

- Protected processes, such as antivirus and anti-cheat, cannot be fully inspected, even as administrator.
- `NtQuerySystemInformation` is only partially documented and may change between Windows versions.

## The name

*Linnaea* is a genus of flowering plant named after Carl Linnaeus, the father of modern taxonomy. He classified living things; this classifies processes.
