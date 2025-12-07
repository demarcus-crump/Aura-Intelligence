# How to Run Aura Intelligence

Quick start guide for trying the demo locally.

---

## Prerequisites

- **Python 3.7+** installed ([Download](https://www.python.org/downloads/))
- **Groq API Key** (free tier available at [console.groq.com](https://console.groq.com))
- **5 minutes** of setup time

---

## Option 1: Quick Start (5 Minutes)

### 1. Clone the Repository
```bash
git clone https://github.com/dcthedeveloper/Aura-Intelligence.git
cd Aura-Intelligence
```

### 2. Set Up Python Environment
**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

Expected output:
```
Successfully installed flask-3.0.0 groq-0.4.0 python-dotenv-1.0.0 reportlab-4.0.0 markdown-3.5.0
```

### 4. Configure API Key
**Get your Groq API key:**
1. Visit [console.groq.com](https://console.groq.com)
2. Sign up (free tier available)
3. Navigate to API Keys section
4. Create new key and copy it

**Create `.env` file:**
```bash
cp .env.example .env
```

**Edit `.env` and add your key:**
```ini
GROQ_API_KEY=gsk_your_actual_api_key_here
```

### 5. Run the Application
```bash
python app.py
```

Expected output:
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

### 6. Open in Browser
Navigate to: **http://127.0.0.1:5000**

---

## What to Try

### 🎨 Storyteller Mode
1. Click **"Launch App"** from homepage
2. Select **"Storyteller"** mode
3. Try the quick demo:
   - **Use Case**: "An Existing Fragrance"
   - **Product Name**: "Creed Aventus"
   - **Vibe**: "Bold, successful, charismatic"
   - **Target Audience**: "Confident professionals"
   - **Tone**: "Modern & Direct"
4. Click **"Craft Story"** and watch it generate in real-time

### 💬 Curator Mode
1. Switch to **"Curator"** mode
2. Try these questions:
   - "What's a good fresh summer fragrance?"
   - "I need a confidence-boosting scent for business meetings"
   - "Recommend something woody for date night"
3. Toggle **"Deep Analysis Mode"** for multi-agent recommendations

### 🧪 AI Lab
1. Navigate to **"AI Lab"** from menu
2. Enter fragrance details
3. Click **"Analyze Customer"** to see 5-agent analysis
4. Try **"Generate A/B Variants"** for different marketing approaches

### 📊 Marketing Dashboard
1. Navigate to **"Dashboard"** from menu
2. View analytics (will populate as you use features)
3. Try **"?demo=true"** URL parameter for sample data

---

## Troubleshooting

### "Groq client not initialized"
- **Cause**: Missing or invalid API key
- **Fix**: Check your `.env` file has correct `GROQ_API_KEY`

### "Module not found" errors
- **Cause**: Dependencies not installed
- **Fix**: Run `pip install -r requirements.txt` again

### Port already in use
- **Cause**: Another app using port 5000
- **Fix**: Stop other app or change port in `app.py` (line ~1169)

### Streaming not working
- **Cause**: Network/proxy blocking Server-Sent Events
- **Fix**: Try different network or disable VPN

### No output generated
- **Cause**: API rate limit or network issue
- **Fix**: Wait a moment and try again, check Groq console for limits

---

## Expected Behavior

### ✅ Working Features
- Homepage and all navigation pages load
- Story generation with streaming output
- Curator chat responses
- Multi-agent analysis in AI Lab
- PDF export downloads
- Dashboard displays analytics

### ⚠️ Known Limitations
- **Response times**: Deep Analysis takes 8-10 seconds
- **LocalStorage only**: No cloud sync
- **No authentication**: Single-user demo
- See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for full list

---

## Stopping the Application

Press `Ctrl+C` in the terminal where Flask is running.

To deactivate the virtual environment:
```bash
deactivate
```

---

## Demo Video (Optional)

If you prefer a walkthrough, see:
- **Screenshots**: `/screenshots` folder
- **Video Demo**: [Coming soon - record if needed for portfolio]

---

## Next Steps

After trying the demo:
- Read [README.md](README.md) for full feature documentation
- Check [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for limitations
- Explore the code in `app.py` and `/templates`
- Open an issue if you find bugs

---

## For Recruiters/Reviewers

**Fastest way to evaluate this project:**
1. Review screenshots in `/screenshots` folder (no setup needed)
2. Read [README.md](README.md) for technical overview
3. If you want to run it: Follow "Quick Start" above (~5 min)

**What this demonstrates:**
- Full-stack AI application development
- Multi-agent LLM architectures
- Real-time streaming implementations
- Professional documentation practices

---

**Questions?** Open an issue on [GitHub](https://github.com/dcthedeveloper/Aura-Intelligence/issues)
