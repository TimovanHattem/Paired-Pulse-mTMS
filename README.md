# Probing Paired-Pulse Interactions in Human Hand Motor Circuits Using Multi-Locus TMS

Interactions between cortical motor regions contribute to the modulation of corticospinal output. This project investigates cortico-cortical interactions in human hand motor circuits using multi-locus transcranial magnetic stimulation (mTMS), allowing independent stimulation of multiple cortical targets.
The experimental paradigm uses paired-pulse TMS to investigate how conditioning stimulation of the dorsal premotor cortex (PMd) or primary somatosensory cortex (S1) modulates corticospinal responses elicited by test stimulation of the primary motor cortex (M1-HAND). Corresponding M1–M1 control conditions are used to distinguish cortico-cortical interactions from effects related to stimulation of M1 itself.

The repository contains the analysis code for processing and quantifying paired-pulse motor-evoked potentials (MEPs), evaluating conditioning effects across interstimulus intervals (ISIs), and investigating the relationship between stimulation parameters, residual electric-field strength, and corticospinal responses.

The project comprises two experiments:

- **Experiment 1 (PMd–M1):** Investigation of cortico-cortical interactions between the dorsal premotor cortex and primary motor cortex.
- **Experiment 2 (S1–M1):** Investigation of cortico-cortical interactions between the primary somatosensory cortex and primary motor cortex.

The analyses accompany the manuscript:

...

## Running the analyses

Run the scripts in the order appropriate for your dataset and analysis:

1. **Preprocess EMG data**
2. **Extract MEP amplitudes**
3. **Quantify paired-pulse conditioning effects**
4. **Analyse cortico-cortical interactions across ISIs**
5. **Evaluate stimulation parameters and electric-field distributions**
6. **Generate statistical analyses and figures**

The scripts contain user-adjustable settings for selecting the experiment (PMd–M1 or S1–M1), stimulation condition, interstimulus intervals, MEP processing parameters, statistical analyses, and output/plotting options. Review these settings before running an analysis.

## Citation

If you use this code, please cite the associated publication:

...

## Contact

For questions about the experimental paradigm or analysis code, please contact:

**Timo van Hattem**  
Brain Networks & Plasticity Lab  
Hertie Institute for Clinical Brain Research  
University of Tübingen  
[timo.van-hattem@uni-tuebingen.de](mailto:timo.van-hattem@uni-tuebingen.de)
