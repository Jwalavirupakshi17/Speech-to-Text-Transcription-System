# Speech-to-Text Transcription System with Speaker Diarization

## Project Overview

This project implements a Speech-to-Text transcription system capable of identifying different speakers in an audio file.
The system uses **speaker diarization** to detect who spoke when and **OpenAI Whisper** to convert speech into text.

The final output is a **time-stamped transcript with speaker labels**.

---

## Features

* Speech-to-text transcription using Whisper
* Speaker diarization using pyannote.audio
* Audio segment processing
* Merging of continuous speaker segments
* Handling overlapping speech segments
* Detailed logging for debugging and performance monitoring

---

## Technologies Used

* Python
* Whisper (Speech Recognition)
* pyannote.audio (Speaker Diarization)
* HuggingFace Models
* Mermaid Diagrams
* Python Logging Module

---

## System Architecture

Audio Input
↓
Audio Preprocessing
↓
Speaker Diarization (pyannote.audio)
↓
Segment Processing
• merge_same_speaker()
• split_overlaps()
• build_clean_segments()
↓
Whisper Transcription
↓
Transcript Generation

---

## Data Flow

1. Audio file is loaded into the system.
2. Speaker diarization identifies different speakers.
3. Audio is divided into segments based on speaker timestamps.
4. Segments are processed and cleaned.
5. Whisper model transcribes each segment.
6. Final transcript is generated with speaker labels.

---

## Installation

Clone the repository

git clone https://github.com/Jwalavirupakshi17/Speech-to-Text-Transcription-System.git

Install dependencies

pip install -r requirements.txt

---

## Usage

Run the program using:

python app.py audio_file.wav

---

## Example Output

[00:01 - 00:04] SPEAKER_00:
Hello everyone welcome to today's meeting.

[00:05 - 00:08] SPEAKER_01:
Thank you for joining.

---

## Logging

The system implements detailed logging to track system performance and debugging information.

Logs include:

* Function input and output metadata
* Segment counts before and after processing
* Execution time of major operations
* Memory usage
* Error handling

Example log:

2026-03-15 10:30:45 INFO Starting audio processing
2026-03-15 10:30:47 INFO Diarization completed: 42 segments
2026-03-15 10:30:48 INFO Merging segments: before=42 after=35
2026-03-15 10:30:49 INFO Starting transcription

Log files are stored in the **logs/** directory.

---

## Project Structure

Speech-to-Text-Transcription-System
│
├── app.py
├── architecture.md
├── dataflow.md
├── requirements.txt
├── README.md
└── logs/

---

## Future Improvements

* Real-time audio transcription
* Improved diarization accuracy
* Web interface for uploading audio
* Multi-language transcription support

---

## Author

Jwala Virupakshi
