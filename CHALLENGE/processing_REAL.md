# An example of processing

Here are the results of processing the "REAL" Challenge dataset using [tiskitpy](https://tiskitpy.readthedocs.io).  The "REAL" dataset consists of 8 days of data, sampled at 1 sps, from the ARC-EN-SUB experiment near the RAINBOW hydrothermal field.
There are lots of earthquakes and a relatively weak infragravity wave signal.
Our processing codes are available with [the dataset](https://doi.org/10.5281/zenodo.17132828).

A more detailed example of processing the same data is available [here](RAINBOW_details/README.md)

## Original data

[run_original.py](CHALLENGE/RAINBOW_files/run_original.py)

### Waveforms

![Original waveforms](CHALLENGE/RAINBOW_files/plots/original.waveforms.png)

### Compliance

*Not enough coherence to calculate compliance*



## After rotation and transfer function noise removal

[run_tiskit.py](CHALLENGE/RAINBOW_files/run_tiskit.py)

### Z Waveform

![Cleaned Z Waveform](CHALLENGE/RAINBOW_files/plots/tiskit.z_waveform.png)

### Compliance

![Cleaned Z Compliance](CHALLENGE/RAINBOW_files/plots/tiskit_compliance_Pa-1.png)



### Manual select time spans to avoid

We get a better result if we manually identify glitches and other anomalous noise to avoid:

[run_tiskit_avoid.py](CHALLENGE/RAINBOW_files/run_tiskit_avoid.py)

#### Z Waveform

![Manual Waveforms](CHALLENGE/RAINBOW_files/plots/tiskit-avoid.z_waveform.png)

#### Compliance

Compliance gets to higher frequencies, but is probably too low at the highest frequencies (not accounting for noise on pressure channel)

![Manual Compliance](CHALLENGE/RAINBOW_files/plots/tiskit-avoid_compliance_Pa-1.png)



