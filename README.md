# audio-wav-toolkit

Portfolio project combining **C++ audio file-processing** and **QA automation in Python**.

## Features
- Reads WAV RIFF PCM 16-bit (mono/stereo)
- Applies gain (dB) + hard/soft clipping
- Writes an output WAV
- Prints basic audio metrics (Peak/RMS/Duration)
- Includes pytest regression tests (metrics-based)

## Build
    cmake -S . -B build
    cmake --build build -j

## Run
    ./build/audio_wav_toolkit input.wav output.wav --gain_db 6 --softclip

## Tests
    python3 -m pip install -r tests/requirements.txt
    pytest -q
