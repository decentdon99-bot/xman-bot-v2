# 𝖝𝖒𝖆𝖓𓅂 Telegram Bot v2.0.0

A production-ready, modular, and stable Telegram bot built with **aiogram v3** and **MongoDB (motor)**.

## Features

- **Authorization System**: Users must join specific groups to use the bot.
- **Referral System**: Refer 10 users to bypass group requirements.
- **Premium System**: Benefits like no bans, higher download limits, and priority processing.
- **Admin Tools**: Full suite of group management tools (/ban, /mute, /promote, etc.).
- **Downloaders**: Support for YouTube (MP3/MP4), TikTok, and Instagram.
- **Games & Fun**: TicTacToe, Hangman, Trivia, /joke, /quote, /fact, /tts, etc.
- **Stability**: Full async processing with robust error handling.

## Deployment on Railway

1.  **Environment Variables**:
    - `BOT_TOKEN`: Your Telegram bot token.
    - `MONGO_URI`: Your MongoDB connection string.
    - `OWNER_ID`: Your Telegram User ID.
2.  **Steps**:
    - Push this code to a GitHub repository.
    - Connect the repository to Railway.
    - Add the environment variables in the Railway dashboard.
    - Railway will automatically detect the `Procfile` and start the bot.

## Project Structure

- `bot.py`: Main entry point.
- `config.py`: Configuration and constants.
- `database/`: MongoDB logic using motor.
- `handlers/`: Command handlers organized by category.
- `utils/`: Helper functions and middlewares.

## Developed by DECENT 𓅂
Owner: @XMANAUTHOR
Bot: @Xman_teacher_bot
