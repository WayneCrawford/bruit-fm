# The Noise Reduction Challenge

## Overview

The BRUIT-FM noise reduction challenge asks participants to reduce "noise" on an open dataset of real and synthetic broadband seafloor seismology data.
The dataset includes signals from earthquakes, ocean infragravity waves and seafloor currents. It also includes training datasets of synthetic data with solutions.

Participants are asked to remove or separate these signals to obtain the best earthquake and seafloor compliance signals, and to submit their outputs and codes to the [Jotform submission site](https://form.jotform.com/262153865166058).  We will evaluate the waveforms, the "compliances" and the simplicity of your codes.

Participants are invited to a community workshop (Paris, France, spring 2027), in which they will validate/update the evaluations and collaborate on a community paper describing the results, identifying promising pathways and proposing new directions. Attending the workshop is open to all participants at their own expense; separately, the top-ranked submission on the Kaggle leaderboard and the top-ranked Jotform submission  will each be offered an expense-paid trip to the workshop (see the competition Rules for details).

The  competition is open until the end of March 2027.

## Description

Seafloor seismology data can be used to study the structure and dynamics of the Earth using earthquakes, ambient noise and the movement of the seafloor under ocean waves ("compliance"). They also record signals from boats and whales, seafloor currents, and other biological, human and environmental factors. To best study any one of these processes, we would like to separate them from the other processes. This challenge focusses on two signals -- earthquakes and the seafloor compliance -- that we know can be significantly improved.

Participants are provided two challenge datasets, two training datasets, and tools to evaluate the success of their noise removal. Once they have trained on the training datasets, they are requested to apply their tools to the challenge datasets and to submit their codes and results (responses without codes are accepted as well, if necessary). We will evaluate the results based on:

1. The difference between the SYNTHETIC answer datasets and our references
2. The difference between the SYNTHETIC compliance and our reference.
3. Whether your submitted compliance estimate (SYNTHETIC and REAL) falls within the uncertainty bounds of our reference compliance value
4. The coherence between the `clean_for_compl` vertical channel and the pressure channel, for the SYNTHETIC and REAL answer datasets
5. The simplicity of the codes used for the calculations (number of lines, number of custom parameters) -- code is optional, but scores 0 on this criterion if missing

We will then organize a community workshop to:
- Validate/improve our evaluations
- Identify promising pathways for improvement and/or expansion to other signal components (e.g. signal-to-noise of earthquake arrivals in the REAL dataset).
- Write a community paper on the results.

The best results (values and codes) will be added to the dataset, as a reference for future work.

## Evaluation

Submissions are evaluated for

- Noise reduction:
  - Variance of the answer dataset
  - Pressure-vertical coherence for the `clean_for_compl` dataset
- Signal deformation:
  - Difference between the synthetic dataset answers and their ideal values
- Ease of use:
  - Code clarity
  - Code brevity
  - The number of manually-set parameters used to obtain the results

We will compute metrics for all of the above evaluation parameters and post them on the BRUIT-FM Challenge webpage

A final evaluation will be made using metrics decided on during a post-submission workshop including the challenge participants.

## The dataset

Participants should download the dataset from the [Zenodo repository](https://doi.org/10.5281/zenodo.17132828).

Training datasets are located in the `TRAINING/MAIN` (one 10-day synthetic dataset) and `TRAINING/MASS` (100 1-day synthetic datasets) folders. Each training dataset consists of:

- A "noisy" datafile (`{NAME}_noisy.mseed`)
- "Answer" files to compare with your results, tagged `_REF_` so they never collide with your own output of the same name:
  - "Cleaned for earthquakes" data (`{NAME}_REF_clean_for_eq.mseed`)
  - "Cleaned for compliance" data (`{NAME}_REF_clean_for_compl.mseed`)
  - Estimated compliance in (Pa^{-1}) (`{NAME}_REF_compliance_Pa-1.csv`)
  - Estimated compliance in raw data units (`{NAME}_REF_compliance_COUNTS.csv`)

Each directory contains a StationXML inventory file (`{DIR_NAME}_inv.xml`), needed to calculate compliance in (Pa^{-1}) (not required).

Challenge datasets are located in the `CHALLENGE/REAL` and `CHALLENGE/SYNTH` directories. Each contains one "noisy" datafile and one StationXML inventory file.

## The CODES/ directory

The `CODES/` directory is split into three subfolders:

- **`CODES/examples/`** -- `step0_*.py` through `step4_*.py`: one example pipeline (using tiskitpy) for reading, processing the data, and writing the answer files. Just one worked example, not the only way to approach the challenge.
- **`CODES/evaluation/`** -- `eval_*.py`: the same codes we use to evaluate your submissions, so you can self-check your training results before attempting the real challenge data.
- **`CODES/submission/`** -- `build_kaggle_submission.py` (generates a CSV for submisstion to the Kaggle site) and `zip_submission.py` (validates and packages your full submission for the Jotform site).

## Submission Files

For each datafile in the `CHALLENGE/*` directories, participants should create one or more of the following files:

- Waveform data cleaned of everything except earthquakes (`{NAME}_clean_for_eq.mseed`);
- Waveform data cleaned of everything except seafloor compliance (`{NAME}_clean_for_compl.mseed`);
- Seafloor compliance, in units of data (COUNTS) or Pa^{-1};
- A CSV file containing samples from the waveform data, created using the provided Python script `build_kaggle_submission.py`.

The CSV file should be submitted to this competition. The other files should be submitted, along with a manifest file (see below), to our Jotform site. The created files should be submitted with a manifest file and, optionally, the source code used.

File formats are specified in [Crawford et al., 2026](https://doi.org/10.48550/arXiv.2606.05941) and example codes to read and process the data are provided in the repository's `CODES/` directory.

The manifest file should be a JSON file containing the following fields:

```json
{
  "submission_format_version": "1.0",
  "dataset_version": "3.1",
  "nickname": "SilverSurfer",
  "license": "MIT",
  "software_entry_point": "code/process.py",
  "notes": "Optional participant comments"
}
```

`license` may be `null` if your code isn't openly licensed. `software_entry_point` may be `null` if you aren't submitting any code (see "Ease of use" above -- this is allowed, but scores 0 on that criterion).


## Links

- [The dataset](https://doi.org/10.5281/zenodo.17132828).  Includes example processing, submission, and evaluation codes.
- [Kaggle competition site](https://www.kaggle.com/competitions/the-bruit-fm-open-data-noise-reduction-challenge).  Presents the challenge and specifies [data](https://www.kaggle.com/competitions/the-bruit-fm-open-data-noise-reduction-challenge/data) formats.
- [Competition submission site](https://form.jotform.com/262153865166058)
- [Examples of processing the REAL dataset](CHALLENGE/EXAMPLE.zip).
- [Article preprint](https://doi.org/10.48550/arXiv.2606.05941)

# Results of our processing

Here are the results of processing the "REAL" dataset using [tiskitpy](https://tiskitpy.readthedocs.io).  The "REAL" dataset consists of 8 days of data, sampled at 1 sps, from the ARC-EN-SUB experiment near the RAINBOW hydrothermal field.
There are lots of earthquakes and a relatively weak infragravity wave signal.
Our processing codes are available with [the dataset](https://doi.org/10.5281/zenodo.17132828).

Can you do better?

### Original data

[run_original.py](CHALLENGE/RAINBOW_files/run_original.py)

#### Waveforms

![Original waveforms](CHALLENGE/RAINBOW_files/plots/original.waveforms.png)

#### Compliance

*Not enough coherence to calculate compliance*



### After rotation and transfer function noise removal

[run_tiskit.py](CHALLENGE/RAINBOW_files/run_tiskit.py)

#### Z Waveform

![Cleaned Z Waveform](CHALLENGE/RAINBOW_files/plots/tiskit.z_waveform.png)

#### Compliance

![Cleaned Z Compliance](CHALLENGE/RAINBOW_files/plots/tiskit_compliance_Pa-1.png)



#### Manual select time spans to avoid

We get a better result if we manually identify glitches and other anomalous noise to avoid:

[run_tiskit_avoid.py](CHALLENGE/RAINBOW_files/run_tiskit_avoid.py)

##### Z Waveform

![Manual Waveforms](CHALLENGE/RAINBOW_files/plots/tiskit-avoid.z_waveform.png)

##### Compliance

Compliance gets to higher frequencies, but is probably too low at the highest frequencies (not accounting for noise on pressure channel)

![Manual Compliance](CHALLENGE/RAINBOW_files/plots/tiskit-avoid_compliance_Pa-1.png)


### More details available [here](CHALLENGE/RAINBOW_details/README.md)


Coming!

# Data and submission formats

See [here](https://www.kaggle.com/competitions/the-bruit-fm-open-data-noise-reduction-challenge)
