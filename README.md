# Shelly Voice AI

<p align="center">
  <img src="logo.png" alt="Shelly Voice AI Logo" width="220">
</p>

Shelly Voice AI is a simple real-time voice assistant built with the **Gemini Live API** and **Google Calendar**. You can talk to Shelly directly from your browser, see live transcripts, and ask her to check your calendar or book meetings.

## What is inside this project

- **index.html** — The webpage (frontend) you open in your browser. It has the watery orb button, the Shelly Voice AI logo, live chat bubbles, and connects to Gemini Live for voice.
- **api_server.py** — The Python backend server. It keeps your secret API key safe, creates a temporary token for the browser, and connects to Google Calendar.
- **calendar_tool.py** — Helper code that checks free time and books meetings on Google Calendar.
- **auth_server.py** — A one-time helper script to log in to Google and create `token.json`.
- **requirements.txt** — The list of Python packages the project needs.
- **logo.png / logo-icon.png** — The Shelly Voice AI logo images.

## How it works

1. You open the webpage at `http://localhost:8000` and click the orb.
2. The webpage asks `api_server.py` (port `5000`) for a temporary Gemini token.
3. The webpage opens a live voice connection directly to Gemini (using the `Aoede` female voice).
4. If you ask about your schedule, Gemini sends a request to `api_server.py`, which checks or books your Google Calendar.

## Setup

### 1. Download the project

```bash
git clone https://github.com/krytechdata/shelly-voice-ai-assistant.git
cd shelly-voice-ai-assistant
```

### 2. Create a Python virtual environment

A virtual environment (`venv`) keeps this project's packages separate from the rest of your computer.

**Windows:**
```powershell
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the required packages

```bash
pip install -r requirements.txt google-genai
```

### 4. Create a `.env` file

Create a file named `.env` in the main project folder and add your keys. Never upload this file to GitHub.

```ini
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/auth/callback
HOST_CALENDAR_ID=your_email@gmail.com
HOST_EMAIL=your_email@gmail.com
FRONTEND_URL=http://localhost:8000
SECRET_KEY=any_random_secret_text
```

### 5. Connect Google Calendar (only needed for calendar features)

1. Open Google Cloud Console and enable the **Google Calendar API**.
2. Go to **Credentials**, click **Create Credentials**, and choose **OAuth client ID** (Web application).
3. Add these URLs:
   - Authorized JavaScript origins: `http://localhost:8000`
   - Authorized redirect URIs: `http://localhost:8000/auth/callback`
4. Copy the **Client ID** and **Client Secret** into your `.env` file.
5. Under **OAuth consent screen**, add your Gmail address as a test user.
6. Run the login helper:
   ```bash
   python auth_server.py
   ```
7. Open `http://localhost:8000`, click the authorize link, and sign in. This creates `token.json` in your project folder. Close the server with `Ctrl+C` when done.

## Run Shelly Voice AI

Open two terminal windows inside the project folder (with `venv` activated, or use `.\venv\Scripts\python.exe` on Windows).

**Terminal 1 — Start the backend server:**
```bash
python api_server.py
```

**Terminal 2 — Start the webpage:**
```bash
python -m http.server 8000
```

Now open **http://localhost:8000** in Google Chrome, click the orb, allow microphone access, and start talking.

Try saying:
> "Hi Shelly, check if I am free tomorrow afternoon, and if I am, please book a meeting."

## Important notes

- Always open the app using `http://localhost:8000` (not by double-clicking `index.html`) so your browser allows microphone access.
- Keep `.env`, `credentials.json`, and `token.json` private. They are already listed in `.gitignore`.
- If `api_server.py` is not running, the webpage can still let you enter a Gemini API key manually to test voice chat.

## Acknowledgment

- Originally - NovaVoiceAI Assistant.
- I want to thank Google for hosting the Build with AI event where I explored this innovative anti gravity technology.
- Special thanks to my instructor, Akasah Tripathi, for introducing me to this technology and guiding my learning journey. 
