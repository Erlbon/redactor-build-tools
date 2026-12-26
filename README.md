# redactor-build-tools

Build and test tools for the Redactor apps: cbzredactor, epubredactor, mp3redactor and videoredactor.
The apps themselves are on [erlbon.github.io](https://erlbon.github.io).

| Folder | What it does |
|---|---|
| `linux-build/` | Builds the Linux program of an app, on any computer that has Docker. |
| `devenv/` | Gives each app its own Python environment for tests and for builds. |

Clone this repository into the same folder as the app repositories.
The tools of the apps look for it there, or where the `REDACTOR_BUILD_TOOLS` environment variable points.

## Build a Linux program

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/), or Docker on Linux. Docker must be running.
On Windows, use Git Bash.

1. Build the app. Add `--test` to run the tests of the app first.

   ```bash
   ./linux-build/build.sh ../mp3redactor mp3redactor.spec --test
   ```

2. Pack the program for a release. The last part is the name that users see.

   ```bash
   ./linux-build/package.sh ../mp3redactor mp3redactor "The MP3 Redactor"
   ```

The results are in the folder of the app:

| File | What it is |
|---|---|
| `dist-linux/<app>` | The program, one file |
| `dist-linux/<app>-linux-x86_64.tar.gz` | The release file: the program and a `README-LINUX.txt` |

The Linux build uses only `dist-linux/` and `build-linux/`. It does not change the Windows build in `dist/` and `build/`.

### How it works

- **One image for all the apps.** The `Dockerfile` has Python 3.12, PyInstaller, pytest and the system libraries that Qt needs.
- **Ubuntu 22.04.** A program built on a newer system does not start on an older one. Programs from this image need glibc 2.35 or newer.
- **No app code in the image.** `build.sh` opens the app folder inside the container. After a code change, run the script again. The image stays the same.
- **No program icon.** PyInstaller ignores the `icon` line of the `.spec` file on Linux. This is not an error.

## Test each app in its own environment

`devenv/venv_sync.py` makes a `.venv` folder in an app repository and prints the path of its Python.
The `.venv` has exactly the version of [redactor_common](https://github.com/Erlbon/redactor_common) that the app asks for.

```bash
PY="$(python ../redactor-build-tools/devenv/venv_sync.py .)" && "$PY" -m pytest
```

The `pre-push` hook of each app runs this command. Thus the tests always use the correct version.

> [!IMPORTANT]
> Do not install the requirements of an app into the shared Python with `pip install`.
> The apps use different versions of redactor_common, and one app then breaks the tests of the others.
> Use the environment of the app: `.venv\Scripts\python -m pytest`.

- **First run:** makes `.venv` and installs the requirements. This takes about 30 seconds. PyQt6 and other large packages come from the shared Python.
- **Later runs:** check the version in less than a second. They install again only if the requirements changed or the version is wrong.
- **New Python version:** the script deletes the old `.venv` and makes a new one. It deletes only a folder that has a `pyvenv.cfg` file.
- **The version must be readable.** If the requirement has another form than this one, the script stops and tells you:

  ```
  redactor_common @ git+https://github.com/Erlbon/redactor_common.git@YYYY-MM-DD-NN
  ```

  The script reads `requirements.txt`. If there is none, it reads `pyproject.toml`.

### The environment for builds

`venv_sync.py --build .` makes a second environment, `.venv-build`. The `build_exe.bat` of each app uses it.

This environment does not see the packages of the shared Python.
Otherwise, PyInstaller also puts packages into the program that the app does not need. For mp3redactor, that was 95 MB in place of 75 MB.
The first run downloads all the packages.

## Test these tools

```bash
python -m pytest devenv
```

Some of the tests make a real environment in a temporary folder.

## Licence

This repository has no licence file. All rights are reserved.
