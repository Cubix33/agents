# Intelligent Interruption Handler for LiveKit Voice Agents

> **Assignment:** SalesCode AI - LiveKit Voice Interruption Challenge  
> **Editor:** Anshika Singh, NSUT
> **Date:** November 2025

An intelligent voice agent that filters filler words to prevent false interruptions while allowing genuine user interruptions to proceed naturally.

## 🎯 Key Features

- **Smart filler filtering** - Ignores "uh", "umm", "hmm", "haan" during agent speech
- **Instant real interruptions** - "stop", "wait", "no" interrupt immediately
- **Context-aware** - Fillers processed normally when agent is quiet
- **Multi-language support** - Detects English + Hindi/Hinglish fillers (BONUS)
- **Dynamic word lists** - Update fillers at runtime without restart (BONUS)
- **Production-ready** - Comprehensive logging, statistics, and error handling

## 🏗️ Architecture

```
VAD (Silero) → STT (Deepgram) → Filler Filter → LLM (Groq) → TTS (Deepgram)
                                      ↓
                         ✅ Valid: Interrupt agent
                         ❌ Filler: Continue speaking
```

**Tech Stack:**
- **LLM:** Groq (llama-3.1-8b-instant)
- **STT/TTS:** Deepgram (nova-2 / aura-asteria-en)
- **VAD:** Silero (local)
- **Framework:** LiveKit Agents

## 📁 Project Structure

```
examples/
└── voice_agents/
    ├── intelligent_interrupted_agent.py   # Main agent code
    ├── filler_filter.py                    # Filler word filter module
    └── .env                                # Configuration (create this)
```

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- LiveKit Cloud account
- Groq API key (free)
- Deepgram API key ($200 free credit)

### 1. Install Dependencies

```
pip install livekit-agents livekit-plugins-groq livekit-plugins-deepgram livekit-plugins-silero python-dotenv
```

### 2. Configure Environment

Create a `.env` file in the `examples/voice_agents/` directory:

```
# LiveKit Cloud
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your-api-key
LIVEKIT_API_SECRET=your-api-secret

# API Keys
GROQ_API_KEY=your-groq-key
DEEPGRAM_API_KEY=your-deepgram-key

# Models
LLM_MODEL=llama-3.1-8b-instant
STT_MODEL=nova-2
TTS_MODEL=aura-asteria-en

# Filler Filter Settings
IGNORED_WORDS=uh,umm,hmm,haan,um,er,ah
MIN_CONFIDENCE=0.6
FALSE_INTERRUPTION_TIMEOUT=1.0
```

**Get your API keys:**
- LiveKit: [cloud.livekit.io](https://cloud.livekit.io)
- Groq: [console.groq.com](https://console.groq.com)
- Deepgram: [deepgram.com](https://deepgram.com) (free $200 credit)

### 3. Run the Agent

```
cd examples/voice_agents
python intelligent_interrupted_agent.py dev
```

Wait for:
```
✓ AgentSession created successfully
✓ Agent started successfully
🎧 Ready to interact with BONUS features!
```

### 4. Connect and Test

1. Open [LiveKit Agents Playground](https://agents-playground.livekit.io/)
2. Connect with your LiveKit credentials
3. Enable microphone
4. Start talking!

## 🧪 Testing Scenarios

### Test Script

**Test 1: Filler Blocking**
```
YOU: "Hello, tell me about space"
AGENT: [starts responding]
YOU (while agent speaking): "umm"
EXPECTED: Agent continues speaking
```

**Test 2: Valid Interruption**
```
YOU: "Explain quantum physics"
AGENT: [starts explaining]
YOU (while agent speaking): "stop"
EXPECTED: Agent stops immediately
```

**Test 3: Mixed Input**
```
YOU: "What's the weather?"
AGENT: [starts responding]
YOU (while agent speaking): "umm wait stop"
EXPECTED: Agent stops (contains non-filler words)
```

**Test 4: Filler When Quiet**
```
AGENT: [finished speaking, quiet]
YOU: "umm"
EXPECTED: Agent responds to you
```

## 🔧 Configuration Options

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `IGNORED_WORDS` | `uh,umm,hmm,haan,um,er,ah` | Comma-separated filler words |
| `MIN_CONFIDENCE` | `0.6` | Minimum ASR confidence (0.0-1.0) |
| `FALSE_INTERRUPTION_TIMEOUT` | `1.0` | Timeout before resuming speech (seconds) |
| `LLM_MODEL` | `llama-3.1-8b-instant` | Groq LLM model |
| `STT_MODEL` | `nova-2` | Deepgram STT model |
| `TTS_MODEL` | `aura-asteria-en` | Deepgram TTS voice |

### Alternative Deepgram Voices

**Female voices:**
- `aura-asteria-en` (natural, default)
- `aura-luna-en` (expressive)
- `aura-stella-en` (warm)
- `aura-athena-en` (clear)

**Male voices:**
- `aura-orion-en` (natural)
- `aura-arcas-en` (conversational)
- `aura-perseus-en` (energetic)

Change in `.env`: `TTS_MODEL=aura-orion-en`

## 🐛 Troubleshooting

### Agent won't connect
- Verify LiveKit credentials in `.env`
- Check that agent is running (`python intelligent_interrupted_agent.py dev`)
- Ensure playground is connected to correct project

### No audio / Agent not responding
- Enable microphone permissions in browser
- Check Deepgram API key is valid
- Look for errors in terminal logs

### Fillers not being blocked
- Check terminal logs for `[FILLER_BLOCKED]` messages
- Verify agent speaking state transitions (`🗣️` vs `👂`)
- Confirm filler word is in `IGNORED_WORDS` list

### Rate limit errors
- Groq TTS: Already fixed (using Deepgram)
- If Groq LLM hits limits: Wait 60 seconds or use smaller model

## Implementation Details

### How It Works

1. **VAD Detection:** Silero VAD detects when user starts speaking
2. **Speech Transcription:** Deepgram transcribes audio to text
3. **Agent State Check:** Is agent currently speaking?
4. **Filler Analysis:**
   - If agent quiet: Allow all speech
   - If agent speaking: Check if transcript contains only filler words
5. **Decision:**
   - Only fillers → Block interruption, agent continues
   - Contains non-fillers → Allow interruption
6. **Language Detection (BONUS):** Identify if fillers are English/Hindi/Mixed
7. **Statistics Tracking:** Log all decisions for analysis

### Core Files

**`intelligent_interrupted_agent.py`**
- Main entry point
- Creates AgentSession with Groq + Deepgram
- Sets up event hooks for agent state tracking
- Applies filler filtering to user speech
- Handles interruptions intelligently

**`filler_filter.py`**
- `FillerWordFilter` class
- Core filtering logic
- Multi-language detection
- Dynamic word list updates
- Statistics tracking and reporting

## 📄 License

This project is created as part of an academic assignment.
