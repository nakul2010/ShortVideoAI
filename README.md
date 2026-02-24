AI Reel Generator – Text to Instagram Reel Automation
Project Overview

This project is a web-based application that automatically generates short vertical video reels from user-uploaded images and text.

The workflow is simple:

User uploads images.

User enters a description.

The system converts the text into speech using AI.

The images and generated audio are combined into a 1080x1920 vertical reel.

The final video is saved and displayed in a gallery.

This project combines Flask, AI text-to-speech, file handling, background processing, and FFmpeg video generation into one complete automation pipeline.

How It Works
Step 1 – Upload Content

Users upload:

Multiple images (JPG/PNG)

A text description

Each upload session is assigned a unique folder using UUID.

The images and description are saved inside:

user_uploads/<unique_id>/

The description is stored in desc.txt, and a formatted input.txt file is generated for video sequencing.

Example input format:


sample_input_ffmpeg

Step 2 – Text to Speech Conversion

The description text is converted into an MP3 file using the ElevenLabs API.

The API key is configured inside:


config

The conversion logic is implemented in:


text_to_audio

The generated file is saved as:

user_uploads/<unique_id>/audio.mp3
Step 3 – Reel Creation (FFmpeg)

After audio generation, FFmpeg merges:

Image sequence

AI-generated audio

Example FFmpeg command used:


ffmpeg_command

The output video:

Resolution: 1080x1920 (Instagram vertical format)

Codec: H.264

Audio: AAC

Frame rate: 30 fps

Final reel is saved inside:

static/reels/<unique_id>.mp4
Step 4 – Background Processing

The system continuously checks for new upload folders and processes them automatically.

The processing logic is implemented in:


generate_process

It:

Reads folders inside user_uploads

Skips already processed ones (tracked in done.txt)

Generates audio

Creates reel

Marks as completed

This creates a simple queue-based automation system.

Step 5 – Gallery Display

All generated reels are displayed on a gallery page using Flask.

Main application logic:


main

Users can:

Create new reels

View all generated reels

Tech Stack

Python

Flask

ElevenLabs Text-to-Speech API

FFmpeg

UUID for folder management

HTML Templates (Frontend)

Folder Structure
├── main.py                # Flask app
├── generate_process.py    # Background processor
├── text_to_audio.py       # AI text-to-speech
├── config.py              # API configuration
├── user_uploads/          # Uploaded content
├── static/reels/          # Generated videos
├── templates/             # HTML pages
└── done.txt               # Processed folders tracker
Key Features

Automatic AI voice generation

Vertical video formatting for Instagram

Fully automated processing loop

Unique session handling using UUID

Simple web interface

Reel gallery view

Challenges Faced

Managing file uploads dynamically

Synchronizing audio length with image duration

Ensuring vertical aspect ratio formatting

Handling background processing without duplication

Structuring a lightweight queue system

Possible Improvements

Add progress status on frontend

Add background task manager (Celery or Redis)

Add custom voice selection

Add background music option

Add subtitle overlay support

Deploy on cloud (AWS / Render / Railway)

Conclusion

This project is a practical automation tool that transforms static images and text into ready-to-post vertical reels using AI-generated voice and video processing.

It demonstrates strong skills in:

Backend development

API integration

Multimedia processing

Automation scripting

System design
