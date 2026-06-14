### Alexa Voice Assistant (Mini)

A lightweight Alexa-style voice assistant built with Streamlit, OpenAI Whisper, and a custom ML intent classifier. The app records speech, converts it to text, detects user intent, performs an action, and replies with text-to-speech.

### Key Features

1. Voice Input

   Records audio directly from the microphone using sounddevice.

2. Speech-to-Text

   Uses OpenAI Whisper (base model) for accurate transcription.

3. Intent Classification

   Trains a custom TF-IDF + MLPClassifier model on command prompts and intents.

4. Action Execution

   Supports actions such as:

   * Play music on YouTube

   * Open websites (YouTube, Google, etc.)

   * Fetch news headlines

   * Tell date & time

   * Tell jokes

   * Handle general web search queries

5. Text-to-Speech Response

   Responds audibly using pyttsx3.

6. Interactive UI

   Built with Streamlit for a simple one-click experience.

### Tech Stack

| Category           | Tools/Libraries                      |
| ------------------ | ------------------------------------ |
| Frontend           | Streamlit                            |
| Audio Processing   | sounddevice, scipy.io.wavfile        |
| Speech Recognition | OpenAI Whisper                       |
| Machine Learning   | scikit-learn (TF-IDF, MLPClassifier) |
| Text-to-Speech     | pyttsx3                              |
| Utilities          | pandas, datetime, webbrowser, random |

### Project Workflow

1. User records a voice command.

2. Audio is transcribed to text with Whisper.

3. Text is vectorized using TF-IDF.

4. MLP classifier predicts the user intent.

5. Corresponding action is executed.

6. Assistant responds via text and speech.

### Sample Intents

| Intent       | Example Command             |
| ------------ | --------------------------- |
| play_music   | “Play some music”           |
| open_website | “Open YouTube”              |
| news         | “Show me the news”          |
| date_time    | “What time is it?”          |
| jokes_fun    | “Tell me a joke”            |
| general_qa   | “What is machine learning?” |


### Future Improvements

* Add wake-word detection (“Hey Alexa”).

* Use larger Whisper models for better accuracy.

* Expand the intent dataset and actions.

* Deploy on cloud for cross-platform access.
