# V Swarm — opt-in sparse Zarr local integrity and bounded repair (V4)

**Start here:** [Download the complete, reviewed evidence archive](./V_Swarm_Mission_045_Public_Evidence_Draft.zip). Extract it into a new directory; the source, benchmark, validation, patch and reproduction paths below refer to that extracted tree. The archive includes its original README and SHA256SUMS.txt; run `sha256sum -c SHA256SUMS.txt` from the extracted directory, not the GitHub repository checkout. The repository's [SHA256SUMS.txt](SHA256SUMS.txt) lists files inside the archive, not the top-level repository files. The published ZIP SHA-256 is `2427aa5fd118a101287339257936d7b289723827631cda8e1ae0379f342b257b`.

A proposed extension to the Vesuvius Challenge villa ink-data preparation downloader, `download_required_zarr_chunks.py`. It protects completed **local** sparse-copy chunks against deliberate stored-object damage in the tested fault cases, and can selectively rebuild them from matching source values. It is not an ink detector, a full-scroll unwrapping result, or an upstream-approved release.

## How it works

- `--verify-local-resume` records decoded and stored-object digests from the first copy. A subsequent protected resume checks completed local chunks against both receipts.
- On a mismatch, normal verified resume refuses instead of silently trusting the progress marker. Explicit `--repair-local` reconstructs affected completed chunks from source values matching the original logical receipts; default maximum three per output, adjustable with `--repair-max N` after reviewing diagnostics.
- It retains healthy objects, progress and logical receipts in the tested cases. Per-object replacement and receipt commit are separate operations; the extra interruption test addresses an exception between the two.
- Existing unprotected outputs do not automatically become protected. Start a fresh dedicated output directory and keep the receipt database (`.vesuvius_local_integrity.sqlite3`). Never hand-edit receipts. Use identical source, coverage plan and output settings when resuming. Do not combine repair with overwrite. Use exclusive access to trusted local output and stable local source; back up important data. No security guarantee against hostile files, concurrent writers, source drift or coordinated tampering.

## Evidence: correctness and cost

Native CPU tests at exact upstream commit `728f25be9a086c530cfaed82836b3da0036dc1db`, V4 SHA-256 `f7131a78a9573d4b22d450e209dbfc30c77d06e023c8b216907d4fd1c377622e`:

- M042: 1 upstream negative control, 23 focused official upstream tests, 15 candidate methods + 10 subtests, and 1 isolated bounded 200-bit-flip fuzz test all passed. Total 40 methods + 10 subtests, not the complete upstream suite; negative control deliberately demonstrates the legacy unverified-resume limitation.
- M043: three authentic workloads, three alternating paired trials per workload (18 child trials), 60 initial and 60 intact-resume per-file exact equality checks; 9 full recopies, 9 single repairs and 9 triple repairs restored exact values. Legacy unverified resume silently reused the deliberate missing chunk in 9 controls. Healthy bytes, logical receipts and progress remained exact in the repair cases.
- M044: a new native test-only method, two subtests passed (1 passed, 16 deselected, 2 subtests passed in 0.51 s). A commit-boundary exception after actual replacement and SQL update caused actual SQLite rollback. The test exercises matching receipt recovery and a forced stale-encoded-receipt case; strict accepts only when receipts match, otherwise refuses and explicit repair completes. This is not a power-loss or process-kill test. One nonfatal checkout action Node.js 20 deprecation warning (forced Node.js 24) was inspected.

### Median of three paired runs per workload (seconds)

| Workload | Baseline initial | V4 initial | Baseline intact resume | V4 verified resume | Baseline full recopy | V4 single repair | V4 triple repair |
|---|---:|---:|---:|---:|---:|---:|---:|
| PHerc0841 8.4 MB raw ROI, 32³ chunks | 0.129818 | 0.177887 | 0.003105 | 0.048376 | 0.112923 | 0.050640 | 0.057799 |
| Same raw ROI, 128³ chunks | 0.104610 | 0.123869 | 0.000993 | 0.028344 | 0.083521 | 0.062673 | 0.129453 |
| Eight authentic TIFF crops, 128³ chunks | 2.241000 | 2.406272 | 0.008094 | 0.473287 | 0.586245 | 0.167739 | 0.245202 |

In the TIFF workload, initial/resume timings cover all eight crops (100,291,408 decoded bytes); the fault, repair and baseline recopy timings cover **only the first 27,000,000 decoded-byte crop**. Single repair including strict verification versus forced full recopy of that known-damaged crop was 3.49× as fast in this one bounded benchmark (0.168 s vs 0.586 s). Baseline cannot itself detect this damage. V4's initial overhead was 7.4% on the eight crops; already-intact verified resume cost ~0.473 s versus ~0.008 s unverified. There is no universal speedup. Triple repair is compared against the baseline's **single-deletion** full recopy (not matched triple faults); the raw 128³ triple repair was slower than recopy. Raw timings are small and noisy, and the two raw sizes reuse the same ROI.

