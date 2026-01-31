# Whisper.cpp GPU Server (NVIDIA)

This repository contains a pre-compiled `whisper-server` binary optimized for NVIDIA GPUs (using CUDA). It allows for fast, local speech-to-text transcription.

## Prerequisites

- **NVIDIA GPU** with supported drivers.
- **Linux** (Tested on Pop!_OS/Ubuntu).
- **CUDA Libraries** (The binary is linked against CUDA libraries. If you have the NVIDIA driver installed, you should be good).

## Setup

1.  **Clone this repository:**
    ```bash
    git clone https://github.com/RohithMB004/whisper_cpp_nvdia.git
    cd whisper_cpp_nvdia
    ```

2.  **Download the Model:**
    The server requires a GGML model file. You can download the medium model (recommended) or any other supported `whisper.cpp` model.
    
    **Option 1: Auto-download script (if available)**
    ```bash
    # If a download script is provided
    ./download_model.sh
    ```

    **Option 2: Manual Download**
    Download `ggml-model-q4_0.bin` (or others) and place it in the `models/` directory.
    
    *Example URL:* `https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-medium.bin` (Note: Ensure the model format matches what whisper.cpp expects, usually `ggml-model-....bin`).

    For the specific Malayalam/Multi-language model used in testing:
    ```bash
    mkdir -p models
    wget https://huggingface.co/sujithatz/ggml-whisper-medium-ml/resolve/main/ggml-model-q4_0.bin -O models/ggml-model-q4_0.bin
    ```

## Usage

1.  **Run the Server:**
    Make sure the binary is executable:
    ```bash
    chmod +x server
    ```

    Start the server:
    ```bash
    ./server -m models/ggml-model-q4_0.bin --host 0.0.0.0 --port 8080 --public public
    ```

2.  **Access the Web Interface:**
    Open your browser and go to: `http://localhost:8080`

3.  **API Usage (CURL):**
    You can transcribe audio files (must be **16kHz WAV**) via the command line:

    ```bash
    curl -X POST -F "file=@your_audio.wav" http://localhost:8080/inference
    ```

## Performance
- **GPU Acceleration:** Enabled (CUDA).
- **Speed:** ~17x faster than CPU inference (on RTX 3050).

## Troubleshooting
- **"failed to read WAV file":** The server strictly requires 16kHz WAV files. If you have an MP3 or other format, convert it first:
  ```bash
  ffmpeg -i input.mp3 -ar 16000 output.wav
  ```
