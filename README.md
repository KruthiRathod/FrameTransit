# FrameTransit v0.1.0

**Persistent, resumable, checksum-verified file-transfer queue.** A small, standalone local tool for safely moving footage *by copying*, not deleting it. FrameTransit is the queue/resume component of the planned PreserveFrame ecosystem; unlike FrameSafe's file-level verified copy, FrameTransit remembers committed chunks across runs. It uses Python's standard library only.

## Run from source

Requires Python 3.10+. Extract the release source archive and open a terminal in its directory. No FFmpeg, cloud credentials, network connection or Python dependencies are required. No Windows executable or installer is included.

On Windows use `py -3` in place of `python` if necessary. On macOS or Linux use `python3` if necessary.

```sh
python -m frametransit --version
python -m frametransit --help
python -m frametransit --queue ./my-transfer-queue init
python -m frametransit --queue ./my-transfer-queue add "/media/card/clip001.mov" "/media/work/clip001.mov"
python -m frametransit --queue ./my-transfer-queue list
python -m frametransit --queue ./my-transfer-queue run
python -m frametransit --queue ./my-transfer-queue verify JOB_ID
```

Windows example (adjust drive letters and folders to your actual paths):

```powershell
py -3 -m frametransit --queue "D:\Transfers\Queue01" init
py -3 -m frametransit --queue "D:\Transfers\Queue01" add "E:\DCIM\C0001.MP4" "D:\Footage\C0001.MP4"
py -3 -m frametransit --queue "D:\Transfers\Queue01" run
```

Create destination parent folders beforehand. `init` requires an unused directory; it will not replace any existing directory or file. Each `add` specifies a single existing regular file and an exact, currently absent destination filename. Repeat `add` to build a queue. No automatic drive scan, recursion or move/delete operation is performed. Paths through symlinks, junctions and reparse points are refused (if your OS uses those for temporary/home paths, supply the actual path).

`add` reads the source completely for the SHA-256 and records its size, mtime, file identity and chunk size. It emits JSON with a full job ID, bytes and SHA-256. Default chunks are 8 MiB; use `--chunk-bytes N` (1–67,108,864 bytes) when adding a job if you need different granularity. Smaller chunks mean more durable queue updates and more overhead.

`run` processes explicitly added non-completed jobs in insertion order, stopping on the first failed/paused job. Use `run JOB_ID` to select a single job. JSON verification results go to stdout; byte progress goes to stderr. The process exit code is 0 on success, 1 on a safety/I/O failure, and 130 on Ctrl+C. `list` shows the stored queue state/committed-byte counters in JSON. `verify JOB_ID` independently rereads the destination and matches it to the queued source's expected SHA-256 and size; its source file need not remain mounted for that command.

## Pause / recover

Press Ctrl+C to pause. Wait for the message before removing a drive. To resume, run the same queue/job command again. If a process is forcibly stopped, the operating-system advisory lock is released and the job can restart even if its last recorded status is `running`. Do not edit or delete the queue file or partial file.

**Only committed chunks count.** Every chunk is written to a generated hidden partial in the destination folder, flushed and fsynced, reread, matched to its SHA-256, then committed to the atomically replaced queue JSON. Restart checks the identity of that partial and reads every committed chunk from both source and partial against the previously recorded digest. Any corruption or truncation in the committed region blocks the transfer without modifying that region. A possible uncommitted write tail is discarded *only from the identified FrameTransit partial* and recopied. The source is never written, renamed or deleted.

After all chunks verify, FrameTransit checks the entire source and partial against the recorded original SHA-256; the destination is published by a no-clobber atomic operation, reread and verified again. Completed status comes only after that verification. If publication was interrupted, the same destination's file identity and checksum must match the owned partial before its job can complete. A destination collision (even one with identical bytes but another identity) is not adopted or overwritten. A successful POSIX publication may leave an owned hard-link partial briefly; once the verified destination is committed, FrameTransit only removes the verified alias, not the original source.

Store queue metadata privately: paths, timestamps, hashes and job IDs appear in `queue.json`. The queue is not encrypted or designed as an adversarially tamper-proof database.

## First release boundaries

- CLI only, no GUI or exe. Local regular files and mounted drives only. No direct cloud/remote transfer, network discovery, multiple destinations, automatic folder import or source deletion.
- Destination publication on Windows uses no-overwrite rename. POSIX uses a same-volume hard link to create a new destination without overwrite. If hard links are unsupported (some FAT/exFAT, SMB and FUSE mounts) or a stable file identity is unavailable, FrameTransit safely retains its partial and reports a blocker instead of replacing an existing file or claiming success. Use a compatible local destination. The queue directory must likewise support safe publication. Typical local NTFS/APFS/ext4 environments are intended; physical volume tests are outstanding.
- Directory fsync is attempted on POSIX and unavailable through the portable API on Windows. File and queue data are flushed/fsynced, but storage firmware, network caches, removable-device loss, hardware corruption and filesystem semantics can affect power-loss durability. A sudden crash in the small window between exclusive partial creation and ownership recording may retain an unowned partial; it will not be trusted. Keep that partial for diagnosis and create a new job in a new destination rather than removing files automatically.
- Source identity and timestamps are checked during copy; full content is hashed at initial queueing and before publication. Do not modify source/destination/queue files concurrently or use a queue directory that untrusted processes can manipulate. Locks serialize FrameTransit processes using the same queue; they cannot prevent other software editing paths.
- Byte equality, not media decoding, compression quality or VFX QC. Metadata, ACLs, ownership and original filesystem timestamps are not cloned. No auto-formatting or erasure of SD cards. For irreplaceable footage retain independent backups and verify them before manually recycling media.
- This is a versioned source prototype. Linux/Python 3.12 tests pass; Windows CI is configured but the real Windows desktop, removable cards, network shares, Mac hardware and GUI remain unverified. Release should be identified as initial v0.1.0, not stable v1.0.0.

## Verify the implementation

From the source directory:

```sh
python -m unittest discover -s tests -v
```

Automated coverage includes subprocess CLI use, forced process kill/resume, Ctrl+C-style interruption, durable verified chunks, uncommitted tail recovery, corruption and truncation, source edits (including same size/timestamp), destination collisions before/during/recovery, queue locking, symlink and path-safety checks, empty files, and independent destination verification. Windows and Linux Python 3.10/3.12 GitHub Actions workflows are included.

## Rights

Public availability of this source does not itself grant an open-source license. No third-party media, private project assets or external dependencies are bundled. License selection and distribution terms are reserved to the project's owner.
