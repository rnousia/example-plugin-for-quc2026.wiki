# Step 1: Install uv

[Install uv](https://docs.astral.sh/uv/getting-started/installation/) as a standalone tool.

<details><summary>BACKUP: If cannot install as a standalone...</summary>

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

> QGIS installation directory is typically either `C:/Program Files/QGIS x.x` or `C:/OSGeo4W/`


Activate and install `uv`:
```bash
.venv-tools\Scripts\activate
pip install uv
```
---
</details>


---
<!-- This might not be needed at all
# Step 1.5: Install qgis-venv-creator

If you have succesfully installed `uv` globally in previous step, you don't need to install qgis-venv-creator.

<details><summary>BACKUP: if uv was not installed globally...</summary>

Using `.venv-tools` that was created in previous step, you can install qgis-venv-creator using pip (make sure `.venv-tools` is active):

```bash
uv pip install qgis-venv-creator
```

</details>

---
-->

# Step 2: Create QGIS-aware Python virtual environment using qgis-venv-creator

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
uvx --from qgis-venv-creator create-qgis-venv
```

---
<!--
# Step 2.5: Install copier

Activate the virtual environment generated in the previous step. On Linux, use:

```bash
source .venv/bin/activate
# or
# . .venv/bin/activate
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
-->

# Step 3: Create a QGIS plugin from template

Use the [qgis-plugin-copier-template](https://github.com/osgeosuomi/qgis-plugin-copier-template#creating-a-new-qgis-plugin-project-from-the-template)
to create a base for a QGIS plugin (we have already installed necessary tools so only `copier copy` is needed):

```bash
uvx copier copy --answers-file .copier-answers.qgis-plugin.yml https://github.com/osgeosuomi/qgis-plugin-copier-template.git .
```

* _As for the name of the plugin_: **Example Plugin**
* _Is the plugin a component of a monorepo_: **No**
* _Email address_: something with "@"
* _URL of the plugin_: something with https://


Otherwise feel free to add any answers you like.
