# Run the handbook examples in a notebook

You can check two elevation bands and compare two survey dates on your own computer. The examples use small synthetic staging data distributed with the handbook. The default run is offline after package installation.

1. Save these three files in one directory and keep their filenames. Use **Save link as** if your browser displays the notebook as text. [Notebook](elevation.ipynb) · [Two staging bands](staging-bands.tif) · [Two survey dates](staging-dates.tif)
2. Install Git and Python 3.11 or newer. Open a terminal in that directory and run `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `. .venv/bin/activate` in a POSIX shell.
3. Install the tested client and the notebook environment, then launch JupyterLab.

```sh
python -m pip install "klab-python-client[analysis,local] @ git+https://github.com/integratedmodelling/klab-services.git@56c065330f2d68a1b7b866b64fd6854d65e4e189#subdirectory=python-client" jupyterlab ipykernel
python -m jupyter lab
```

Open **elevation.ipynb**, choose the Python kernel from this environment and select **Run All Cells**. If the kernel picker shows another environment, register this one with `python -m ipykernel install --user --name klab-handbook --display-name "k.LAB Handbook"`, then select **k.LAB Handbook**. If a data file is missing, put it beside the notebook.

The first example checks the band labels, metres and valid zero. Each band has 18 valid cells out of 20. The second compares the dates: the northwest cell changes from 0 to 1020 m, and two different positions are missing on each day. The assertions make a changed file or reversed order visible.

## Optional live observation

Use a running four-service distribution with the `klab.staging.vxii` project, its `staging.vxii.test.pythonparity.constant` model, the `imod` worldview and your own ENGINE certificate. The offline examples work with just the downloads. To run the live cell, set `KLAB_NOTEBOOK_LIVE=1` in the launching environment (PowerShell: `$env:KLAB_NOTEBOOK_LIVE="1"`; POSIX: `export KLAB_NOTEBOOK_LIVE=1`) and restart JupyterLab. Set `KLAB_HUB_URL` if your certificate names another issuing hub, and `KLAB_CERT` if you keep it outside `~/.klab/klab.cert`.

The live example authenticates to that hub, uses the four standard loopback services, creates a temporary twin, observes elevation and checks three indexed values of **123.25 m**. It releases the context and session on exit. For other projects use a quality and a model available on your deployment. [Python application setup](../developers/python/index.md) · [Read scientific data](../developers/python/data.md)
