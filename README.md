# MeetingAssistant

> **Educational project.** I built this during IBM Skills Network labs in October 2025.

Upload a meeting recording and get back a transcript plus a short bullet-point summary of the key points.

## Stack

- Python
- Gradio (web UI)
- Hugging Face transformers: Whisper-base for speech-to-text, BART-large-CNN for summarization
- IBM watsonx.ai (Llama 3.2 11B) through the LangChain `WatsonxLLM` wrapper, in a separate script

## How it works

```
audio file -> Whisper (transcribe) -> BART (summarize) -> bullet-point key points (Gradio UI)
```

- `speech2text_app.py` and `speech_analyzer.py` hold the Gradio app and the transcription and summarization pipeline.
- `simple_llm.py` is a standalone lab-style script that calls a watsonx.ai model through LangChain. It is **not** connected to the Gradio app.

## How to run

1. Install Python 3 and run `pip install -r requirements.txt`, if a requirements file is present. Otherwise install `gradio`, `transformers` and `torch`.
2. Start the app with `python speech_analyzer.py`, then open the local URL that Gradio prints. (`speech2text_app.py` is a separate transcription-only app.)
3. Optional watsonx script: `simple_llm.py` currently holds the IBM lab's placeholder project ID, which only works inside the IBM lab environment. To run it elsewhere, supply your own watsonx credentials. Proposed environment variable names (not yet read by the code): `WATSONX_APIKEY`, `WATSONX_PROJECT_ID`, `WATSONX_URL`.

Whisper and BART download their model weights on first run.

## What I added

All the code was written inside the IBM lab environment, so some of it follows the lab's instructions. The main app, `speech_analyzer.py`, connects Whisper transcription to BART summarization in a Gradio interface.

## Limitations

- Long recordings aren't split into chunks, so very long transcripts may go beyond BART's input limit.
- Minimal error handling and no automated tests.
- The watsonx script is a separate demo and isn't part of the app.
- Lab endpoints and placeholder IDs only work inside IBM Skills Network labs.
