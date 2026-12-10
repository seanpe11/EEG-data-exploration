# EEG-data-exploration

Exploring the CHB-MIT Scalp EEG dataset: loading, band-pass filtering, power spectral density,
short-time Fourier transform, and inter-channel coherence around a seizure.

Started as a take-home exercise, December 2026. The notebook runs in Google Colab; this repo
keeps the exported notebook, figures and notes. Raw EDF files are not committed; fetch them
from PhysioNet: https://physionet.org/content/chbmit/1.0.0/

Runnable copy on Colab: https://colab.research.google.com/drive/1lZJ6qtG9C2skwLvl8PObCX2V2gXNcBIX

## Layout
- `notebooks/` — exported Colab notebook(s)
- `figures/` — saved plots
- `notes/` — concept and method notes (copies of the notes I keep in my Obsidian vault, one file
  per concept) and the AI-use statement
- `dataset/` — local copy of the CHB-MIT files used, gitignored
