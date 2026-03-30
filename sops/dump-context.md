# 📦 DUMP CONTEXT — Standard Operating Procedure

**Trigger:** When Prashant says "dump context"
**Output:** Single zip file sent via Telegram

## Contents to Include:

### 1. Conversation History
- Full chat transcript (all messages between Prashant and Ved)
- Include timestamps, sender info, message IDs

### 2. Workspace Files
- SOUL.md
- USER.md
- IDENTITY.md
- AGENTS.md
- TOOLS.md
- BOOTSTRAP.md (if exists)
- HEARTBEAT.md

### 3. Plans & Documents
- plans/ directory (all files)
- Any .md, .txt, .json files created during sessions
- ved-capabilities.md
- Any other generated documents

### 4. Memory Files
- MEMORY.md (if exists)
- memory/ directory (all daily logs)

### 5. Session Metadata
- Current date/time
- Active session info
- Model being used

## Steps:
1. Create a temp directory: /tmp/context-dump/
2. Copy all files listed above into it
3. Generate conversation-history.md from chat
4. Zip everything: context-dump-YYYY-MM-DD-HHMM.zip
5. Send zip file to Prashant on Telegram
6. Clean up temp directory

## Notes:
- Do NOT include: API keys, tokens, passwords, config secrets
- Do NOT include: openclaw.json, credentials, identity keys
- DO include: All user-facing content, plans, docs, conversation
