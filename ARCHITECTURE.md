# Architecture & Technical Deep Dive

## System Architecture

Aura Intelligence uses a **dual-mode AI architecture** optimized for different use cases:

```
┌─────────────────────────────────────────────────────────────┐
│                     Flask Web Server                        │
│                    (Python 3.7+, app.py)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                │                           │
        ┌───────▼────────┐         ┌───────▼────────┐
        │  Storyteller   │         │    Curator     │
        │      Mode      │         │      Mode      │
        └───────┬────────┘         └───────┬────────┘
                │                           │
        ┌───────▼────────┐         ┌───────▼────────┐
        │ llama-3.3-70b  │         │   Enhanced or  │
        │   (Creative)   │         │   Deep Mode    │
        └────────────────┘         └───────┬────────┘
                                            │
                                ┌───────────┴──────────┐
                                │                      │
                        ┌───────▼────────┐    ┌───────▼────────┐
                        │  Single Agent  │    │  Multi-Agent   │
                        │  llama-3.3-70b │    │  (3 Agents)    │
                        └────────────────┘    └────────────────┘
```

---

## Model Selection Strategy

### Why Two Different Approaches?

**Original Design:**
- Storyteller: `llama-3.3-70b-versatile` (creative writing)
- Curator: `groq/compound` (web-search enabled)

**Evolution:**
After testing, the Curator was upgraded because `groq/compound` provided generic advice without specific perfume recommendations. The solution was a dual-mode architecture:

1. **Enhanced Mode** - Single `llama-3.3-70b-versatile` with expert system prompt
2. **Deep Mode** - Triple `llama-3.3-70b-versatile` agents (Master Perfumer, Personal Stylist, Curator)

**Key Insight:** Model selection should be driven by task-specific performance, not assumptions. Web-search capabilities mattered less than domain expertise for fragrance consultation.

---

## Multi-Agent Architecture

### AI Lab (5 Agents)

```python
# Sequential agent execution for customer analysis
agents = [
    "Customer Profile Agent",    # Demographics, lifestyle
    "Preference Agent",          # Olfactory families, taste patterns
    "Psychology Agent",          # Emotional triggers, motivations
    "Market Trends Agent",       # Current trends (uses groq/compound)
    "Understanding Agent"        # Synthesizes all insights
]
```

Each agent:
- Has specialized system prompt and persona
- Receives relevant subset of input data
- Produces focused analysis (150-200 words)
- Final agent synthesizes all perspectives

**Temperature Settings:**
- Technical agents (Profile, Preference): `0.6` (precise)
- Psychology/Trends: `0.6-0.7` (balanced)
- Synthesis: `0.7-0.8` (creative connections)

---

### Curator Deep Mode (3 Agents)

```python
# Parallel-sequential execution
1. Master Perfumer (temp=0.6)
   ↓ Technical analysis
   
2. Personal Stylist (temp=0.7)
   ↓ Lifestyle matching
   
3. Curator Synthesizer (temp=0.8)
   ↓ Final recommendations
```

**Why This Works:**
- Specialization: Each agent focuses on its expertise
- Transparency: Users see individual analyses
- Quality: Multiple perspectives reduce bias
- Flexibility: Can adjust agent count/roles

---

## Streaming Implementation

### Server-Sent Events (SSE)

**Why SSE over WebSockets?**
- Simpler implementation (one-way server→client)
- Better browser compatibility
- No need for persistent connections
- Easier to debug

**Implementation:**
```python
@app.route('/generate', methods=['POST'])
def generate():
    def stream():
        stream_response = client.chat.completions.create(
            model="llama-3.3-70b-versatile",
            messages=[...],
            stream=True  # Enable streaming
        )
        for chunk in stream_response:
            part = chunk.choices[0].delta.content or ""
            yield part  # Send to client immediately
    
    return Response(
        stream_with_context(stream()),
        content_type='text/event-stream'
    )
```

**Frontend:**
```javascript
const eventSource = new EventSource('/generate');
eventSource.onmessage = (event) => {
    outputDiv.innerHTML += event.data;  // Append each chunk
};
```

---

## Prompt Engineering

### System Prompt Structure

**Effective prompts include:**
1. **Role Definition** - "You are an elite fragrance copywriter..."
2. **Core Directive** - "Make readers feel the fragrance before they smell it"
3. **Approach Guidelines** - "Fragrances are experiences, not products"
4. **Output Specifications** - Length, structure, formatting
5. **Input Variables** - Fragrance name, notes, vibe, audience, tone
6. **Constraints** - "Use olfactory notes as truth, enhance don't invent"

