# Coverity triage notes

Triage of the Coverity Scan export of 2026-12-08 (scan of `7d6cb98`, 61
outstanding defects). Use this file to mark defects in the Coverity UI and to
avoid re-reviewing them. Update it when a scan adds new findings.

Every flagged function is upstream WinDirStat code; this fork's own changes
(FAT/exFAT recovery, treemap folder sizes) have no reports. Nothing here needed
a code change.

Status values:

- **False positive**: read and confirmed not to be a bug.
- **Intentional**: flagged code is correct and deliberate.
- **Upstream (not changed)**: minor, in upstream code; left alone to keep
  upstream merges clean.

## High impact

| CID | Location | Verdict |
| --- | --- | --- |
| 1690646, 1690649 | `UiWindow.h` `CWnd::SubclassNativeWindow`, `~CWnd` | False positive. `s_windowsLock` guards the static `s_windows` map, not `m_hWnd`. `m_hWnd` belongs to one window object, which is only used on the thread that owns the window. |
| 1690655 | `Item.cpp` `CItem::SetName` | False positive. `SetName` is only called from the constructors, which write into a name buffer that `operator new` sized for that name. The length is capped at `USHRT_MAX` both there and in `SetName`, so `nameLen + 1` cannot overflow. |
| 1690657, 1690777 | `Item.Extended.cpp` `GetFileHash`, `HelpersTasks.cpp` `ComputeFileHashes` | False positive. Every BCrypt and xxHash handle is stored in a `SmartPointer` straight away, so it is freed on every return. In `GetFileHash` those owners are `thread_local` caches that are deliberately kept between calls. |

## Medium impact

| CID | Location | Verdict |
| --- | --- | --- |
| 1690638, 1690650 | `ItemWrapperNode.h` `GetTreeListChildCount`, `GetTreeListChild` | False positive. All the code that adds or removes wrapper rows (`Add*/Remove*ItemChildren`) runs on the UI thread, where these getters are also called. `m_protect` is redundant, not a missing lock. |
| 1690654, 1690781 | `Controls/FileDupeControl.cpp` `AfterDeleteAllItems`, `RemoveItems` | False positive. Both run on the UI thread only after `StopScanningEngine()` has cancelled the queues and joined the worker threads (on reset, and at the start of `StartScanningEngine`). So no `ProcessDuplicate` call can run at the same time. |
| 1690754, 1690755, 1690792 | `Controls/FileTopControl.cpp` `AfterDeleteAllItems` | False positive, for the same reason: `ProcessTop` workers have been joined before the reset. |
| 1690758, 1690766, 1690778 | `BlockingQueue.h` `WaitForCompletion`, wait predicates, `AllThreadsIdling` | False positive. Every read happens with `m_mutex` held: the predicates run inside `condition_variable::wait`, and `AllThreadsIdling` is only called from locked sections. |
| 1690673 | `Controls/FileDupeControl.cpp` `ProcessDuplicate` | False positive. Each loop iteration makes a new `unique_lock`. After an `unlock()` the lock no longer owns the mutex, so its destructor does not unlock it again. The `catch` path re-locks before rethrowing. |
| 1690653 | `Controls/WdsListControl.cpp` `DrawPercentage` | Intentional. The unfilled part of the bar uses a flat border (`light, light`), while the filled part is raised (`light, dark`). |
| 1690647 | `Item.Extended.cpp` `GetDriveItems` | Dead check. `root` starts as `this` and is never null, so the `root == nullptr` test cannot be true. It is harmless and left as upstream wrote it. |
| 1690773 | `Controls/TreeMap.cpp` `CFolderColors::GetColor` | False positive. `m_branches.find(ancestor)` can only return `end()` if `ancestor` is a treemap leaf. Both callers pass folders only: `GetItemColor` checks `!TmiIsLeaf()`, and `DrawTreeMap` only records non-leaf frames. Ancestors always have children. |
| 1690790 | `UiAppearance.cpp` `ScaledMenuSubclass` | False positive. `draw` is null only for `WM_MEASUREITEM`, and on that path `RenderScaledMenuItem` returns an empty rect, so `draw->hDC` is never reached. |
| 1690795 | `Item.cpp` `ScanRemoteFlat` | False positive. `try_emplace(prefix, nullptr)` puts a placeholder in, and it is filled in before anything reads it. If `CItem::Create` throws, the exception leaves the function. |
| 1690667, 1690753, 1690796 | `WinDirStat.cpp` `GetAlternativeColor`, `ExtensionListControl.cpp` `OnItemContextMenu`, `WdsListControl.cpp` `ColumnToSubItem` | Intentional. If the call fails, the code falls back to a default: an unopened key makes the read fail, which gives the default color; a failed menu append just omits the item; a failed `GetColumn` leaves the zero-initialized `iSubItem`. |
| 1061085, 1690651, 1690672, 1690785 | `WinDirStat.cpp` `wWinMain` | Intentional. This is the process entry point. An exception that reaches it crashes the process and goes to Windows Error Reporting, which is the intended behavior. |
| 1690641, 1690659, 1690664, 1690751, 1690756, 1690770, 1690774, 1690775, 1690776, 1690780, 1690783 | `HelpersTasks.cpp` `CopyAllDriveMappings`, `IsHibernateEnabled`, `EnableReadPrivileges`; `HelpersInterface.cpp` `FormatMilliseconds`; `Item.cpp` `GetName`, `~CItem`, `UpwardSubtractReadJobs`; `ItemPerm.cpp` `GetLinkedItem`; `Pages/PageFileTree.cpp` staged effect | Intentional (upstream design). These are `noexcept` functions or destructors that allocate (strings, vectors, sorting in `SetDone`). `CopyAllDriveMappings` also starts threads with `std::async`. Running out of memory, or failing to create a thread, ends the process instead of throwing. |

## Low impact

| CID | Location | Verdict |
| --- | --- | --- |
| 1690640, 1690645, 1690648, 1690656, 1690660, 1690665, 1690668, 1690671, 1690676, 1690752, 1690757, 1690759, 1690760, 1690761, 1690762, 1690768, 1690779, 1690788, 1690789, 1690794 | various | Upstream (not changed). These are copies that could be moves, a big parameter passed by value, and `auto` copies. None is on a scan hot path. |

## Reviewed with event traces

| CID | Location | Verdict |
| --- | --- | --- |
| 1690644 | `FinderRemote.cpp` `RemoteRequest` `closeRequest` | Intentional. `WaitForSingleObject(state.closed, INFINITE)` waits for WinHTTP's handle-closing callback before the callback state and buffers are released. The event was checked for null when it was created, and an infinite wait on a valid handle can only return `WAIT_OBJECT_0`, so there is nothing to check. |
| 1690763 | `MainFrame.Commands.cpp` `RebuildToolBar` / `LayoutWatcherFilter` | False positive. `LayoutWatcherFilter` dereferences `m_fileTabbedView` only when the watcher filter box has keyboard focus. That box can't have focus before `OnCreate` sets `m_fileTabbedView`, and `m_fileTabbedView` is never reset afterwards. |

## Not yet reviewed

Nothing outstanding as of the 2026-12-07 scan.
