# Formatting and linting

## VS Code

### Using workspace files

During this workshop, open the project using the provided `.code-workspace` file instead of opening the folder directly.

Workspace files allow VS Code to store project-specific settings, recommended extensions, debugging configurations, and tasks. This helps to make sure everyone uses a consistent development environment and reduces the amount of manual setup required.

For more information about VS Code workspaces, check the [Microsoft documentation](https://code.visualstudio.com/docs/editing/workspaces/workspaces).

## PyCharm

> [!NOTE]
> Although PyCharm can be used in this workshop and is the main editor of choise for Joona, only basics are covered since this workshop focuses on using VsCode

With PyCharm, just open the folder. Virtual environment will be found automatically.

---

# Step 1: Open VS Code workspace and install the recommended extensions

From terminal/command line:

```bash
code example-plugin.code-workspace
```

Or, you can open the folder in VS Code, select workspace file and click button `Open Workspace`.
After the workspace has been loaded, VS Code should prompt you to install the recommended extensions. If the prompt dissappears,
extensions can be installed via Extensions Panel's `Recommended` section. Extensions are needed for the code
formatting and linting to work in the next step.

> [!NOTE]
> Newer VsCode versions might start the project in restricted mode
> 
> <img width="341" height="52" alt="image" src="https://github.com/user-attachments/assets/6dc71cde-5cb0-4c08-a6a5-3a66a920b2c3" />
> 
> In this case, just click on the _Restricted Mode_ button and confirm with "Trust"

If warning dialog displays invalid Python Interpreter, just select one from the list:
<img width="886" height="283" alt="image" src="https://github.com/user-attachments/assets/b1d60b30-3b2d-4c35-a308-147479aaa606" />



---

# Step 2: Install dependencies if needed


Linting and formatting tools need to be installed in the virtual environment for VS Code extensions to be able to use them.

If `uv sync` command was not run during exercise 1, do it now:

```bash
uv sync
```

Install `prek` also to run pre-commit hooks later:

```bash
prek install
```

>[!TIP]
> Installing pre-commit hooks may fail if folder is not yet initialized
> as a Git repository. In that case, run `git init` first.

---

# Step 3: Verify linting and formatting works

Try making changes for example to `plugin.py` file. Formatting will happen after file
is saved manually (autosave will not format files) so try `Ctrl+S` to see what happens.

You may also try to make changes having linting errors (e.g. use single quote on strings) without
`Ctrl+S` to check how pre-commit hooks work.

Stage your changes:

```bash
git add --all
```

Make a commmit (`prek` should install hooks which will take some time on the first time):

```bash
git commit -m "wip: message shall not pass"
```
