# Reproduce The Photographic Eye 2.0

## 1. Choose a notebook and reproduction mode

Open the [final published assignment notebook](https://github.com/bukhari2005/CS156-Finding-Patterns-in-Data/blob/main/Assignment_2_Photographic_Eye/notebooks/A2_CS156.ipynb) to read the executed assignment and its approved saved outputs. For an authorized rerun, use the reproduction copy of `A2_CS156.ipynb` at the research repository root. Start the kernel with that root as the working directory.

- **Restore and verify.** Restore the original inputs and saved working records, then use the notebook's verified loading and recovery procedures. This is the intended route for checking the completed results without refitting or rescoring Czechia.
- **Recompute.** Use an isolated Windows account or home directory and a separate research checkout. Preserve the historical artifacts. Reuse the frozen labels, groups and partitions, then follow notebook Sections 3 to 10 in order: verify inputs, extract features, fit and calibrate the development models, train and evaluate restoration candidates, select with development results, fit and freeze the final procedure, then run the development-only preflights before authorized Czechia evaluation. Newly generated artifact hashes and bindings must describe the new run. This mode has not been independently run end to end.

## 2. Restore the authorized downloads

The [Assignment 2 release](https://github.com/bukhari2005/CS156-Finding-Patterns-in-Data/releases/tag/assignment-2-v1.0) contains the complete saved-result restore package, including the exact `research-source.bundle` and `work-records.zip`. Download all files listed in [RELEASE_SHA256SUMS](https://github.com/bukhari2005/CS156-Finding-Patterns-in-Data/releases/download/assignment-2-v1.0/RELEASE_SHA256SUMS) plus the manifest itself. The older release attachments named `SHA256SUMS` and `REPRODUCE.md` preserve the first publication. Use the complete manifest and [START-HERE.md](https://github.com/bukhari2005/CS156-Finding-Patterns-in-Data/releases/download/assignment-2-v1.0/START-HERE.md) for this release. The availability described here supersedes the earlier access notice in the preserved notebook.

For verification without running any models, follow the Python installation steps in START-HERE.md and invoke the downloaded verifier:

```powershell
.\.venv\Scripts\python.exe .\VERIFY_SAVED_RESULTS.py --downloads . --workspace ..\cs156-saved-restore
```

This creates a Git checkout under `research/` and an isolated working tree under `home/CS156_A2_work/` within the chosen workspace. Use a new directory on the same Windows volume. Allow about 12 GB for the downloads, extracted records, and environment when using the verifier on one volume. Use a short path for the virtual environment and restore workspace. Deep Windows paths can cause PyTorch installation to fail before verification. The original photograph archives retain their release filenames and bytes.


Use Windows PowerShell with native Git for Windows on PATH. Check that `Get-Command git` resolves a Windows executable and `git --version` succeeds in the same terminal that will start VS Code or Jupyter. From a new directory containing the authorized downloads, use:

```powershell
$downloads = (Get-Location).Path
$repo = Join-Path $downloads 'photographic-eye-research'
$work = Join-Path $env:USERPROFILE 'CS156_A2_work'
if ((Test-Path -LiteralPath $repo) -or (Test-Path -LiteralPath $work)) {
    throw 'Use an isolated Windows account or home directory with fresh destinations.'
}
git clone (Join-Path $downloads 'research-source.bundle') $repo
if ($LASTEXITCODE -ne 0) { throw 'Git bundle restore failed.' }
git -C $repo cat-file -t '8a20f454cece047e4ac7447fe50f603531dc4c26:A2_CS156.ipynb'
git -C $repo cat-file -t '2f4f97a1ae9b3ee818ff8ccd221c36a978767040:A2_CS156.ipynb'
Expand-Archive (Join-Path $downloads 'project-inputs.zip') $repo -Force
Expand-Archive (Join-Path $downloads 'work-records.zip') $work
Expand-Archive (Join-Path $downloads 'work-tensor-caches.zip') $work
Get-ChildItem -LiteralPath $downloads -File -Filter 'CS156_Photographic_Eye-*.zip' |
    Copy-Item -Destination $repo
Set-Location -LiteralPath $repo
```

Check that both Git commands report `blob`, and that exactly three original ZIPs are present under the verified names. `project-inputs.zip` provides the runnable root notebook and extracted Assignment 1 metadata. The two work ZIPs contain disjoint entries relative to the same working directory. Expansion updates only the new research clone and isolated work directory.

```text
photographic-eye-research/
  .git/
  A2_CS156.ipynb
  CS156_Photographic_Eye-20261129T233035Z-1-001.zip
  CS156_Photographic_Eye-20261129T233035Z-1-002.zip
  CS156_Photographic_Eye-20261129T233035Z-1-003.zip
  CS156_Photographic_Eye/03_final_dataset/final_photo_metadata.csv

%USERPROFILE%/CS156_A2_work/
  a2_dataset_manifest.csv
  a2_manifest_metadata.json
  feature_cache/
  comparison_results/
  section_8/
  section_9/
  section_10/
```

A numbered extracted archive folder containing the same metadata also works for cell 3. Preserve the original photo bytes and restore all allowed supporting manifests and stage records in their original relative locations.

## 3. Reference checks

Expect 1,170 development photographs across 115 groups and 100 Czechia photographs across nine groups. Independent native BA was 0.5694 for M1 and 0.6159 for M4. The independent E4 minus E3 SSIM difference was +0.04132. The recommendation smoke test used four eligible originals and recorded zero score change after reversing input order, with duplicate rejection. See the notebook for the finite-difference checks and the measured tolerances. SHA-256 verifies exact bytes. Numerical agreement depends on the recorded environment and the metric or stage tolerance.

## 4. Environment and execution controls

## Reproduce the workflow

Use Python 3.13.5 on Windows. The clean-install test used a separate environment and left the original Anaconda environment untouched. Run from this repository directory using a Python 3.13.5 interpreter:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install setuptools==80.9.0 wheel==0.45.1
.\.venv\Scripts\python.exe -m pip install --extra-index-url https://download.pytorch.org/whl/cpu --no-build-isolation -r requirements-lock.txt
.\.venv\Scripts\python.exe -m pip check
```

Run the install commands from the directory containing the submission requirements files, or pass their absolute paths. Select that environment's Python executable as the VS Code Jupyter kernel, and open the restored research notebook with the research repository as its working directory. Verify exact Python 3.13.5 with `python --version`. The pinned CLIP revision requires a build toolchain that provides `pkg_resources`. The submission environment uses `psutil 6.1.1` for a Windows wheel. The recorded experiment used `psutil 5.9.0` for resource monitoring. [environment.json](environment.json) records the original and tested environments, and [requirements-lock.txt](requirements-lock.txt) records the tested resolved dependency versions. The clean check passed imports, CLIP source-hash parity, and synthetic CPU operations. Photographic inference was verified earlier in the recorded environment. Local Git is required to verify the bound source commits.

The notebook expects the three original ZIPs alongside the root notebook and a separate working directory under the user's home directory. The photo ZIPs also supply the original prior reviews, session metadata, A2 inventory, review queue, and completed labels. The project input ZIP exposes the Assignment 1 metadata at the path cell 3 checks. The two work ZIPs restore the frozen manifests, group assignments, splits, fitted models, tensor caches, and saved outputs under CS156_A2_work.

Run dataset checks and freeze the partitions before extracting features. Tune on fitting groups only, calibrate on the separate development groups, and preserve the weights thereafter. Reuse verified caches and checkpoints where available. Run neither the holdout controls nor sharing controls from an unaudited copy. They require the original freeze, matching source identities, verified preflight, and separate authorization.

Training-source commit: `8a20f454cece047e4ac7447fe50f603531dc4c26`. Evaluation-source commit: `2f4f97a1ae9b3ee818ff8ccd221c36a978767040`. Final freeze SHA-256: `9275adb62ee0cd8199e9aea68211bb5d8317e80487a481108f2abf76aa569419`. These identify local records. The public-facing copy is a review artifact and does not recreate the private Git history.

## Dataset records for authorized recovery

The required local inputs are `a2_labeled_index.csv`, the existing `a2_analysis_snapshot.json`, `a2_recovered_timestamps.csv`, `a2_related_photo_review_current.csv`, `a2_related_photo_groups.csv`, `a2_related_photo_groups_verified.csv`, `a2_session_review.csv`, and `a2_final_group_review.csv`. The finalization procedure preserves and checks `a2_session_review_final.csv`, `a2_group_audit.csv`, and `a2_final_group_assignments.csv`.

## Execution evidence and fresh-kernel reruns

The authoritative notebook has saved execution counts for all 170 code cells and no saved Jupyter error outputs. The counts come from multiple sessions and include setup and definition cells. Some cells have no visible output, and a count does not establish that an opt-in branch ran. All 170 sources compile after IPython transforms notebook magics. The saved training, preflight, holdout and recommendation evidence documents the branches that ran. A fresh end-to-end rerun from a packaged download has not been tested.

- Start Jupyter in the authoritative research repository. Cell 3 needs the extracted Assignment 1 metadata at `CS156_Photographic_Eye/03_final_dataset/final_photo_metadata.csv`, or its equivalent under the original numbered extracted folders. ZIP files alone will not satisfy that cell. Keep the original ZIPs as verified inputs for later stages.
- Restore working artifacts under `Path.home() / "CS156_A2_work"`. Cell 259 resolves `A2_CS156.ipynb` in the current directory and uses the research Git context. Use the root-level authoritative notebook and make both bound commits available through local Git.
- Use the experiment environment records for training and inference compatibility. The separate clean install verified dependencies and synthetic operations. The autoencoder resource guard still applies.
- For recovery, reuse the verified fitting, calibration, checkpoint, reconstruction-review, preflight and holdout records. Cell 265 expects `final_ae_observations` from the original verified review or a new authorized review outside the bound cell. A fresh kernel does not recover this name from the displayed output.
- The independent stages are opt-in. Before cell 273, set `run_final_joint_preflight = True`. After a passed preflight and the relevant authorization, cells 274 and 275 use `approve_final_czechia_native` and `approve_final_czechia_restoration`, respectively. Set them in the kernel for the intended stage. Prefer the completed records for verification.
- Cell 281 needs `new_eligible_photo_paths` with at least three reviewed eligible originals and the `run_final_application_smoke` switch. Cell 282 uses `run_final_gallery_preview`. Figure publication is a separate approval step. Saved figures and smoke-test results can be inspected without repeating either operation.

Use staged execution and verify each stage's prerequisites before advancing. A single Run All is insufficient to reconstruct the historical review decisions and runtime state.



## Hardware and runtime controls

The original autoencoder environment records the CPU model, CPU thread count, Python and library versions, device, and numerical flags. The AE inference loader compares the complete environment with the frozen record. The Czechia preflight guard also checks the recorded runtime, including CPU identity, before fresh inference. A different processor can be rejected despite identical packages. Saved-result restoration on a compatible Windows environment reads and verifies the recorded predictions without running inference. Keep these checks enabled. A new platform would require a separately approved development-only parity assessment before changing the frozen inference contract. Linux, macOS and Colab were outside this restoration test.

Before running a new computation, review cell 164 for the historical budget approval, 208 and 227 for the restoration settings and training budget, and 230 for the recorded reconstruction review. Cell 265 needs `final_ae_observations` if intentionally recreating the review. The holdout controls in cells 273?275 and the smoke and gallery controls in 281?283 are listed above. Leave them disabled when using the saved-result verifier. Fresh training also requires the existing memory guard and a separate work directory.


## Verified assembled restore

The full local download set was extracted into a new Windows workspace and home without supplementing the archive contents. The Windows Python 3.13.5 lockfile installation passed with the CPU index. Native Git for Windows 2.56.1.windows.2 verified both historical notebook source bindings. Setup cells 3?4 and 102?103 passed. The freeze loader verified M1 and M4, the three final AE checkpoints loaded strictly, and the original saved-result verifier matched the saved Czechia metric tables exactly. The development checks found 5,850 curator predictions, nine AE checkpoints, and 21,060 restoration records. No model fitting or image inference was performed in this test.

Use a Windows account that owns its new Git checkout. Run `git --version` from the same terminal that launches the kernel. Verify download hashes with `Get-FileHash -Algorithm SHA256` against `RELEASE_SHA256SUMS`. The two work archives expand to approximately 2.56 GB and the three original ZIPs total approximately 5.72 GB. Budget space for both downloads and restored files. The four exact recommendation smoke-test originals are excluded. The saved identity audit, rankings, and determinism and duplicate-rejection results are in the work records. An exact rerun of that demonstration requires those original files and the manual eligibility input.

The final public downloads were checked against the local originals by SHA-256 and restored into a new Windows workspace using only release files. The verifier checked the original photo hashes and recovered the saved development and holdout results without fitting or inference. Fresh end-to-end computation remains untested.
