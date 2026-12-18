# Cue

Cue is a meeting companion for Microsoft Teams on Windows. It sits beside your meeting (or floats over it) and helps you stay in the room. It shows the agenda item you're on and the time left. It prompts you when you're needed and suggests questions. It checks facts against your papers. It records actions with their context, and writes the notes when the meeting ends.

This repository only holds the installer and the update files. There is no source code here.

## Download

**[Download Cue for Windows](https://github.com/JSaridis/cue-releases/releases/latest/download/Cue-win-Setup.exe)** (Windows 10 or 11, 64-bit)

1. Run `Cue-win-Setup.exe`. It installs just for you, into your user profile, so it needs no admin rights.
2. Windows may show **"Windows protected your PC"** because the installer isn't code-signed yet. Choose **More info**, then **Run anyway**.
3. Cue opens and walks you through setup: your name, your folders and the AI you want to use.

## Updates

Cue checks for updates once a day and downloads them in the background. Usually only the changed files are fetched, which is a few hundred KB rather than the whole app. The update installs when you next close Cue. You can also choose **Settings › Connections › Updates › Restart now**.

## What Cue needs

- Microsoft Teams (desktop) with live captions on. Cue can also listen through your microphone and speakers with local speech to text.
- Optional: Outlook (classic) for your calendar and email, plus Claude Code, Codex or an API key for the AI.

## Your data

Cue runs on your PC. Meeting notes, transcripts and settings stay in your user profile. Text is sent only to the AI service you choose in Settings.

## Uninstall

Go to **Settings › Apps › Installed apps › Cue › Uninstall**.
