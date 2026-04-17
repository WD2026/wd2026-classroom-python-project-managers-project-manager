## Manage a Project Using PDM

Python Dependency Manager (PDM) manages dependencies, project builds,
and package distribution.  
It is similar to Poetry and uses `pyproject.toml` for Project metadata.

This is a simple example of configuring a project and doing simple tasks with PDM.

## Install PDM

You can install PDM as either a compiled binary (faster) or Python code.

Any of these will work:

1.  Download a compressed binary from Github
    [Release Assets](https://github.com/pdm-project/pdm/releases)
    - download the file
    - decompress
    - copy "pdm" to a directory on your shell's PATH

2.  Naive, insecure method: download and run arbitrary script on your computer:
    - Mac or Linux
      ```
      curl -sSL https://pdm-project.org/install.sh | bash
      ```

    - Windows
      ```
      powershell -ExecutionPolicy ByPass -c "irm https://pdm-project.org/install.ps1 | iex"
      ```

3.  If none of those work, download the source code from https://github.com/pdm-project/pdm/releases
    - decompress and unpack the file
    - Use Python to run the `install-pdm.py` script

## Configure a Project using PDM

This works on a new project or a project that already has source code.

1.  Create the project directory.

2.  Open a command line shell in the project directory and type:
    ```shell
    pdm init
    ```

    Answer the prompts to create an initial `pyproject.toml`.

3.  Add some dependencies, for example:
    ```
    pdm add fastapi pydantic uvicorn
    ```

4.  Add some dependencies needed only for development:
    ```
    pdm add pytest --group dev  [--no-sync]
    ```
    the `--no-sync` option means not to actually install the package.

5.  Check for outdated dependencies:
    ```
    pdm outdated
    ```

6.  List all packages in the virtual env:
    ```
    pdm list
    ```

## Run Commands in the Virtual Env created by PDM

```
pdm run main.py
```

Run Pytest.  If you have Pytest *globally installed*, this is not won't prove which "pytest" is being used.

```
pdm run pytest test_math.py
```

## Configuring Tools

You can configure tools in `pyproject.toml` instead of project-specific files.  For Pytest version 9.0+ you can put pytest options in a section named `[tool.pytest]`:

```
[tool.pytest]
# Pattern for test file discovery (default is test_*.py)
python_files = "*_test.py"

