🤖 TaskNova – AI Task Manager Bot
TaskNova is an AI-powered Telegram reminder bot that helps users turn natural language requests into scheduled tasks and smart reminders. It reads messages like “remind me to submit my project by 8 PM” and automatically plans when to notify the user.

🧠 Features
Understands natural language task requests (e.g. “in 10 minutes”, “tomorrow evening”).

Extracts task description and deadline using a Gemini API call.

Creates one or more reminders based on how urgent the task is.

Sends reminders to the user through Telegram.

Simple chat-based interface, no extra app required.

🛠 Tech Stack
Python

Flask (for the webhook server)

Telegram Bot API

Google Gemini API

APScheduler (for scheduling reminders)

🚀 Getting Started (Local)
Clone this repository:

bash
git clone https://github.com/Sindhu815/TaskNova.git
cd TaskNova
Install dependencies:

bash
pip install -r requirements.txt
Create a .env file in the project root:

text
BOT_TOKEN=your_telegram_bot_token
GEMINI_API_KEY=your_gemini_api_key
Run the app:

bash
python app.py
The Flask server will start on http://localhost:5000 and will handle Telegram webhook requests.

🌐 Deployment (Example: Render)
Push this code to your GitHub repository.

Create a new Web Service on Render and connect it to the repo.

Use these commands:

Build command: pip install -r requirements.txt

Start command: python app.py

Add the environment variables BOT_TOKEN and GEMINI_API_KEY in the Render dashboard.

Set your Telegram webhook to your deployed URL:

bash
curl -X POST https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook \
     -d url=https://your-render-url.onrender.com/webhook
📂 Project Structure
text
TaskNova/
├── app.py          # Flask app and Telegram webhook handling
├── database.py     # Task storage logic
├── gemini_utils.py # Gemini API calls and reminder planning
├── requirements.txt
├── render.yaml
└── .env            # Local environment variables (not committed)
📌 Example Usage
“Remind me to revise DBMS unit 2 by 10 PM today”

“Set a reminder to water plants in 15 minutes”

“Remind me about my lab submission tomorrow evening”

The bot parses the message, plans one or more reminder times, and sends confirmations plus notifications at the right time.