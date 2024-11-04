This page outlines the steps for setting up and running the MNE-BIDS-Pipeline to process EEG data for the HELIOS-BD project.

# Installing the software
1. [Download and install Anaconda](https://www.anaconda.com/download)

2. Open an Anaconda prompt and install [`mne`](https://mne.tools/stable/install/index.html) with full dependencies in its own environment
```Bash
conda update --name=base conda  # Update conda first
conda create --channel=conda-forge --strict-channel-priority --name=mne mne
```

3. Install [`mne-bids`](https://mne.tools/mne-bids/stable/index.html) in the `mne` environment
```Bash
conda install --channel=conda-forge --no-deps --name=mne mne-bids
```

4. Install the [`MNE-BIDS-Pipeline`](https://mne.tools/mne-bids-pipeline/stable/getting_started/install.html) in the `mne` environment
```Bash
conda install --channel=conda-forge --name=mne mne-bids-pipeline
```

5. Install [`MNE-ICALabel`](https://mne.tools/mne-icalabel/stable/index.html) for automated labeling of ICA components
```Bash
conda install --channel=conda-forge --name=mne mne-icalabel
```

# Convert data to BIDS format

Before using the `MNE-BIDS-Pipeline`, data must be converted to BIDS format. This can be done using the following script (adapt as necessary).

```Python
# -*- coding: utf-8 -*-
"""
Created on Thu May  2 10:14:49 2024

@author: jmarti2

This script creates the HELIOS-BD eeg data structure if it does not exist for 
the specified subject(s). If the data structure does exist, the data for the 
specified subjects are added (or overwritten) in BIDS format. See the following 
references for further detail:

Pernet, C., Appelhoff, S., Flandin, G., Phillips, C., Delorme, A., & 
    Oostenveld, R. (2019). BIDS-EEG: an extension to the Brain Imaging Data 
    Structure (BIDS) Specification for electroencephalography.
    
Appelhoff, S., Sanderson, M., Brooks, T. L., van Vliet, M., Quentin, R., 
    Holdgraf, C., ... & Jas, M. (2019). MNE-BIDS: Organizing 
    electrophysiological data into the BIDS format and facilitating their 
    analysis. Journal of Open Source Software, 4(44).
    
Gramfort, A., Luessi, M., Larson, E., Engemann, D. A., Strohmeier, D.,
   Brodbeck, C., ... & Hämäläinen, M. S. (2014). MNE software for processing
   MEG and EEG data. neuroimage, 86, 446-460.

"""

import pathlib as pl
from pprint import pprint
import json

import numpy as np
import mne
from mne_bids import (
    BIDSPath,
    write_raw_bids,
    make_dataset_description,
)

# %matplotlib qt


# Assuming the helios datastore \\cmvm.datastore.ed.ac.uk\cmvm\scs\groups\HELIOS-BD
# is mapped to Z:\
datastore = pl.Path(r"Z:\Part B")

# Specify which subjects to work with
subjects = [
    "3001", "3002"  # etc.
]

# Can be ['ssvep'], ['vep'], or ['ssvep', 'vep'] depending on which data are
# available for the specified subjects.
task = "ssvep"

# bids_root = datastore / "helios_bd_eeg" - this is where the data should be 
# written to. If it does not exist, it will be created. 
bids_root = pl.Path(rf"C:\helios_bids_{task}")

# Event lables/codes
event_id = {
    "Lum/1": 1,
    "Lum/2": 2,
    "Lum/3": 3,
    "Lum/4": 4,
    "LM/1": 5,
    "LM/2": 6,
    "LM/3": 7,
    "LM/4": 8,
    "S/1": 9,
    "S/2": 10,
    "S/3": 11,
    "S/4": 12,
    "Bad": 999,
}


# Loop over the subjects
for sub in subjects:
    # Say what is happening
    print(f"***** {sub}: {task} *****")
    
    # Get the BDF filename
    fname = datastore / f"{task.upper()}_data/{sub}_{task.upper()}.bdf"
    
    # Load the raw data
    raw = mne.io.read_raw_bdf(
        input_fname=fname,
        # TODO -- figure out a way to include these in analysis -- on ignore?
        misc=[
            "EXG1",
            "EXG2",
            "EXG3",
            "EXG4",
            "EXG5",
            "EXG6",
            "EXG7",
            "EXG8",
        ],
        infer_types=True,
    )
    
    # Find the events
    events = mne.find_events(
        raw, stim_channel="Status", initial_event=False
    )

    # TODO: double check this with Jasna's scripts
    # Get the conditions as they are not correctly defined
    # trialnum / condition / angle / hit / RT
    result = np.loadtxt(
        datastore / f"{task.upper()}_data/{sub}_{task.upper()}.result"
    )
    # Here we fix any known problems with the events.
    if len(result) != len(events):
        if sub == "1017" and task == "vep":
            # Script froze and some trials at the end of block 11 were lost
            # during a pause, while three of them ocurred when participant
            # was not looking. We will edit the behavioral file accordingly
            # -- first 56 trials in that block are OKand the next three
            # should be discarded - but there were early button presses on
            # each so will be thrown away anyway. No need to do anything
            # else.
            result = np.vstack(
                [result[0 : 66 * 10 + 59, :], result[66 * 11 :]]
            )
        elif sub == "1017" and task == "ssvep":
            # First two trials missing as the participant started the task
            # before we started the recording
            result = result[2:, :]
        elif sub == "1023" and task == "vep":
            # An SSVEP practice block was recorded erroneously at the end
            # as we forgot to stop the VEP recording before starting SSVEP
            events = events[0:792:, :]
        elif sub == "1026" and task == "vep":
            # An SSVEP practice block was recorded erroneously at the end
            # as we forgot to stop the VEP recording before starting SSVEP
            events = events[0:792:, :]
        elif sub == "3001" and task == "vep":
            # An SSVEP practice block was recorded erroneously at the end
            # as we forgot to stop the VEP recording before starting SSVEP
            events = events[0:792:, :]
        elif sub == "3012" and task == "ssvep":
            # Practice trials were recorded erroneoulsy at start of exp
            events = events[16:]
        else:
            print("Incorrect number of events! Please check and fix.")

    # Exclude incorrect trials and those with button presses
    for i in range(len(result)):
        if result[i, 4] != 0:  # If RT is not 0
            events[i, 2] = 999  # Throw away
        elif result[i, 2] == 0:  # If target (horizontal)
            events[i, 2] = 999  # Throw away
        else:
            events[i, 2] = result[i, 1]

    # Do the bids
    bids_path = BIDSPath(subject=sub, task=task, root=bids_root)

    # Set the montage
    bs_montage = mne.channels.make_standard_montage("biosemi64")
    raw.info["line_freq"] = (
        50  # Specify power line frequency as required by BIDS.
    )
    # Write the BIDS
    write_raw_bids(
        raw,
        bids_path=bids_path,
        events=events,
        event_id=event_id,
        montage=bs_montage,
        overwrite=True,
        verbose=False,
    )

# %% Add dataset description

how_to_acknowledge = """\
If you reference this dataset in a publication, please acknowledge its \
authors, etc."""

make_dataset_description(
    path=bids_path.root,
    name=task,
    authors=["Joe Blogs"],
    how_to_acknowledge=how_to_acknowledge,
    acknowledgements="""\
Thanks to recruitment organizations, etc.""",
    data_license="",
    ethics_approvals=[""],  # noqa: E501
    funding=["Wellcome 226787/Z/22/Z"],
    references_and_links=[],
    doi="",
    overwrite=True,
)

desc_json_path = bids_path.root / "dataset_description.json"
with open(desc_json_path, "r", encoding="utf-8-sig") as fid:
    pprint(json.loads(fid.read()))
```

# Configure the pipeline

The `MNE-BIDS-Pipeline` uses a single configuration file to set the parameters necessary for the EEG analysis. You can read more about all of the available options [here](https://mne.tools/mne-bids-pipeline/stable/settings/general.html). The script below is configured to process the VEP or SSVEP data for a selection of subjects. Simply set the `Subjects` and `task` parameter accordingly before proceeding to the next step and running the pipeline. Note that, by passing al list of subjects, you can process up to four subjects in parallel.

```Python
# -*- coding: utf-8 -*-
"""
Created on Tue Oct 22 15:01:44 2024

@author: jmarti2

MNE-BIDS-Pipeline configuration file for analysing VEP and SSVEP data for the
HELIOS-BD project. Check the documentation online for further options and more
detailed explanations of the configuration parameters.

"""
##############################################################
# Set these values appropriately before running the pipeline 
subjects = ['3027']
task = 'vep'

# Sets the appropriate output directories
bids_root = fr"C:\helios_bids_{task}"
deriv_root = fr"C:\helios_bids_{task}\derivatives\mne-bids-pipeline-{task}"

# Use to exclude subjects
exclude_subjects = []

ch_types = ["eeg"]
data_type = "eeg"
eeg_reference = "average"  # EEG reference to use
eeg_template_montage = (
    "biosemi64"  # Apply 64-channel Biosemi 10/20 template montage:
)
analyze_channels = "ch_types"
plot_psd_for_runs = "all"  # For which runs to add a power spectral density (PSD) plot to the generated report.
random_state = (
    42  # Passed to ICA and decoding algos to ensure reproduicibility
)
# Break detection
find_breaks = (
    True  # Automatically find break periods, and annotate them as BAD_break.
)
min_break_duration = 15.0
t_break_annot_start_after_previous_event = 5.0
t_break_annot_stop_before_next_event = 5.0

# Filtering
l_freq = 0.1  # The low-frequency cut-off in the highpass filtering step.
h_freq = 40.0  # The high-frequency cut-off in the highpass filtering step.
notch_freq = (50)  # Notch filter frequency. More than one frequency can be supplied
epochs_decim = 4  # Decimate epochs to 256 Hz
conditions = [
    "Lum",
    "LM",
    "S",
    "Lum/1",
    "Lum/2",
    "Lum/3",
    "Lum/4",
    "LM/1",
    "LM/2",
    "LM/3",
    "LM/4",
    "S/1",
    "S/2",
    "S/3",
    "S/4",
]

# Set the task specific parameters
if task == 'vep':
    epochs_tmin = -0.2  # The beginning of an epoch, relative to the respective event, in seconds.
    epochs_tmax = 0.8  # The end of an epoch, relative to the respective event, in seconds.
elif task == 'ssvep':
    epochs_tmin = -0.2
    epochs_tmax = 2.5
else:
    raise RuntimeError(f"Task {task} not currently supported")
    
baseline = (-0.1, 0)  # Beginning of epoch until time point zero

# Artifact removal
spatial_filter = "ica"  # Use ica
ica_reject = "autoreject_local"  # Find local (per channel) thresholds and repair epochs before fitting ICA
ica_algorithm = "picard-extended_infomax"
ica_l_freq = 1.0
ica_max_iterations = 500
ica_n_components = 64 - 1
ica_decim = None
reject = "autoreject_local"  # Before and after ICA recommended

# Sensor level analysis
contrasts = [("Lum", "S"), ("Lum", "LM"), ("LM", "S")]

# No source estimation
run_source_estimation = False

# Execution
n_jobs = 4
```

# Running the pipeline
For more information on how to run the `MNE-BIDS-Pipeline` and what happens at the various processing stages, see the documentation online. The following three steps work well for our needs. 

1. First, run the preprocessing stage. 

```Bash
mne_bids_pipeline 'C:\Users\jmarti2\OneDrive - University of Edinburgh\wellcome\scripts\01a_mne_bids_config_ssvep.py' --steps=preprocessing
```

2. Now label the ICA components with the following script (adapt as necessary). See the [`MNE-ICALabel`](https://mne.tools/mne-icalabel/stable/index.html) documentation for further information. 

```Python
# -*- coding: utf-8 -*-
"""
Created on Wed May 29 10:36:12 2024

@author: jmarti2

This script uses mne_icalabel to label the ica components. Run this after
running the pipeline, and then run the pipeline again to ensure that the 'bad'
components are removed in the analysis.

Li, A., Feitelberg, J., Saini, A. P., Höchenberger, R., & Scheltienne, M. 
    (2022). MNE-ICALabel: Automatically annotating ICA components with ICLabel 
    in Python. Journal of Open Source Software, 7(76), 4484.
    
Gramfort, A., Luessi, M., Larson, E., Engemann, D. A., Strohmeier, D.,
   Brodbeck, C., ... & Hämäläinen, M. S. (2014). MNE software for processing
   MEG and EEG data. neuroimage, 86, 446-460.

"""

import pandas as pd
import mne
import mne_icalabel


subjects = [
    "3014"
]

# bids_root = op.join("../helios_bd_eeg/derivatives")
# subject = '1005'
task = 'ssvep'

# bids_path = BIDSPath(subject=subject, task=task, root=bids_root)
# mne_icalabel.annotation.write_components_tsv(ica, fname=r'C:\Users\jmarti2\OneDrive - University of Edinburgh\wellcome\helios_bd_eeg\derivatives\mne-bids-pipeline-vep\sub-1005\eeg\sub-1005_task-vep_channels.tsv')

for sub in subjects:
    fname_ica = rf"C:\helios_bids_{task}\derivatives\mne-bids-pipeline-{task}\sub-{sub}\eeg\sub-{sub}_task-{task}_proc-icafit_ica.fif"
    fname_epo = rf"C:\helios_bids_{task}\derivatives\mne-bids-pipeline-{task}\sub-{sub}\eeg\sub-{sub}_task-{task}_epo.fif"
    epo = mne.read_epochs(fname_epo)
    ica = mne.preprocessing.read_ica(fname_ica)
    mne_icalabel.label_components(epo, ica, "iclabel")
    df = pd.read_csv(
        rf"C:\helios_bids_{task}\derivatives\mne-bids-pipeline-{task}\sub-{sub}\eeg\sub-{sub}_task-{task}_proc-ica_components.tsv",
        sep="\t",
    )

    for key in ica.labels_:
        for i in ica.labels_[key]:
            # We can extract the labels of each component and exclude non-brain
            # classified components, keeping ‘brain’ and ‘other’. “Other” is a
            # catch-all that for non-classifiable components. We will stay on 
            # the side of caution and assume we cannot blindly remove these.
            if key in ['brain','other']:
                df.loc[i, "status"] = "good"
            else:
                df.loc[i, "status"] = "bad"

            df.loc[i, "ic_type"] = key
            df.loc[i, "annotate_author"] = "jtm"
            df.loc[i, "annotate_method"] = "iclabel"
    df.to_csv(
        rf"C:\helios_bids_{task}\derivatives\mne-bids-pipeline-{task}\sub-{sub}\eeg\sub-{sub}_task-{task}_proc-ica_components.tsv",
        sep="\t",
        index=False,
    )
```

3. Finally, run the full pipeline. This time, ICA components labelled as bad (i.e., channel noise, eye blinks, heart beat, etc.) will be rejected.
```Bash
mne_bids_pipeline 'C:\Users\jmarti2\OneDrive - University of Edinburgh\wellcome\scripts\01a_mne_bids_config_ssvep.py'
```
