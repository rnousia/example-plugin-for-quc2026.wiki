# QUC2026 Level up your QGIS plugin development skills - Workshop exercises

This repository and wiki pages contains exercises for the workshop. 
No need to check the exercises in advance, but please see that you have the 
following when you arrive to the Workshop.


## Prerequisites

To help get this workshop be on schedule, please try to do these steps before the workshop.

### Step 1: Tool installations

Try to install these tools in your computer:

- Git
- QGIS 3.40 or QGIS 3.44
- Plugin Reloader plugin in QGIS 
- A code editor (examples and exercises use [VS Code](https://code.visualstudio.com/Download?_exp_download=d53503e735))
- [uv](https://docs.astral.sh/uv/getting-started/installation/) as a standalone tool

### Step 2: Configure git

> [!NOTE]
> Add these configuration settings with command line

On Windows this line ensures files are committed with LF line endings.
```bash
git config --global core.autocrlf input
```

If you installed Vs Code:

```bash
git config --global core.editor "code --wait"
```

> [!TIP]
> Also you might want to add these if not already set
>```bash
>git config --global user.name "your name"
>git config --global user.email "email
>git config --global credential.helper 'cache --timeout 7200' 
>```
