# Welcome
Below is my workaround for getting the [MCP Blender Connector][MPC] to work with [Blender][BLENDER] on Windows when multiple Python versions are installed on the same system.

## The Problem
If you are reading this, you are probably experiencing the same problem I encountered: you cannot connect Claude's [MCP Blender Connector][MPC] to [Blender][BLENDER] on Windows 10 or 11. 
The issue is most likely related to the newly released Python 3.15.x, which you can download from the official [Python website][PYTHON].

There are, frankly, two ways to solve this problem.

## First Solution
Simply uninstall Python 3.15 and install Python 3.14 instead. You should then be good to go!

---

However, if you decide to follow the second approach, you will end up with multiple Python versions installed on your system.

There is an obvious advantage to this: having several Python versions available allows us to test scripts in different environments and ensure that our tools remain compatible with different Python releases.

## Alternative Solution
This approach involves a little more preparation and several steps. I hope I have made the instructions as clear and straightforward as possible so that, by the end, everything will work correctly, regardless of how many Python interpreters you have installed on your machine.

If your default Python version is 3.15.x and you have already installed Claude's [MCP Blender Connector][MPC], you may encounter the following error (Error No. 2):

```text
error: Distribution `pywin32==311 @ registry+https://pypi.org/simple` can't be installed because it doesn't have a source distribution or wheel for the current platform