Local warm-source CPU runner: Ubuntu 24.04, Xeon Platinum 8573C, two logical CPUs, one benchmark worker, Python 3.14.11, Zarr 3.2.1, NumPy 2.5.5, tifffile 2026.12.12, imagecodecs 2026.11.11. Fault injection and independent equality oracle are outside recorded timing windows. Inside the extracted archive, see the recorded result JSONs in `results/`, benchmark code and data manifests in `benchmarks/`, M042 counts in `results/m042_verified_native_counts.md`, M043 source excerpts in `results/verified_log_excerpt.txt`, and M044 transcribed excerpt in `results/m044_verified_native_log_excerpt.txt`. Native results were produced on private CI, not by a maintainer. The M042/M044 files are transcriptions, not full independently downloadable raw logs. M043 JSONs were extracted from the earlier job log; the stored summaries were recomputed from them.

## Usage example — illustrative, not separately executed

Use a supported upstream native CPU environment (Python 3.14 only; exact dependency and build recipe in the extracted archive's `reproduction/` directory). Work in a disposable checkout, with a small, valid existing tifxyz dataset and matching local source volume. The example paths below are placeholders to replace with your real paths. This full CLI example was statically checked against the argument parser but has not been run as written. The native tests exercise the actual downloader.

From the extracted evidence archive directory (the directory containing `patches/` and `source/`, not the GitHub repository checkout), set a path to a pinned **disposable** villa checkout and apply the patch after checking hashes:

```bash
EVIDENCE="$PWD"
VILLA=/absolute/path/to/disposable/villa
PIN=728f25be9a086c530cfaed82836b3da0036dc1db
TARGET=vesuvius/src/vesuvius/ink_detection/preprocessing/download_required_zarr_chunks.py
test "$(git -C "$VILLA" rev-parse HEAD)" = "$PIN" || exit 1
test "$(git -C "$VILLA" hash-object "$TARGET")" = f3774d7f024282cbf6b8d169cd00516cb513e131 || exit 1
git -C "$VILLA" apply --check "$EVIDENCE/patches/local_integrity_v4.patch" || exit 1
git -C "$VILLA" apply "$EVIDENCE/patches/local_integrity_v4.patch" || exit 1
cmp "$VILLA/$TARGET" "$EVIDENCE/source/candidate_download_required_zarr_chunks.py" || exit 1
export PYTHONPATH="$VILLA/vesuvius/src"
```

Example volumes mapping file `/absolute/path/to/volumes.json` (dataset name must match a valid dataset folder):

```json
{"841": {"volume_path": "/absolute/path/to/PHerc0841.zarr", "volume_scale": 2}}
```

Use Python from your provisioned native environment. First copy into a new empty dedicated output, then rerun the exact same command to verify/resume:

```bash
python -m vesuvius.ink_detection.preprocessing.download_required_zarr_chunks \
  --datasets-root /absolute/path/to/curated-datasets \
  --volumes-json /absolute/path/to/volumes.json \
  --output-root /absolute/path/to/new-protected-output \
  --dataset 841 --download-workers 1 --verify-local-resume
```

If strict verification reports damage, confirm the source and plan are stable, preserve backups, and explicitly request bounded repair using the **same** paths and options:

```bash
python -m vesuvius.ink_detection.preprocessing.download_required_zarr_chunks \
  --datasets-root /absolute/path/to/curated-datasets \
  --volumes-json /absolute/path/to/volumes.json \
  --output-root /absolute/path/to/new-protected-output \
  --dataset 841 --download-workers 1 --verify-local-resume --repair-local
```

Review per-coordinate diagnostics before considering an explicitly larger limit. A mismatch may indicate damage or different encodings without wrong decoded values; no inference about the cause is guaranteed. Never deliberately corrupt production data to try the example.

## Reproduction

Inside the extracted archive, see `reproduction/README.md` for check-only and optional manual gates, setup references and the exact historical M043 workflow recorded as inert text (not an enabled workflow). From the extracted archive directory, verify `sha256sum -c SHA256SUMS.txt`. No CT scans, model weights, credentials or private reviewer commentary are distributed. No automatic test jobs are configured.

## Limits

Deliberate fault models only; no observed natural production corruption or demonstrated community adoption. No actual external-user validation, large scrolls, RAM/Chromebook characterization, remote sources in the repair benchmark, source changes after preflight, full multi-chunk transactional atomicity, hard kill, sudden power loss, fsync guarantee, or cross-process writer locking. A staged directory may survive abrupt process death. Verification is single-threaded; repair may double-read source and still depends on writer finalization. SQLite lock wording and per-chunk stderr volume could be improved; currently the benchmark's exception assertion allows a broader decode-failure message, but separately asserts exact restoration and flags. No production change for these deferred items.

## Credits and licensing

Upstream: [ScrollPrize/villa](https://github.com/ScrollPrize/villa), exact pin `728f25be9a086c530cfaed82836b3da0036dc1db`, target blob `f3774d7f024282cbf6b8d169cd00516cb513e131`. Original Vesuvius Challenge MIT copyright and notice retained in [LICENSE](LICENSE). Acknowledge [rwe6445's PR #2670](https://github.com/ScrollPrize/villa/pull/2670) on a different problem (source-version consistency; closed, not merged as checked Dec 19, 2026). This candidate checks local stored destination integrity and does not implement or claim that contributor's source-version work. Separate December rendering work credits [@campbelltron1's PR #2971](https://github.com/ScrollPrize/villa/pull/2971); it is not part of this V4 patch and no priority claim is made. Data provenance: official PHerc0841 CT and bruniss community TIFF crops (exact URLs and hashes in manifests); no raw data redistributed or independent rights claimed. This is a proposed V Swarm contribution, not upstream endorsement.
