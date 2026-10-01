# Step 1: Install uv

[Install uv](https://docs.astral.sh/uv/getting-started/installation/) as a standalone tool.

If there is no system python installed (e.g. if Windows is used), QGIS python can be used to make virtual environment for the next step.
Create a parent directory for the workshop plugin first:

```bash
mkdir quc-2026-workshop
cd quc-2026-workshop
```

Create a python virtual environment (this can be created without `--system-site-packages` flag as we don't need the QGIS libraries here):

```bash
C:\<QGIS installation directory>\apps\Python312\python.exe -m venv .venv-tools
```

> [!TIP]
> QGIS installation directory is typically either `C:/Program Files/QGIS x.x` or `C:/OSGeo4W/`


Activate and install `uv`:
```bash
.venv-tools\Scripts\activate
pip install uv
```

---

# Step 2: Install qgis-venv-creator

Install [qgis-venv-creator](https://github.com/GispoCoding/qgis-venv-creator#installation) as a standalone tool.

Or if `.venv-tools` was created in previous step, you can install qgis-venv-creator using pip (make sure `.venv-tools` is active):

```bash
uv pip install qgis-venv-creator
```

---

# Step 3: Create QGIS-aware Python virtual environment using qgis-venv-creator

Create a new folder where the example plugin will be created from template and
navigate to the created folder:

```bash
mkdir quc-2026-workshop-plugin
cd quc-2026-workshop-plugin
```

Run the following command to create a virtual environment which is aware of the QGIS libraries.
The `qgis-venv-creator` tool should find all QGIS installations
available in your system to choose from:

```bash
create-qgis-venv
```

---

# Step 4: Install copier

Activate the virtual environment generated in the previous step. On Linux, use:

```bash
source .venv/bin/activate
```

Alternatively, on Windows:

```cmd
.venv\Scripts\activate
```

Then install Copier to the virtual environment:

```bash
pip install copier
```

---

# Step 5: Create a QGIS plugin from template

Use the [qgis-plugin-copier-template](https://github.com/osgeosuomi/qgis-plugin-copier-template#creating-a-new-qgis-plugin-project-from-the-template)
to create a base for a QGIS plugin (we have already installed necessary tools so only `copier copy` is needed):

```bash
copier copy --answers-file .copier-answers.qgis-plugin.yml https://github.com/osgeosuomi/qgis-plugin-copier-template.git .
```

