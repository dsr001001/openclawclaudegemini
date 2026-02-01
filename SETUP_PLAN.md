# OpenClaw with Gemini API + Signal-CLI Integration - POC Setup Plan

## Objective
Set up a simple OpenClaw AI assistant that:
- Uses Gemini API (free tier) as the AI backend
- Integrates with Signal via signal-cli for user interface
- Supports basic capabilities like web search
- Serves as a proof-of-concept that can be enhanced later

## Current State
- OpenClaw repository cloned to `/home/vboxuser/Downloads/openclaw-repo`
- Empty openclaw working directory at `/home/vboxuser/Downloads/openclaw`
- Node.js 22+ available (required by OpenClaw)

## Implementation Plan

### Phase 1: Environment Setup (prerequisite)
1. **Install Node.js 22+** (if not already installed)
   - Verify: `node --version` should show v22.x or higher

2. **Install pnpm** (OpenClaw's recommended package manager)
   - `npm install -g pnpm`

3. **Verify signal-cli availability**
   - Install signal-cli for Signal integration
   - Required for Signal messaging interface

### Phase 2: OpenClaw Installation from Source
**Location**: Build from `/home/vboxuser/Downloads/openclaw-repo`

1. Navigate to repository:
   ```bash
   cd /home/vboxuser/Downloads/openclaw-repo
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Build OpenClaw:
   ```bash
   pnpm ui:build
   pnpm build
   ```

4. Link CLI globally for easy access:
   ```bash
   pnpm link --global
   ```

### Phase 3: Configuration - Gemini API Setup
**Config File**: `~/.openclaw/openclaw.json`

1. **Get Gemini API Key**
   - Free tier available at Google AI Studio
   - No billing required for free tier

2. **Create initial configuration**
   - Store key in `~/.openclaw/.env`: `GEMINI_API_KEY=your-key`
   - Configure Gemini as primary model in `openclaw.json`

3. **Key Configuration Settings**:
   ```json
   {
     "agents": {
       "defaults": {
         "model": {
           "primary": "google/gemini-2.0-flash"
         },
         "models": {
           "google/gemini-2.0-flash": {
             "alias": "gemini"
           }
         }
       }
     },
     "models": {
       "providers": {
         "google": {
           "baseUrl": "https://generativelanguage.googleapis.com/v1beta/openai/",
           "apiKey": "${GEMINI_API_KEY}",
           "api": "openai-completions"
         }
       }
     }
   }
   ```

### Phase 4: Signal-CLI Integration
**Messaging Interface Setup**

1. **Install signal-cli**
   - Ubuntu/Linux: `apt-get install signal-cli` or use Docker
   - macOS: `brew install signal-cli`
   - Or build from source: github.com/AsamK/signal-cli

2. **Register signal-cli with Signal account**
   - Use existing phone number or burner number
   - Command: `signal-cli --config ~/.signal-cli register --account +1234567890`
   - Verify OTP when prompted

3. **Configure Signal in OpenClaw**
   - OpenClaw has built-in Signal support via `signal-utils` (v0.21.1)
   - Add Signal channel configuration to `openclaw.json`:
   ```json
   {
     "channels": {
       "signal": {
         "enabled": true,
         "phone": "+1234567890",
         "dataPath": "~/.signal-cli"
       }
     }
   }
   ```

### Phase 5: Web Search Capability
**Enable Basic Tools**

1. **Brave Search API (Optional, for improved web search)**
   - Provides better web search results than native
   - Sign up at api.search.brave.com
   - Add to config: `BRAVE_SEARCH_API_KEY=your-key`

2. **Native Web Search**
   - Built into Pi agent runtime
   - Enabled by default with Gemini
   - No additional setup needed

3. **Tool Configuration in openclaw.json**:
   ```json
   {
     "agents": {
       "defaults": {
         "tools": {
           "webSearch": {
             "enabled": true,
             "provider": "brave"  // or "native"
           }
         }
       }
     }
   }
   ```

### Phase 6: Initial Testing & Verification
1. **Start the gateway**:
   ```bash
   openclaw gateway --port 18789 --verbose
   ```

2. **Verify configuration**:
   ```bash
   openclaw doctor
   openclaw models status
   ```

3. **Test web interface**:
   - Open http://127.0.0.1:18789/ in browser
   - Test basic interaction with Gemini model

4. **Test Signal integration**:
   - Send test message from Signal to registered number
   - Verify OpenClaw responds

5. **Test web search**:
   - Ask assistant a question requiring web search
   - Verify it performs search and provides current information

### Phase 7: Optional Enhancements (Future Work)
- Add more tools (file operations, code execution, etc.)
- Create custom skills for domain-specific tasks
- Set up persistent memory/context
- Add additional messaging channels (Telegram, Discord, etc.)
- Configure fallback models for reliability

## Critical Files to Configure
- `/home/vboxuser/Downloads/openclaw-repo/` - Source code repository
- `~/.openclaw/openclaw.json` - Main configuration
- `~/.openclaw/.env` - API keys and secrets
- `~/.signal-cli/` - Signal-CLI configuration and data

## Testing & Verification
1. **Gateway Health**:
   - `openclaw gateway status`
   - `openclaw doctor` (diagnoses configuration issues)

2. **End-to-End Flow**:
   - Send text message via Signal → Gateway routes to Pi agent → Gemini API responds → Response sent back via Signal

3. **Web Search Test**:
   - Ask "What's the latest news about AI?"
   - Verify web search is performed and results are current

4. **Error Handling**:
   - Test with invalid Gemini API key (should fail gracefully)
   - Test with Signal disconnected (should queue messages)
   - Test with malformed commands

## Key Dependencies
- Node.js ≥22.12.0
- pnpm (package manager)
- signal-cli (for Signal messaging)
- Gemini API key (free tier)
- Optional: Brave Search API key

## Architecture Flow
```
Signal Client (phone)
    ↓
Signal-CLI (local)
    ↓
OpenClaw Gateway (WebSocket, port 18789)
    ↓
Pi Agent Runtime
    ↓
Gemini API (google/gemini-2.0-flash)
```

## Success Criteria
✅ OpenClaw gateway starts and runs without errors
✅ Can receive messages via Signal
✅ Assistant responds with Gemini-generated answers
✅ Web search capability works
✅ Configuration is clean and maintainable for future enhancements
