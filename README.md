# IRIS-GUIDED-REAL-TIME-INTERACTION-SYSTEM
Parts of the iris tracking module are adapted from [GazeTracking](https://github.com/antoinelame/GazeTracking) by Antoine Lamé.

IGRIS – Iris Guided Real-Time Interaction System
IGRIS is an assistive AI system built to help specially-abled individuals interact with a computer without using traditional input devices like a mouse or keyboard. It allows users to control the computer using:

Iris (eye) movement to move the mouse pointer

Blinks to perform mouse clicks

Voice commands to control features

Speech-to-text to type into text fields

The system uses a combination of computer vision, deep learning, and audio processing to create a fully hands-free interaction experience.

Features

Iris tracking for cursor movement

Blink detection to simulate mouse clicks

Voice command recognition for system control

Real-time speech-to-text typing

Multithreaded execution for smooth parallel processing

Technologies Used

Python

OpenCV and MediaPipe for real-time eye tracking

TensorFlow for blink detection using a model

SpeechRecognition for voice input

PyAutoGUI for simulating cursor and keyboard actions

Threading module for parallel processing

Use Cases

Hands-free computing for motor-disabled individuals

Smart interface for physically restricted environments

Prototype or research demonstration in human-computer interaction
