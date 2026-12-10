# EXPT-5-Speech-Recognition-using-Python

# AIM: 

 To perform and verify speech recognition using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

!pip install SpeechRecognition pydub
import speech_recognition as sr
from pydub import AudioSegment
from pydub.silence import split_on_silence

# Path to your audio file (upload your sakthi.wav to the Colab files section)
audio_file_path = '/content/sakthi.wav'
r = sr.Recognizer()

# Load the audio file
with sr.AudioFile(audio_file_path) as source:
    print("Reading audio file...")
    audio = r.record(source) # read the entire audio file

    print("Attempting to recognize speech...")
    try:
        text = r.recognize_google(audio)
        print("Recognized Text:")
        print(text)
    except sr.UnknownValueError:
        print("Google Speech Recognition could not understand audio")
    except sr.RequestError as e:
        print(f"Could not request results from Google Speech Recognition service; {e}")

# Path to your audio file
audio_file_path = '/content/saran.wav'

r = sr.Recognizer()

# Load the audio file
with sr.AudioFile(audio_file_path) as source:
    print("Reading audio file...")
    audio = r.record(source)

    print("Attempting to recognize speech...")

    try:
        text = r.recognize_google(audio)

        print("Recognized Text:")
        print(text)

    except sr.UnknownValueError:
        print("Google Speech Recognition could not understand audio")

    except sr.RequestError as e:
        print(f"Could not request results from Google Speech Recognition service; {e}")



# OUTPUT: 

<img width="1600" height="599" alt="WhatsApp Image 2026-12-09 at 10 27 04 PM" src="https://github.com/user-attachments/assets/9cad7e26-7dd1-4d46-a58e-067a3ff81d84" />


# RESULT: 
Thus the speech recognition using SCILAB was performed and verified.
