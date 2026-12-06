# Run the handbook examples in a notebook

You can check two elevation bands and compare two survey dates on your own computer. After installation, the first two examples run offline. You only need a k.LAB account for the optional live observation.

## Save the example

Create a folder called `klab-notebook`. Download all three files into it and keep these exact names. Right-click each link and choose **Save link as** if your browser shows the contents. Check that the notebook filename ends in `.ipynb`.

- [elevation.ipynb](elevation.ipynb)
- [staging-bands.tif](staging-bands.tif)
- [staging-dates.tif](staging-dates.tif)

## Install and start JupyterLab

Install Python 3.11 or newer and Git. Reopen your terminal after installing them. On Windows, open the `klab-notebook` folder in File Explorer, type `powershell` in the address bar and press Enter. On macOS or Linux, open Terminal, type `cd ` followed by the path to the folder and press Enter. [Python downloads](https://www.python.org/downloads/) · [Git downloads](https://git-scm.com/downloads)

Use the block for your system. Run one line at a time and wait for it to finish. The first line creates a private Python environment in the folder. The second installs the current k.LAB client from `develop`, JupyterLab and the Python kernel. The last line opens the notebook in your browser. Each command uses the environment directly, so you can leave your shell settings as they are.

### Windows (PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade "klab-python-client[analysis,local] @ git+https://github.com/integratedmodelling/klab-services.git@develop#subdirectory=python-client" jupyterlab ipykernel
.\.venv\Scripts\python.exe -m jupyterlab elevation.ipynb
```

### macOS or Linux (Terminal)

```sh
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade "klab-python-client[analysis,local] @ git+https://github.com/integratedmodelling/klab-services.git@develop#subdirectory=python-client" jupyterlab ipykernel
.venv/bin/python -m jupyterlab elevation.ipynb
```

## Run the examples

Leave the terminal open. If a browser tab does not open, copy the full local URL printed by JupyterLab into your browser. If you see the file browser, double-click **elevation.ipynb**. Choose **Python 3 (ipykernel)** if prompted, then **Run → Run All Cells**.

Look for `Valid cells per band: [18, 18]` and a northwest elevation changing from **0 to 1020 m**. The final cell prints “Offline examples complete” unless you enabled the live observation. To stop JupyterLab, press **Ctrl+C** in the terminal and confirm if asked. Next time, open the same folder and run only the last line for your system.

### If the notebook does not start

- **`Jupyter command 'jupyter-lab' not found` or `No module named jupyterlab`.** Rerun the install line above in the notebook folder. Once it succeeds, use the launch line exactly as shown. `-m jupyterlab` starts the installed Python module directly.
- **`No module named klab_client` in a cell.** Register the environment with `.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name klab-handbook --display-name "k.LAB Handbook"` on Windows. On macOS or Linux use `.venv/bin/python` in place of `.\.venv\Scripts\python.exe`. Choose **Kernel → Change Kernel → k.LAB Handbook** and run the cells again.
- **A TIFF cannot be opened.** Check that both downloaded `.tif` files appear beside `elevation.ipynb` in JupyterLab's file browser.

## Optional live observation

Use a running four-service distribution with the `klab.staging.vxii` project, its `staging.vxii.test.pythonparity.constant` model, the `imod` worldview and your own ENGINE certificate. The offline examples work with just the downloads. To run the live cell, set `KLAB_NOTEBOOK_LIVE=1` in the launching environment (PowerShell: `$env:KLAB_NOTEBOOK_LIVE="1"`; POSIX: `export KLAB_NOTEBOOK_LIVE=1`) and restart JupyterLab. Set `KLAB_HUB_URL` if your certificate names another issuing hub, and `KLAB_CERT` if you keep it outside `~/.klab/klab.cert`.

The live example authenticates to that hub, uses the four standard loopback services, creates a temporary twin, observes elevation and checks three indexed values of **123.25 m**. It releases the context and session on exit. For other projects use a quality and a model available on your deployment. [Python application setup](../developers/python/index.md) · [Read scientific data](../developers/python/data.md)
