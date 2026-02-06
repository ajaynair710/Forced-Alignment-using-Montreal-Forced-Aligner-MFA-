# Forced Alignment using Montreal Forced Aligner (MFA)

## Overview

This repository contains an end-to-end implementation of **forced alignment** using the **Montreal Forced Aligner (MFA)**. Forced alignment is the process of automatically aligning speech audio with its corresponding textual transcript at the **word** and **phoneme** levels.

The project demonstrates:

* Installation and setup of MFA on **Windows**
* Preparation and validation of a speech corpus
* Execution of forced alignment using pretrained English models
* Visualization and verification of alignment outputs using **Praat**
* Generation and analysis of **TextGrid** files

This work was completed as part of an academic assignment on speech processing.

---

## Objectives

* Perform forced alignment between `.wav` audio files and `.txt` transcripts
* Generate word-level and phoneme-level time boundaries
* Visualize and verify alignment quality using Praat
* Understand the practical workflow of automatic speech-text alignment

---

## Repository Structure

```
.
├── corpus/
│   ├── wavs/
│   │   ├── F2BJRLP1.wav
│   │   ├── F2BJRLP2.wav
│   │   └── F2BJRLP3.wav
│   └── texts/
│       ├── F2BJRLP1.txt
│       ├── F2BJRLP2.txt
│       └── F2BJRLP3.txt
│
├── output/
│   ├── F2BJRLP1.TextGrid
│   ├── F2BJRLP2.TextGrid
│   └── F2BJRLP3.TextGrid
│
├── report.txt
└── README.md
```

---

## System Requirements

* **Operating System:** Windows 10 or later
* **Software:**

  * Anaconda (Python distribution)
  * Montreal Forced Aligner (MFA)
  * Praat (for visualization)

---

## Environment Setup (Windows)

### Step 1: Install Anaconda

Download and install Anaconda from:
[https://www.anaconda.com/download](https://www.anaconda.com/download)

---

### Step 2: Create Conda Environment

Open **Anaconda Prompt** and run:

```bash
conda create -n aligner python=3.11
conda activate aligner
```

---

### Step 3: Install Montreal Forced Aligner

```bash
conda install -c conda-forge montreal-forced-aligner
```

Verify installation:

```bash
mfa version
```

---

## Download Pretrained Models

The following pretrained English (US) ARPAbet models are used:

```bash
mfa model download dictionary english_us_arpa
mfa model download acoustic english_us_arpa
```

(Optional verification)

```bash
mfa model list dictionary
mfa model list acoustic
```

---

## Dataset Preparation

* Each `.wav` file must have a corresponding `.txt` file with the **same filename**
* One utterance per file
* Transcripts must be:

  * Uppercase
  * Free from punctuation
  * Clean and accurate

Example transcript:

```
HELLO WORLD
```

---

## Corpus Validation

Before alignment, the dataset is validated to detect errors:

```bash
mfa validate "path/to/corpus" english_us_arpa english_us_arpa
```

Successful validation confirms the corpus is ready for alignment.

---

## Forced Alignment Execution

Run forced alignment using pretrained models:

```bash
mfa align "path/to/corpus" english_us_arpa english_us_arpa output --clean --overwrite
```

This command generates one **TextGrid** file per audio file inside the `output/` directory.

---

## Output

* `.TextGrid` files containing:

  * Word-level boundaries
  * Phoneme-level boundaries
* Output is compatible with **Praat**

---

## Visualization using Praat

1. Install Praat: [https://www.praat.org](https://www.praat.org)
2. Open Praat
3. Load `.wav` and corresponding `.TextGrid`
4. Select both → **View & Edit**
5. Inspect word and phone tiers against waveform and spectrogram

---

## Results

* 100% successful forced alignment across all files
* Clear and accurate word and phoneme boundaries
* No skipped words or missing segments
* Alignment quality consistent across the dataset

---

## Conclusion

This project demonstrates a complete and reproducible forced alignment pipeline using the Montreal Forced Aligner on Windows. The use of pretrained acoustic models and pronunciation dictionaries enables accurate and efficient speech-text alignment. Visualization using Praat confirms the reliability of the generated alignments, making this workflow suitable for phonetic research, speech corpus annotation, and educational applications.

---

## Future Work

* Train custom acoustic models for domain-specific speech (e.g., Indian English)
* Integrate forced alignment with ASR systems
* Use aligned data for TTS training
* Perform prosody and duration analysis

---

## References

1. McAuliffe, M., et al. (2017). *Montreal Forced Aligner: Trainable Text-Speech Alignment Using Kaldi*. Interspeech.
2. Praat: Doing Phonetics by Computer – [https://www.praat.org](https://www.praat.org)
3. Montreal Forced Aligner Documentation – [https://montreal-forced-aligner.readthedocs.io](https://montreal-forced-aligner.readthedocs.io)

---

## Declaration

All work in this repository was performed independently.
All tools used are open-source and properly cited.

---

