This page outlines the steps for preparing to analyze EEG data with the MNE-BIDS-Pipeline

# Installing the software
1. [Download and install Anaconda](https://www.anaconda.com/download)
2. Open an Anaconda prompt and install [`mne`](https://mne.tools/stable/install/index.html) with full dependencies in its own environment
```Bash
conda update --name=base conda  # Update conda first
conda create --channel=conda-forge --strict-channel-priority --name=mne mne
```
3. Install the [`MNE-BIDS-Pipeline`](https://mne.tools/mne-bids-pipeline/stable/getting_started/install.html) in the `mne` environment
```Bash
conda install --channel=conda-forge mamba  # Recommended
mamba install --override-channels --channel=conda-forge --name=mne mne-bids-pipeline
```
To test the installation:
```Bash
mne_bids_pipeline --version
```
4. Install [`MNE-ICALabel`](https://mne.tools/mne-icalabel/stable/index.html) for automated labeling of ICA components
```Bash
conda install --channel=conda-forge --name=mne mne-icalabel
```
To test the installation:
```Bash
mne_icalabel-sys_info
```
# Convert data to BIDS format

# Configure the pipeline