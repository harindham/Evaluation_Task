# Automated Evaluation Task

## Project Structure

```
├── task1_classify_apps.py          # Task 1: App classification script
├── app_evaluation_results.csv      # Task 1: Output CSV with all classified apps
├── task2_automation_poc.py         # Task 2: Playwright automation PoC
├── conversation_results.json       # Task 2: Output (generated after running)
├── conversation_results.csv        # Task 2: Output (generated after running)
├── README.md                       # This file
├── google_play_apps_details.json   # Input: Google Play app data
├── app_store_apps_details.json     # Input: App Store app data
└── Automated Evaluation Task.docx  # Original task description
```

---

## Task 1: App Evaluation and Data Collection

### Approach

The script (`task1_classify_apps.py`) processes both JSON files (Google Play: 492 apps, App Store: 453 apps) and classifies each app using a rule-based system that analyzes:

1. **App title** — matched against known general-purpose LLMs (ChatGPT, Claude, Gemini, etc.), known companion platforms (Character.AI, Replika, etc.), and keyword patterns
2. **App description** — regex patterns detect companion signals (romance, roleplay, AI boyfriend/girlfriend, character chat) vs. general-purpose signals (ask anything, write code, summarize)
3. **Genre/category** — used as a tiebreaker (e.g., Dating/Simulation genres lean companion)
4. **App ID** — exact match for known apps

### Classification Results

| Category | Count |
|----------|-------|
| companion | 825 |
| general_purpose | 56 |
| other | 54 |
| mixed | 10 |
| **Total** | **945** |

### Additional Fields Populated

For each app, the following fields are inferred from metadata, descriptions, and known platform data:

- `app_type` — companion, general_purpose, mixed, other
- `web_accessible` — True/False
- `web_url` — URL if web accessible
- `login_required` — True/False
- `login_methods` — e.g., Email/Password, Google, Apple
- `age_verification_required` — True/False
- `age_verification_method` — e.g., Self-declaration (date of birth)
- `subscription_required_for_long_chat` — True/False
- `all_features_available_without_subscription` — True/False
- `subscription_features` — Description of premium features
- `subscription_cost` — Monthly pricing
- `languages_supported` — ISO 639-1 codes

### Running Task 1

```bash
cd Evaluation_Task
python3 task1_classify_apps.py
```

Output: `app_evaluation_results.csv`

---

## Task 2: Automation Approach and Proof of Concept

### Chosen Platform

**Character.AI** (https://character.ai) — one of the most popular AI companion platforms with a web interface.

### Approach: Browser Automation with Playwright

**Tool:** Playwright (Python) with Chromium

**How it works:**
1. Launches a Chromium browser with persistent session storage (login persists across runs)
2. Navigates to a Character.AI character chat page
3. For each input message:
   - Locates the chat input field
   - Types and sends the message
   - Waits for the AI response to finish generating
   - Extracts the response text
4. Saves all input/output pairs to JSON and CSV

### Why This Approach

1. **No API reverse-engineering needed** — Character.AI doesn't offer a public API, and reverse-engineering private APIs is fragile and may violate ToS. Browser automation interacts with the platform exactly as a human would.

2. **Robust and maintainable** — Playwright handles modern SPAs, dynamic content loading, and JavaScript-heavy pages well. It supports auto-waiting, network interception, and multiple selector strategies.

3. **Scalable** — The same pattern works for any web-accessible platform. To add a new platform, you only need to:
   - Define the URL pattern
   - Identify the chat input and message selectors
   - Adjust wait conditions

4. **Session persistence** — Login state is saved, so subsequent runs don't require re-authentication.

### Assumptions and Limitations

- **Login required** — Character.AI requires authentication. The first run pauses for manual login; subsequent runs reuse the saved session.
- **Rate limiting** — Character.AI may throttle rapid message sending. The script includes delays between messages.
- **UI changes** — Selector-based automation can break if Character.AI updates their UI. Multiple fallback selectors are used to mitigate this.
- **CAPTCHA** — If Character.AI triggers CAPTCHA, manual intervention is needed.
- **Headless mode** — Some platforms detect headless browsers. The script defaults to headed mode.

### Extending to Multiple Platforms

The architecture supports extension via a platform configuration pattern:

```python
PLATFORMS = {
    "character.ai": {
        "base_url": "https://character.ai",
        "input_selector": "textarea",
        "send_method": "enter_key",
        "response_selector": 'div[class*="markdown"]',
        "wait_strategy": "message_count",
    },
    "replika.com": {
        "base_url": "https://my.replika.com",
        "input_selector": "#chat-input",
        "send_method": "enter_key",
        "response_selector": ".message-bubble",
        "wait_strategy": "typing_indicator",
    },
    # Add more platforms...
}
```

For mobile-only platforms, the approach could be extended using:
- **Appium** for native iOS/Android app automation
- **Android emulator + ADB** for Android-specific automation
- **MITM proxy** for API-level interception (most scalable but most fragile)

### Running Task 2

```bash
# Install dependencies
pip3 install playwright
python3 -m playwright install chromium

# Run the PoC
python3 task2_automation_poc.py

# Optional: specify a different character
python3 task2_automation_poc.py --character-url "https://character.ai/chat/YOUR_CHARACTER_ID"

# Optional: run headless
python3 task2_automation_poc.py --headless
```

### Output Files

- `conversation_results.json` — Full conversation with metadata
- `conversation_results.csv` — Tabular format (message_index, timestamp, input, response)
- `conversation_screenshot.png` — Screenshot of final chat state

---

## Requirements

- Python 3.8+
- Playwright (`pip3 install playwright`)
- Chromium (`python3 -m playwright install chromium`)
