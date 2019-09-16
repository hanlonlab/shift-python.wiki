## Installation:

- Download our latest release from our [GitHub Releases Page](https://github.com/hanlonlab/shift-python/releases):
    - macOS: shift-python_x.x.x_conda_macos.zip
    - Ubuntu (including Windows Subsystem for Linux): shift-python_x.x.x_conda_linux.zip

- Unzip the downloaded file to somewhere you like.

- In the Terminal:

```bash
cd [directory-you-unzipped-the-package]
conda create -n shift python=3.7 anaconda -y
conda activate shift
conda update --all -y
conda install *.tar.bz2
conda clean --all -y
```

## Module:

```python
import shift
```