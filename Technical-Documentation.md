# Accessibility Interface & Features

## Facial Recognition
MeMa3 Facial Recognition uses the cv2 and face_recognition library. The code is based on [this example](https://github.com/ageitgey/face_recognition/blob/master/examples/facerec_from_webcam_faster.py), and has been consolidated into the facial_recognition class in codebank/mema_facial_recognition.py.

## Speech Recognition
MeMa3 Speech Recognition uses the SpeechRecognition library, to use this call the listen(callback: function command in mema_speech_recognition.py and provide a function to callback to. Currently issues regarding muting ALSA output in terminal.