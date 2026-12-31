# Digitale Signaal Verwerking

Assignments for a Digital Signal Processing course (2018), written as Jupyter notebooks. Each week covers one topic, with code, plots, audio and written answers.

| Week | Notebook | Topic |
| --- | --- | --- |
| 1 | `complex numbers.ipynb` | Continuous and discrete signals, complex exponentials, polar form |
| 2 | `convolution.ipynb` | Spectra and convolution of audio (gunshot and violin) |
| 3 | `fourier.ipynb` | Fourier series and transforms, Bode plots, Butterworth filters |
| 4 | `dft_assignment.ipynb` | Spectrograms, resampling, a DFT from scratch, smoothing EEG data, low and high pass filters |

## Requirements

- Python 3.12 or newer (tested with 3.13)
- The packages in `requirements.txt`: NumPy, SciPy, Matplotlib, pandas, SymPy, resampy and Jupyter Notebook

## How to run

Run these commands in PowerShell from the project folder.

1. Create a virtual environment:

   ```powershell
   py -3.13 -m venv .venv
   ```

2. Install the packages:

   ```powershell
   .venv\Scripts\python -m pip install -r requirements.txt
   ```

3. Start Jupyter, open a notebook and choose **Run > Run All Cells**:

   ```powershell
   .venv\Scripts\python -m notebook
   ```

On macOS or Linux, use `python3` instead of `py -3.13` and `.venv/bin/python` instead of `.venv\Scripts\python`.

The notebooks load their data with relative paths, so keep the folder structure as it is. In VS Code you can also open a notebook directly and select the `.venv` kernel.

Part 2 of week 4 uses a random sine wave, so its plots differ on every run.

## Project layout

```text
.
├── Week 1/
│   ├── complex numbers.ipynb
├── Week 2/
│   └── convolution.ipynb
├── Week 3/
│   └── fourier.ipynb
├── Week 4/
│   ├── dft_assignment.ipynb
│   ├── eeg.csv                         EEG data (tab-separated)
│   └── muziek_48kHz.wav                Music for the resampling assignment
├── convolution/                        Audio used by week 2
│   ├── gunshot.wav
│   └── violin.wav
├── .gitignore
├── requirements.txt
└── README.md
```
