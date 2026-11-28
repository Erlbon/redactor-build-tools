# Code review, 2026-11-28 (main at 5956c03, clean tree)

A read-only code review of redactor-build-tools: `devenv/venv_sync.py` and its tests, and `linux-build/` (Dockerfile, `build.sh`, `package.sh`). Nothing was changed. The answers go on the decision page (one card per finding, Yes / No / Later); this file holds the same findings and reasons.

**How it was checked.** Read every tracked file, and the callers in the app repos (`.githooks/pre-push` and `build_exe.bat` in cbz, epub, mp3, video and folder Redactor, which all pin redactor_common in `requirements.txt`). Ran `python -m pytest devenv`: 8 passed in 38 s. The Docker scripts were read, not run (no build was started).

**Left out on purpose:** the Windows release scripts in `_shared-tools` and redactor_common's release tool (not in this repo).

**Effort:** small = under 2 minutes of work, medium = up to 10, large = more than 10.

**Answers (Erlend, 2026-11-28):** 1, 2, 3, 4 and 6 Yes, done in the commit that adds this file. 5 Later: still open.

**Overall.** Small, tidy and well commented. `venv_sync.py` does what it promises for the everyday case. The real weak spots are two failure paths: a Python upgrade that leaves the venvs pointing at a gone interpreter, and a failed Linux build that leaves root-owned files on a Linux host. The rest is a silent fallback and stale docs.

---

## 1. Bugs

### 1. A Python upgrade leaves .venv and .venv-build broken, and venv_sync never remakes them
- **What:** the fingerprint mixes in `sys.version` (`devenv/venv_sync.py:78-80`), so a new Python is noticed, but the only remedy is a `pip install` into the existing venv (`venv_sync.py:125-139`). The venv itself is made only when its python file is missing (`venv_sync.py:110-113`). After going from 3.12 to 3.13 with 3.12 uninstalled, `.venv\Scripts\python.exe` still exists but cannot start: the probe swallows that as "no redactor_common" (`venv_sync.py:86-87`), and the pip step then fails with "venv_sync: failed (exit 103)". Every push and every build stops until someone deletes the folder by hand. With 3.12 still installed, the tests quietly keep running on 3.12.
- **Why:** both the pre-push hooks and `build_exe.bat` of all five apps go through this, so one Python upgrade blocks every repo at once, with a message that does not say what is wrong.
- **Fix:** store the base Python's version in the stamp. When it differs, or the venv's python does not start, remove the venv and make it again (with a "remaking .venv: Python changed from X to Y" message).
- **Effort:** small. **Recommendation:** Yes.

### 2. A failed Linux build leaves root-owned files behind on a Linux host
- **What:** `build.sh` hands the files back with `... && chown -R` at the end of the `&&` chain (`linux-build/build.sh:54`). When pytest or PyInstaller fails, the chown never runs, so `build-linux/`, `dist-linux/`, `__pycache__` and `.pytest_cache` stay owned by root.
- **Why:** on Docker Desktop for Windows it does not matter, but on a Linux machine (or a self-hosted runner) the next run or a `git clean` fails on those files, which is exactly the case the chown was added for.
- **Fix:** run the chown whatever happens and keep the build's exit code: `bash -c "$BUILD_CMD; rc=\$?; chown -R ...; exit \$rc"`.
- **Effort:** small. **Recommendation:** Yes.

### 3. A pin written slightly differently turns the version check off without a word
- **What:** the pin is found only in the exact form `redactor_common @ git+https://github.com/Erlbon/redactor_common.git@YYYY-MM-DD-NN` (`devenv/venv_sync.py:37`). `redactor-common @ ...` (pip treats it as the same name), a URL without `.git`, or a tag like `2026-11-28-1` all give "no pin" (`venv_sync.py:115-116`), and then nothing checks which redactor_common the venv has. In the test `.venv`, which sees the shared Python's packages, the tests can then run against the shared copy: the 2026-11-04 failure this script exists to stop.
- **Why:** all five apps use the exact form today, so it is a guard against a future edit, not a live bug.
- **Fix:** when the requirement file mentions redactor_common (or redactor-common) but no pin is parsed, stop with "venv_sync: cannot read the redactor_common pin in requirements.txt".
- **Effort:** small. **Recommendation:** Yes.

## 2. Docs and tidying

### 4. README and build.sh say the Linux build lands in dist/, it lands in dist-linux/
- **What:** `README.md:44` and the header of `linux-build/build.sh:20` say "Output lands in the app repo's own `dist/`". The script builds into `dist-linux/` and `build-linux/` (`build.sh:49`), as `CLAUDE.md` says correctly. The README also never mentions `package.sh`.
- **Why:** someone (or a session) following the README looks in `dist/` and finds the Windows exe instead.
- **Fix:** say `dist-linux/` in both places and add a `package.sh` line to the README's usage block.
- **Effort:** small. **Recommendation:** Yes.

### 5. The Docker image keeps whatever PyInstaller was current the day it was first built
- **What:** `pip install --upgrade pip pyinstaller pytest` has no versions (`linux-build/Dockerfile:58`), and `docker build` reuses the cached layer. A PC's image stays on its first PyInstaller for good, while GitHub's runner gets the newest one on every release.
- **Why:** a local Linux build and the released one can differ, and a "works here" result does not carry over. The Windows side asks for `pyinstaller>=6.6` (`venv_sync.py:132`).
- **Fix:** pin PyInstaller and pytest to versions in the Dockerfile, so a change is an edit that rebuilds the layer everywhere.
- **Effort:** small. **Recommendation:** Later (only matters once Linux builds are made locally as well as on CI).

### 6. The test file says two tests make a venv, the README says three
- **What:** `devenv/test_venv_sync.py:1` says "The last two make a real venv"; three do (lines 42, 54, 72), as `README.md:77` says.
- **Fix:** "Three of them make a real venv".
- **Effort:** small. **Recommendation:** Yes.

## 3. Considered and not proposed
- `--force-reinstall --no-deps` (`venv_sync.py:135`) would skip a new dependency of redactor_common, but it only runs when `pip install -r` did not already put the pin in the venv, and that run installs the dependencies.
- If the venv's python printed something extra on stdout, `json.loads` (`venv_sync.py:88`) would stop with a traceback. Nothing does that today.
- `build.sh` takes `--test` only as the third argument and does not quote the spec name inside `bash -c`; all callers pass plain names in that order.
- Running the tests left no files in the repo (`git status` clean afterwards).
