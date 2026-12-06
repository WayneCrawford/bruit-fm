# NOISE REDUCTION CHALLENGE: REAL DATA

The REAL Challenge dataset consists of 8 days of data from near the RAINBOW hydrothermal field (Mid-Atlantic Ridge, 36°N).
It contains lots of local earthquakes and the infragravity wave signal is relatively weak.
Data, our processing codes (using [tiskitpy](https://github.com/WayneCrawford/tiskitpy)) and results are provided with the datasets.


## Original data

Code used: [run_original.py](../RAINBOW_files/run_original.py)

### Waveforms

![Original waveforms](../RAINBOW_files/plots/original.waveforms.png)

### Z Channel Probabilistic Power Spectral Density

![Original Z-channel PPSD](../RAINBOW_files/plots/original.Z-PPSD.png)

### Z-H Coherence

![Waveforms](../RAINBOW_files/plots/original.ZHcoher.png)

### Z-H Transfer function

![Waveforms](../RAINBOW_files/plots/original.ZHrf.png)



## After rotation and transfer function noise removal

Code used: [run_clean.py](../RAINBOW_files/run_clean.py)

### Z waveform comparison

![Z waveforms](../RAINBOW_files/plots/tiskit.z_compare.png)

### Z Power Spectral Density comparison

![Cleaned PSDs](../RAINBOW_files/plots/tiskit.sd_compare.png)

### Best Z-H Coherence

![Cleaned Coherence](../RAINBOW_files/plots/tiskit.ZHcoher.png)

### Best Compliance

![Cleaned Compliance](../RAINBOW_files/plots/tiskit_compliance_Pa-1.png)



## Cleaned, plus removal of manually identified glitches and other anomalies

Code used: [run_tiskit_avoid.py](../RAINBOW_files/run_tiskit_avoid.py)

### Z waveform comparison

![Z waveform comparison](../RAINBOW_files/plots/tiskit-avoid.z_compare.png)

### Z Power Spectral Density comparison

![PSD comparison](../RAINBOW_files/plots/tiskit-avoid.sd_compare.png)

### Best Z-H Coherence

![Coherence](../RAINBOW_files/plots/tiskit-avoid.ZHcoher.png)

### Best Compliance

![Compliance](../RAINBOW_files/plots/tiskit-avoid_compliance_Pa-1.png)


