[workspace]
channels = ["https://prefix.dev/conda-forge", "conda-forge"]
name = "torchsparse_px"
platforms = ["linux-64",]

[dependencies]
# We need a python version that is compatible with pytorch
python = ">=3.11,<3.13"
sparsehash = ">=2.0.4,<3"
tqdm = ">=4.67.1,<5"

[pypi-dependencies]
torch = { version = ">=2.5.1", index = "https://download.pytorch.org/whl/cu124" }
torchvision = { version = ">=0.20.1", index = "https://download.pytorch.org/whl/cu124" }
rootpath = "*"

[tasks]
build_ts = { cmd = "python setup.py install", env = {MAX_JOBS = "4" }}
install-custom = "pip install -e ./deps/torchsparse "

