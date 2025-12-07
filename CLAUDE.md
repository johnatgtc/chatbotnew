# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple rule-based chatbot web application built with Flask, designed for Heroku deployment. The bot named "Joey" responds to predefined questions using pattern matching rather than machine learning.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally (development)
python app.py

# Run with gunicorn (production/Heroku)
gunicorn app

# Deploy to Heroku
git push heroku main
```

## Architecture

**Backend**: Flask application (`app.py`) with two routes:
- `/` - Serves the chat interface
- `/get` - API endpoint that processes user messages via `msg` query parameter and returns bot responses

**Frontend**: Single-page app (`templates/index.html`) using jQuery for AJAX calls to `/get` endpoint

**Response Logic**: Cascading if-elif chain matching user input against predefined phrases. Returns hardcoded responses or "Sorry, I do not understand you!" as fallback.

**Note**: ChatterBot integration is commented out. The current implementation uses only rule-based matching.

## Heroku Configuration

- `Procfile` defines the web process using gunicorn
- Application variable is named `application` (required by gunicorn: `gunicorn app`)
- SQLite database file exists but is unused with current rule-based implementation
