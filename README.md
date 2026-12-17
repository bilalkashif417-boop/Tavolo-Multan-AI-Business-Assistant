# Tavolo Multan - AI Business Assistant

An AI-powered daily business reporting and social media automation system built with **n8n, Google Gemini, Open-Meteo API, and Gmail**.

## Project Overview

The Tavolo Multan AI Business Assistant automates the preparation and delivery of a daily business report.

Every morning, the workflow collects current weather information for Multan, uses Google Gemini to generate a weather-related Facebook post, combines the information into a structured report, and sends it through Gmail.

## Features

- Automated daily execution at 8:00 AM.
- Current weather data for Multan.
- AI-generated Facebook captions.
- Five relevant social media hashtags.
- AI-generated image suggestions.
- Structured daily business report.
- Automatic Gmail delivery.
- Timezone configured to Asia/Karachi.

## Workflow Architecture

1. **Schedule Trigger:** Starts the workflow every morning.
2. **HTTP Request:** Fetches current weather data from Open-Meteo.
3. **Gemini AI:** Generates a Facebook post in JSON format.
4. **Code Node:** Combines weather data and AI-generated content.
5. **Gmail:** Sends the final Subah Report by email.

## Technologies Used

- n8n — Workflow automation
- Google Gemini — AI content generation
- Open-Meteo API — Weather information
- Gmail — Email delivery
- JavaScript — Data processing

## Setup Requirements

- An n8n instance.
- A Google Gemini API credential.
- A Gmail account connected to n8n.
- Internet connection.

## How to Use

1. Import the workflow JSON file into n8n.
2. Configure your own Gemini credentials.
3. Connect your Gmail account.
4. Set the workflow timezone to Asia/Karachi.
5. Configure the daily schedule.
6. Test the workflow.
7. Activate the workflow.

## Project Purpose

This project demonstrates how AI and workflow automation can help businesses reduce repetitive tasks, generate social media content, and receive useful daily information automatically.

## Important Security Note

API keys, passwords, and private credentials must never be uploaded to GitHub.

Configure your own credentials securely inside n8n.

## Author

**Bilal Kashif**

GitHub: [bilalkashif417-boop](https://github.com/bilalkashif417-boop)

---

*Built as part of an AI Agent learning and practical automation project.*

## Workflow Screenshot

![Tavolo Multan AI Workflow](tavolo-workflow.png)

