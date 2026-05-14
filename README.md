# ECG Signal Denoising and Heart Rate Detection

## Project Overview

This project performs ECG signal preprocessing and heart rate estimation using digital signal processing techniques.

The ECG signal is obtained from the MIT-BIH Arrhythmia Database and processed using:
- Butterworth Bandpass Filtering
- R-peak detection
- RR interval analysis

The project estimates heart rate in Beats Per Minute (BPM) from the processed ECG signal.

## Features

- ECG signal loading using WFDB
- Signal denoising using Butterworth Bandpass Filter
- R-peak detection using scipy.signal.find_peaks
- Heart rate estimation using RR intervals
- ECG visualization using Matplotlib

## Technologies Used

- Python
- NumPy
- SciPy
- Matplotlib
- WFDB
- Pandas

## Workflow

1. Load ECG signal from PhysioNet MIT-BIH dataset
2. Extract ECG channel and sampling frequency
3. Apply Butterworth Bandpass Filter (0.5 Hz – 40 Hz)
4. Detect R-peaks
5. Calculate RR intervals
6. Estimate heart rate in BPM
7. Visualize ECG signal and detected peaks

## Results

- Successful ECG denoising
- Accurate R-peak detection
- Estimated Average BPM: ~76 BPM

## Future Improvements

- Arrhythmia detection
- Real-time ECG analysis
- Deep learning-based classification
- ECG anomaly detection

## Installation

```bash
pip install -r requirements.txt