## Dependency Management in Python

`pip-tools` is a light-weight improvement to `pip` that separates 
your project's dependency manifest (`requirements.in`) from the
pinned versions in `requirements.txt`. That is, `requirements.txt`
is a **lockfile** for requirements, like `package-lock.json` in npm.


### 1. Install pip-tools in a Virtual Env 

1.  Create and Activate a virtual environment for this example.
    (Or use an existing one)
    ```shell
    python -m venv env
    # Windows: run env/bin/Activate.ps1
    source env/bin/activate
    ```
    Windows: see comments in `Activate.ps1` for additional options.

2.  Install pip-tools:
    ```
    pip install pip-tools
    ```

3.  Create a "pinned" `requirements.txt` from `requirements.in`:
    ```
    pip-compile requirements.in
    ```

4.  View the generated `requirements.txt`.    
    **How does `requirements.txt` differ from what a human would write?**

5.  Recreate `requirements.txt` with package hashes for security:
    ```
    pip-compile --generate-hashes requirements.in
    ```

6.  Look at `requirements.txt`.  Are there hashes?

7.  "Sync" your packages with `requirements.txt`.  This is particularly interesting if your virtualenv has older versions of required packages:
    ```
    pip-sync
    ```

### 2. Auditing the Software 

> `requirements.in` deliberately "held back" fastapi (`fastapi < 0.13`)
> so we can see how auditing old software will reveal known defects.

1.  Install **`pip-audit`**:
    ```shell
    (env)$ pip install pip-audit
    ```

2.  Run it:
    ```shell
    pip-audit
    ```

3.  **pip-audit** will output a list of known vulnerabilities, such as:

```
Name       Version ID                  Fix Versions
---------- ------- ------------------- -----------------
fastapi    0.11.0  PYSEC-2021-100      0.65.2
fastapi    0.11.0  PYSEC-2024-38       0.109.1
pip        24.0    CVE-2025-8869       25.3
pip        24.0    CVE-2026-1703       26.0
pydantic   0.21    PYSEC-2021-47       1.6.2,1.7.4,1.8.2
pydantic   0.21    CVE-2024-3772       1.10.13,2.4.0
```

After all these years, `pip` **still has bugs**!  I quit updating it (waste of bandwidth). The `pip` developers don't seem to review their own code.


## 3. Upgrade our Software

1. In `requirements.in` remove the `< 0.13` restriction from `fastapi`.

2. Upgrade frozen requirements:  `pip-compile --upgrade`

3. Upgrade packages: `pip-sync`

You should see `pip-sync` uninstall several packages and then install newer versions.

### Where to Install `pip-audit`?

A problem using `pip-audit` in a virtual env is that the package manager (like pip-sync or Poetry) might **remove** `pip-audit` when you upgrade packages.

There are 2 alternatives:

1. List `pip-audit` as a **development dependency**.  This complicates the use of `requirements.txt` a bit: you need 2 requirements files.

2. Install `pip-audit` globally. But then you will have a problem (I did) that `pip-audit` may audit the wrong set of packages.  See below.


### Using a Globally Installed `pip-audit`

If `pip-audit` is installed globally, it may audit site packages instead of venv packages and may miss vulnerable packages in your venv.

In this case, use the **`--path`** argument to specify where the packages to audit are. If your virtual env directory is `./env` then use:

```shell
pip-audit --path env/lib/python3.xx/site-packages
```

or an absolute path

```shell
pip-audit --path $HOME/myproject/env/lib/python3.xx/site-packages
```
