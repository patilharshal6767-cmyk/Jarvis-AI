# J.A.R.V.I.S AI Assistant

J.A.R.V.I.S is a Python-based AI assistant powered by Google Gemini AI. It supports natural language voice interactions, system control, dynamic web search via Wikipedia, and an elegant Flask-based web interface.

## Features

- **Voice Commands:** Listens for voice commands via `SpeechRecognition` and PyAudio.
- **Text-to-Speech (TTS):** Uses the Windows SAPI.SpVoice TTS engine to verbally respond to users.
- **Gemini AI Integration:** Employs the `google-generativeai` package (Gemini 1.5 Flash) to respond to chat queries intelligently.
- **Wikipedia Search:** Instantly summaries queries using the `wikipedia` module.
- **System Controls:** Can open system applications (Notepad, Calc, Task Manager, Outlook, WhatsApp, etc.) or shut down/restart the computer.
- **Web Interface:** Includes a fully-functional Flask server (`app.py`) for managing interactions in your browser.

## Project Structure

The project has two working modes:
- `assistant.py`: Standalone command-line voice assistant that directly interacts with your microphone and speakers.
- `app.py`: A local web server (Flask) allowing you to interact with the assistant visually inside your browser.

## Requirements

The core dependencies for J.A.R.V.I.S AI include:
- `Flask` (for the web interface)
- `SpeechRecognition` (for processing microphone input)
- `PyAudio` (required by SpeechRecognition)
- `pywin32` (for the Text-to-Speech API on Windows)
- `wikipedia` (for Wikipedia searches)
- `google-generativeai` (for the Google Gemini AI interface)

## Installation Guide

1. Clone or download the repository to your local machine.
2. Open your terminal or command prompt.
3. Change directories into `PlutusAI`:
   ```bash
   cd PlutusAI
   ```
4. Install all prerequisites via `pip`:
   ```bash
   pip install Flask SpeechRecognition pywin32 wikipedia google-generativeai PyAudio
   ```

*(Note: Depending on your system path configuration on Windows, you might need to install PyAudio from a pre-compiled `.whl` if `pip install PyAudio` throws an error.)*

## Usage Details

### Getting a Gemini API Key (Optional)
The system currently defaults to a hardcoded Gemini key. If you'd like to use your own personal safety keys, execute `setx GEMINI_API_KEY "YOUR_KEY_HERE"` in your Windows command prompt.

### 1. Web Application Mode
To launch the visually appealing Flask web application:
```bash
python app.py
```
After the server turns on, you can access the application at: [http://127.0.0.1:5000](http://127.0.0.1:5000)

### 2. Standalone Terminal Voice Assistant
To directly run JARVIS inside your shell using the machine's microphone:
```bash
python assistant.py
```
*Wait for the console to output `Listening...` before you speak your commands.*

## Built With
* Python 3.x
* Flask
* Google Generative AI (Gemini)
* Python Win32 Extensions