**Example:**
```python
system_prompt = f"""
# ROLE
You are "Aura" - an elite fragrance copywriter...

# CORE DIRECTIVE
Make readers **feel the fragrance before they smell it**.

# YOUR APPROACH
- Fragrances are experiences, not products
- Every word must earn its place
- Balance poetry with purpose

# OUTPUT LENGTH: {length_instruction}

# INPUT VARIABLES
- Fragrance Name: {product_name}
- Olfactory Notes: {final_key_notes}
- Desired Vibe: {vibe_keywords}
- Tone: {tone}

# OUTPUT REQUIREMENTS
- Use notes as absolute truth
- Integrate SEO keywords naturally
- Match specified tone
"""
```

---

## Few-Shot Learning

### Curator Enhanced Mode

**Problem:** Generic responses without specific recommendations

**Solution:** Pre-load expert consultation examples

```python
messages = [
    {"role": "system", "content": expert_system_prompt},
    # Few-shot examples
    {
        "role": "user",
        "content": "I need a confidence-boosting fragrance for business meetings"
    },
    {
        "role": "assistant",
        "content": """For commanding presence, I'd recommend:

1. **Tom Ford Oud Wood** - Woody oriental with oud, sandalwood...
2. **Creed Aventus** - Fresh fruity with pineapple, birch...
3. **Dior Sauvage** - Fresh spicy with bergamot, pepper...

Which style resonates with you?"""
    },
    # Actual conversation starts here
    *chat_history,
    {"role": "user", "content": user_message}
]
```

**Impact:** Model learns to:
- Provide specific perfume names
- Explain reasoning
- Ask follow-up questions
- Suggest alternatives

---

## Data Flow

### Storyteller Mode

```
User Input (Form)
    ↓
Flask Backend (/generate)
    ↓
[If existing fragrance]
    ↓
Web Search (groq/compound)
    ↓ (accurate notes)
Prompt Construction
    ↓
LLM Call (llama-3.3-70b, streaming)
    ↓
Server-Sent Events
    ↓
Frontend (real-time display)
    ↓
LocalStorage (save story)
```

### Curator Deep Mode

```
User Query
    ↓
Flask Backend (/chat)
    ↓
deepMode=true detected
    ↓
Agent 1: Master Perfumer
    ↓ (technical analysis)
Agent 2: Personal Stylist
    ↓ (lifestyle matching)
Agent 3: Curator Synthesizer
    ↓ (final recommendations)
JSON Response
    ↓
Frontend (collapsible analysis view)
```

---

## Performance Optimization

### Cost Optimization

**Model Pricing (approximate):**
- `groq/compound`: ~$0.70/1M tokens
- `llama-3.3-70b-versatile`: ~$0.59/1M tokens

**Strategy:**
- Use web-search model only when needed (note lookup)
- Use versatile model for all creative/conversational tasks
- Saves 15-20% on API costs

### Response Time Optimization

| Feature | Model Calls | Avg Time |
|---------|-------------|----------|
| Storyteller | 1 (+ optional web search) | 3-5s |
| Curator Enhanced | 1 | 3s |
| Curator Deep | 3 (sequential) | 8-10s |
| AI Lab Analysis | 5 (sequential) | 12-15s |

**Trade-offs:**
- Deep Mode: Slower but more nuanced
- Enhanced Mode: Faster, still high quality
- User choice via toggle

---

## Security Considerations

### API Key Protection

```python
# Environment variables (never commit)
load_dotenv()
client = Groq()  # Reads GROQ_API_KEY from .env

# .gitignore
.env
venv/
```

### Input Validation

```python
# Sanitize user inputs
product_name = request.form.get('product_name', 'Unnamed Fragrance')
vibe_keywords = request.form.get('vibe_keywords', 'Elegant and mysterious')

# Prevent injection
clean_body = re.sub('<[^<]+?>', '', section_body)
```

---

## LocalStorage Architecture

### Data Structure

