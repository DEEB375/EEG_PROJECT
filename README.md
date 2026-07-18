Neural Fingerprint of Imagined Words from EEG
Overview
This project investigates whether imagined (silently thought, not spoken) words leave behind
a recognisable, multi-dimensional signature — a neural fingerprint — in EEG recordings.
Rather than treating this purely as a classification problem, the project builds a structured,
per-word description that combines several complementary types of analysis: how brain activity
changes over time, which frequency bands are involved, which electrodes are most informative,
and which patterns are confirmed independently by more than one analytical method.
Dataset
5 participants
24-channel EEG (international 10-20 system)
Sampling rate: 1000 Hz
4 imagined directional words (Right, Left, Up, Down) plus a resting-state
condition (Idle), used as a baseline
2 recording runs of 100 trials per participant; 4-second trials
After artefact rejection: 997 usable trials in total (≈200 per word/idle condition)
Methodology (pipeline overview)
Preprocessing — band-pass filtering (1–45 Hz), line-noise removal, common average
reference, and automatic rejection of high-amplitude artefact trials.
Fingerprint feature extraction — for every trial, signal power is computed per channel
(24), per frequency band (theta, alpha, low-beta, high-beta, gamma), and per 1-second time
window (4 windows across the trial), giving a 480-dimensional descriptor per trial. Features
are Z-score normalised per subject to remove amplitude differences between individuals.
Temporal and spectral profiling — channel × time and channel × band power maps for each
word (an ERP-like and a PSD-like view of the same data).
Topographic mapping — band power projected onto a scalp layout to visualise spatial
distribution per word.
Explainable AI (SHAP) — a random-forest classifier plus SHAP attribution identifies
which channel/band/time-window combinations matter most.
Deep learning (EEGNet + channel attention) — a compact convolutional network learns its
own channel weighting directly from the raw signal, independently of the hand-crafted
features above.
Statistical validation — permutation testing, leave-one-subject-out cross-validation,
an exhaustive sliding-window search, and Benjamini–Hochberg false-discovery-rate (FDR)
correction across the reported comparisons.
The Neural Fingerprint
For each word, a characteristic channel, frequency band, direction of power change, and time
window were identified and statistically validated:
Word
Channel
Band
Direction
Time window
Effect size (d)
p (raw)
q (FDR)
Significant
Right
CH13
alpha
↑ increase
3–4 s
0.26
0.0010
0.0025
✅
Left
CH11
theta
↓ decrease
2–3 s
0.12
0.135
0.135
❌
Up
CH23
gamma
↓ decrease
2–3 s
0.20
0.0114
0.0190
✅
Down
CH23
beta-low
↓ decrease
0–1 s
0.18
0.0228
0.0285
✅
Idle
CH22
gamma
↑ increase
3–4 s
0.33
0.0002
0.0010
✅
4 out of 5 word-specific descriptors remain statistically significant after FDR correction.
A key supporting result: three independent analytical methods — SHAP attribution, random-forest
feature importance, and the EEGNet channel-attention weights — converge on a common core set of
informative channels (14, 16, 18), despite making no shared assumptions about the data. This
cross-method agreement is a strong internal check on the reliability of the spatial component of
the fingerprint.
For completeness, standard classifiers (SVM, LDA, EEGNet) were also tested on the harder task of
telling all four imagined words apart from one another in a single trial; at the present sample
size this remains close to chance level (≈25–27%), consistent with much of the imagined-speech
literature at comparable scale. This does not affect the validity of the per-word descriptors
above, which are evaluated and validated independently.
Repository Structure
Code
Requirements
Code
Running the Pipeline
Scripts are numbered in the order they should be run. neural_fingerprint_v2.py requires the
raw EEG .mat files as input; all subsequent scripts can be run directly from the provided
data/ files without repeating preprocessing.
Notes and Limitations
The scalp topography figures use a standard, generic 10-20 channel layout as a plotting
aid; if exact electrode coordinates for the recording system become available, the
topographic maps should be regenerated with the true montage before drawing anatomical
conclusions from electrode position alone.
The study covers four semantically related directional words; generalisation to a larger,
more varied vocabulary has not been tested and is a natural direction for follow-up work.