hint: You're using CPython 3.15 (`cp315`), but `pywin32` (v311) only has wheels with the following Python ABI tags: `cp310`, `cp311`, `cp312`, `cp313`, `cp314`
```

The problem is related to the `pywin32` dependency. The connector currently pins this dependency to version 311, which does not provide a compatible wheel for Python 3.15.

---

<div style="color: orange; text-align: center">

**Note:** If you already have `uv` installed, you can skip the installation instructions and go directly to Step 5: MCP Blender Connector.

</div>

---

### Step 1: Install Python and check the Python Install Manager
First, make sure **Python** is installed and that the **Python Install Manager** (`py`) is available in **PowerShell**.

The **Python Install Manager** allows you to install and manage multiple Python versions.

### Step 2: Install Python 3.14
In **PowerShell**, run the following command:

```powershell
py install 3.14
```

This will add another Python version to your system. From now on, **Python 3.15** will remain your default interpreter, while you will also be able to access **Python 3.14** using the `py`.

For example:

```powershell
py -V:3.14 -m venv .newenv
```

will create a virtual environment based on the **Python 3.14** interpreter.

Aside to above, run the command below to refresh the **Python Install Manager**'s information about the installed interpreters.

```powershell
py install --refresh
```

### Step 3: Install uv
Now things are going to get a little more advanced. I hope I have made the process as easy to follow and straightforward as possible.

There are several ways to install `uv`. If you would like to explore the available options, please refer to [Astral's official installation guide](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer). Personally, I decided to install `uv` using Python, which required an intermediate step: installing `pipx`. However, if you already have `uv` installed or decide to use a different installation method, you can skip the `pipx` installation instructions and proceed directly to Step 4.

#### Step 3a: Install pipx
**EDIT**

Originally, I recommended `pipx`. However, it's worth investigating and even switching to `uv tool` instead. Both programs have the same goal: to isolate installed tools from the regular Python environment. However, `pipx` is aging, while `uv tool` is a more flexible and likely more advantageous. For instance, `pipx install <tool>` will install a tool and so will `uv tool install <tool>`. However, what `pipx` doesn't provide is a temporary usage: `uv tool run <tool>` installs `<tool>`; runs it in a separate environment; and deletes everything related to `<tool>` afterwards. On top of everything, `uv` is claimed to be between 10x - 100x faster. As a side note, the `uv` sibling `uvx <tool>` is the equivalent to `uv tool run <tool>`.

While, the edit above demonstrates clear advantage of `uv/uvx` over `pipx`, I will keep the old post for the sake of completion.

**Original post**

`pipx` is very convenient program to install tools, whose one main advantages is that every tool is installed in an isolated environment, interfering a regular Python.

For example:

```powershell
pipx install youtube-dl
```

will install the tool in its own isolated environment, without interfering with other Python packages or applications already installed on your system. In particular, each tool installed through `pipx` runs in its own separate environment.

When it comes to installing `pipx`, there are two options: **system-wide** and **user-wide**. The system-wide installation requires you to configure the `PATH` environment variable manually, whereas the user-wide installation makes this process much easier. I have included both methods below but personally user-wide approach is much more user-friendly.

#### System-wide installation
Assuming Python is already installed, run the following command:

```powershell
python -m pip install -U pipx
```

The `python -m` part ensures that you use `pip` associated with the default Python interpreter available from your command line. The `install -U` option installs `pipx` or upgrades it if an older version is already present. 

Next, run:

```powershell
python -m pipx ensurepath
```

This command helps configure the necessary paths for `pipx`.

Depending on your Python installation, the `Scripts` folder may be located in either your `%LOCALAPPDATA%\Python\` directory:

```text
C:\Users\<profile name>\AppData\Local\Python\pythoncore-3.15-64\Scripts
```

or under `%PROGRAMFILES%`, for example:

```text
C:\Program Files\Python\Python315\Scripts
```

One important thing to remember: whether Python is installed user-wide or system-wide has nothing to do with whether `pipx` itself is installed user-wide or system-wide. These are two separate things. In either case, you should be able to find the `pipx` executable in the relevant `Scripts` folder.

Next, add the full path to this folder to your `PATH` environment variable.

#### User-wide installation
Run the following command:

```powershell
python -m pip install --user -U pipx
```

Again, `python -m` ensures that we use the Python interpreter available by default from the command line. The `install --user -U` options install `pipx` in your user profile, regardless of where Python itself is installed.

Next, run:

```powershell
python -m pipx ensurepath
```

This command configures the necessary paths so that you can run `pipx` from your shell. You should see a message informing you that Python has created or configured two additional directories under your user profile:

```text
C:\Users\<profile name>\.local\bin
C:\Users\<profile name>\AppData\Roaming\Python
```

These are the locations used to maintain the tools installed through `pipx` and make them accessible from your command line.

### Step 4: Install uv

If `pipx` is installed and working correctly, you can finally install `uv`.  Run:

```powershell
pipx install uv
```

Make sure everything is working

```powershell
uv --help
```

and you should see information about `uv` and its available commands. Otherwise, something has gone wrong. Hopefully, you will be able to identify and fix the problem using the information provided in the previous steps.

### Step 5: Configure the MCP Blender Connector
Now that `uv` is installed, we can finally fix the connector. I assume that both Claude and the [MCP Blender Connector][MPC] are already installed on your system. **IMPORTANT!** Before proceeding, completely exit Claude. This means closing the application, including its background process in the system tray.

By default, Claude is installed under your `%LOCALAPPDATA%` directory, which usually looks something like this:

```text
C:\Users\<profile name>\AppData\Local
```

Look for a folder named `Claude-Data`. Inside this folder, find a Claude profile folder

```text
claude_xxxxxxxxxx
```

where `x`'es probably correspond to your ID. Inside it, you should find another directory named `Claude Extensions` and inside this folder you should find the mcp-related collector folder 

```text
ant.dir.gh.blender.blender-mcp
```

Hence considering a fake account, a path to the MCP Blender Connector should be about this

    %LOCALAPPDATA%\Claude-Data\claude_xxxxxxxxxxxxx\Claude Extensions\ant.dir.gh.blender.blender-mcp

Make sure you copy the full path to this folder and then open **PowerShell** and change the current directory via `cd`: here's an example (replace the placeholders with your actual folder names)

```powershell
cd "C:\Users\<profile name>\AppData\Local\Claude-Data\claude_xxxxxxxxxxxxx\Claude Extensions\ant.dir.gh.blender.blender-mcp"
```

To check that you are in the correct directory, display its contents by running `ls` and you should see something similar to the following

```text
PS ... ant.dir.gh.blender.blender-mcp> ls

    Directory: C:\Users\<profile name>\AppData\Local\Claude-Data\claude_xxxxxxxxxxxxx\Claude Extensions\ant.dir.gh.blender.blender-mcp

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d----          24/11/2026    08:58                .venv
d----          24/11/2026    08:58                blender_mcp.egg-info
d----          24/11/2026    09:03                blmcp
-a---          24/11/2026    08:58              5 .python-version
-a---          24/11/2026    08:46              5 25
-a---          23/11/2026    14:37          18335 blender_icon.png
-a---          23/11/2026    15:17           1197 manifest.json
-a---          23/11/2026    14:37           1054 pyproject.toml
-a---          23/11/2026    14:37           2947 README.md
-a---          23/11/2026    14:37         162146 uv.lock
```

Once you are sure you are in the correct directory, change Python interpreter

```powershell
uv python pin 3.14
```

followed by configuring project folder

```powershell
uv sync
```

The first command sets Python 3.14 as the project's preferred Python interpreter. It also creates or updates the `.python-version` file. The second command synchronises the project environment with its dependencies. In practice, this means that the existing `.venv` directory will be replaced with the new one that reflects changes to the new Python interpreter and related project's dependencies.

### Final Notes
If everything has gone well, you can now launch Claude, and the MCP Blender Connector should automatically start working :)

I hope this guide has helped you solve the problem.

Good luck, and happy blending!

---

[MPC]: https://academy.claude.com/tutorials/using-the-blender-connector-in-claude

[BLENDER]: https://www.blender.org/

[PYTHON]: https://www.python.org/downloads/