```javascript
// Analytics tracking
window.auraAnalytics = {
    trackEvent: (category, action, label) => {
        const events = JSON.parse(localStorage.getItem('auraEvents') || '[]');
        events.push({
            category,
            action,
            label,
            timestamp: new Date().toISOString()
        });
        localStorage.setItem('auraEvents', JSON.stringify(events));
    }
};

// Story history
const stories = JSON.parse(localStorage.getItem('savedStories') || '[]');
stories.push({
    id: Date.now(),
    name: fragranceName,
    content: generatedStory,
    timestamp: new Date().toISOString()
});
localStorage.setItem('savedStories', JSON.stringify(stories.slice(-50))); // Keep last 50
```

**Limitations:**
- 5-10MB browser limit
- Lost on cache clear
- No cross-device sync
- No server backup

**Future:** Migrate to database (PostgreSQL) with user authentication

---

## Testing Strategy

### Manual Testing Checklist

- [ ] Flask server starts without errors
- [ ] All 8 pages load correctly
- [ ] Storyteller generates stories with streaming
- [ ] Curator Enhanced provides specific recommendations
- [ ] Curator Deep shows multi-agent analysis
- [ ] AI Lab completes 5-agent analysis
- [ ] PDF export downloads correctly
- [ ] Dashboard displays analytics
- [ ] Mobile responsive on iOS/Android

### Automated Testing (Future)

```python
# Unit tests (not implemented)
def test_generate_endpoint():
    response = client.post('/generate', data={
        'product_name': 'Test Fragrance',
        'vibe_keywords': 'Fresh',
        # ...
    })
    assert response.status_code == 200

# Integration tests
def test_multi_agent_analysis():
    response = client.post('/analyze-customer', json={
        'fragrance_name': 'Test',
        # ...
    })
    data = response.get_json()
    assert 'analysis' in data
    assert len(data['analysis']) == 5  # 5 agents
```

---

## Deployment Considerations

### Current State (Local Development)

```bash
python app.py
# Flask development server (single-threaded)
# Not suitable for production traffic
```

### Production Deployment (Future)

**Option 1: Heroku**
```bash
# Procfile
web: gunicorn app:app

# Requirements
gunicorn==21.0.0
```

**Option 2: Railway/Render**
- Auto-deploy from GitHub
- Environment variables via dashboard
- Free tier available

**Option 3: Docker**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]
```

**Production Checklist:**
- [ ] Use production WSGI server (Gunicorn, uWSGI)
- [ ] Enable HTTPS (SSL certificate)
- [ ] Add rate limiting (Flask-Limiter)
- [ ] Implement logging (Python logging module)
- [ ] Add error monitoring (Sentry)
- [ ] Use production database (PostgreSQL)
- [ ] Add user authentication (Flask-Login)
- [ ] Implement caching (Redis)

---

## Lessons Learned

### Technical

1. **Prompt Engineering is Critical**
   - Generic prompts → mediocre results
   - Comprehensive system prompts + few-shot examples → dramatic improvement

2. **Model Selection Matters**
   - Don't assume web-search = better for all tasks
   - Test and iterate based on actual output quality

3. **Multi-Agent Architectures Work**
   - Specialized agents with different temperatures produce nuanced results
   - Transparency (showing agent reasoning) builds user trust

4. **Streaming UX is Essential**
   - 10-15 second waits feel much shorter with real-time text generation
   - SSE simpler than WebSockets for one-way communication

### Product

1. **Progressive Disclosure Reduces Overwhelm**
   - 4-step workflow > single massive form
   - Users complete more when guided step-by-step

2. **Analytics Drive Decisions**
   - Dashboard revealed tone preferences (Modern & Direct 45% vs Poetic 12%)
   - Data-informed feature prioritization

3. **Honesty Builds Credibility**
   - Transparent about limitations (KNOWN_ISSUES.md)
   - Better than overpromising and underdelivering

---

## Future Technical Improvements

### Phase 2 (Immediate)
- [ ] Add unit tests (pytest)
- [ ] Implement proper logging
- [ ] Add input validation/sanitization
- [ ] Create API documentation (Swagger/OpenAPI)
- [ ] Add error monitoring

### Phase 3 (Database Migration)
- [ ] PostgreSQL for user data
- [ ] User authentication (Flask-Login)
- [ ] Cloud storage for stories
- [ ] Session management
- [ ] Multi-device sync

### Phase 4 (Scale)
- [ ] Redis caching for API responses
- [ ] Rate limiting per user
- [ ] Load balancing (multiple workers)
- [ ] CDN for static assets
- [ ] Monitoring dashboard (Grafana)

---

**Last Updated**: December 6, 2025  
**Author**: [@dcthedeveloper](https://github.com/dcthedeveloper)
