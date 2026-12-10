---
id: MOC-EEG
aliases: []
tags: [moc, biosignals, eeg, signal-processing]
created: 2026-12-09T12:28
updated: 2026-12-09T22:54
---
# EEG — map of content

Study map for a five-part analysis of one seizure recording from the CHB-MIT Scalp EEG dataset.
Each concept below is one note, written in my own words after I can explain it without looking.
The question beside each link is the one the note has to answer.

## The analysis, and what each part needs

| Part | What it does | Concepts it needs |
| :--- | :--- | :--- |
| 1. Load and visualize | Three channels across pre-seizure, seizure, post-seizure | 1, 2, 3 |
| 2. Band-pass filter | Split into delta, theta, alpha, beta, gamma; raw vs alpha during the seizure | 4, 5 |
| 3. Power spectral density | Relative power per band in each period | 6 |
| 4. STFT spectrogram | Which bands shift at seizure onset | 7 |
| 5. Coherence | Coupling within a hemisphere and between hemispheres | 2, 8 |

## Concepts, in study order

How each one is studied: hear the explanation, say it back from memory, then write the note in my
own words. The next concept waits until the say-back holds. The Wikipedia links are background
reading, not the source of the note.

1. [[Sampling rate, Nyquist and aliasing]] — what is the fastest activity this recording can show, and why?
   - Wikipedia: [Nyquist–Shannon sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem) · [Aliasing](https://en.wikipedia.org/wiki/Aliasing)
2. [[EEG montages]] — what does a channel name like `F7-T7` mean, and which side of the head is it on?
   - Wikipedia: [10–20 system (EEG)](https://en.wikipedia.org/wiki/10%E2%80%9320_system_(EEG)) · [Electroencephalography](https://en.wikipedia.org/wiki/Electroencephalography)
3. [[Seizure phases]] — what separates pre-ictal, ictal and post-ictal EEG?
   - Wikipedia: [Ictal](https://en.wikipedia.org/wiki/Ictal)
4. [[Time domain vs frequency domain]] — what does it mean to say a signal "contains" 10 Hz?
   - Wikipedia: [Frequency domain](https://en.wikipedia.org/wiki/Frequency_domain)
5. [[Band-pass filters]] — Butterworth, order, zero-phase filtering, and why second-order sections?
   - Wikipedia: [Band-pass filter](https://en.wikipedia.org/wiki/Band-pass_filter) · [Butterworth filter](https://en.wikipedia.org/wiki/Butterworth_filter)
6. [[Power spectral density and Welch's method]] — how does window length set frequency resolution, and what is relative band power?
   - Wikipedia: [Spectral density](https://en.wikipedia.org/wiki/Spectral_density) · [Welch's method](https://en.wikipedia.org/wiki/Welch%27s_method)
7. [[STFT and spectrograms]] — why can't one plot be sharp in both time and frequency?
   - Wikipedia: [Short-time Fourier transform](https://en.wikipedia.org/wiki/Short-time_Fourier_transform) · [Spectrogram](https://en.wikipedia.org/wiki/Spectrogram)
8. [[Coherence]] — what does magnitude-squared coherence measure, and what does it not prove?
   - Wikipedia: [Coherence (signal processing)](https://en.wikipedia.org/wiki/Coherence_(signal_processing))

## Dataset

CHB-MIT Scalp EEG Database, PhysioNet: https://physionet.org/content/chbmit/1.0.0/

Facts below are read from `chb01-summary.txt`, not from memory.

| | |
| :--- | :--- |
| File | `chb01_03.edf`, one hour, subject chb01 |
| Sampling rate | 256 Hz |
| Channels | 23, bipolar (`FP1-F7`, `F7-T7`, `T7-P7`, `P7-O1`, …) |
| Seizure | starts 2996 s, ends 3036 s (40 s) |

## Frequency bands used

| Band | Range (Hz) |
| :--- | :--- |
| Delta δ | 0.5–4 |
| Theta θ | 4–8 |
| Alpha α | 8–13 |
| Beta β | 13–30 |
| Gamma γ | 30–100 |

## Decisions to make and write down

- Which three channels to plot, and why those.
- Where the pre-seizure and post-seizure windows sit, and how long they are.
- 60 Hz mains interference falls inside gamma: remove it with a notch filter, or leave it and say so.
- Which two channel pairs to use for coherence.

## Tools

`mne` (reading EDF files) · `scipy.signal` (`butter`, `sosfiltfilt`, `welch`, `stft`, `coherence`) · `numpy` · `matplotlib` · Google Colab

## Reading

- Shoeb, A. *Application of Machine Learning to Epileptic Seizure Onset Detection and Treatment.* MIT PhD thesis, 2009. The origin of the dataset.
