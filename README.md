# GPU setup for Ubuntu 16.04

[setup.sh](setup.sh) records the environment used for a Google Cloud GPU instance with NVIDIA 384 drivers and cuDNN 7 for CUDA 9.0.

The script changes system package sources and installs older packages with elevated privileges. Review the commands and download locations before reproducing the environment on a disposable VM. The commented Conda and CUDA steps document manual setup.
