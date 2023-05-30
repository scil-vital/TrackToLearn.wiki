# Troubleshooting

## Installation

### `python-spams` fails to build when installing scilpy==1.3.0

You may receive the error
```
AttributeError: module 'numpy.__config__' has no attribute 'blas_opt_info'
```
when installing `scilpy==1.3.0` as per the README.

There is currently a problem with `python-spams` on PyPi, which is required by `dmri-amico==1.2.*` which is required by `scilpy==1.3.0`, which is required by Track-to-Learn. The problem comes from a missing attribute in numpy (`blas_opt_info`), which was removed in `numpy>1.2.0). 

The hackish way to circumvent this problem is to revert to `numpy==1.2.0` before installing `scilpy==1.3.0`, but after installing the requirements. Then, installing a more recent version i.e. `numpy==1.21.6` will work.

Overall, the install steps become:
```
pip install -r requirements.txt
# Install some specific requirements directly from git
pip install numpy==1.20.0
SKLEARN_ALLOW_DEPRECATED_SKLEARN_PACKAGE_INSTALL=True pip install git+https://github.com/scilus/scilpy@1.3.0#egg=scilpy
pip install numpy==1.21.6
pip install git+https://github.com/scil-vital/dwi_ml#egg=dwi_ml
pip install git+https://github.com/scilus/ismrm_2015_tractography_challenge_scoring.git
# Load the project into the environment
pip install -e .
```

### Getting error `RuntimeError: CUDA error: no kernel image is available for execution on the device`

CUDA is looking for a CUDA-cabable GPU but has not found one. This either means that your computer has no GPU or no CUDA-compatible GPU (only recent-ish Nvidia GPUs are suported). You will need to change the torch packages versions in `requirements.txt` to install the CPU version of Pytorch. 

Concretely, replace `+cu111` by `+cpu` on lines 106 and 108 in `requirements.txt`.

## Tracking

### Streamlines are random, bunched up and tracking fails when using default parameters

You may be using fODFs computed in the `tournier07` basis, likely coming from MRtrix. If so, please specify `--sh_basis=tournier07` and SHs will be converted to the `descoteaux07` basis, which is currently the only basis supported.

# Contributing

Do you feel like something is missing from this wiki ? Do not hesitate to add it !
