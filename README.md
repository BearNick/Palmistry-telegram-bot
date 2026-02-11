# Palmistry Telegram Bot

AI-powered Telegram bot for palm reading analysis using OpenAI vision models.

## Features

- Multi-language support (RU / EN / ES)
- Upload up to 7 palm images
- Image quality validation
- Structured palmistry analysis
- Stripe & Telegram Stars payments
- Modular architecture
- Production-ready logging
- FSM-based upload flow

## Tech Stack

- Python 3.11+
- aiogram 3.x
- OpenAI API (Vision)
- SQLite
- Docker-ready structure

## Project Structure

app/
- handlers/
- services/
- prompts/
- i18n/
- utils/
- data/

## Installation

```bash
git clone https://github.com/USERNAME/palmistry-telegram-bot.git
cd palmistry-telegram-bot

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
