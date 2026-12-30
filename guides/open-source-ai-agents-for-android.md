# Open-source AI agents for Android, compared

These projects on GitHub let an AI use an Android phone: it reads the screen, opens apps, taps and types. They come in two kinds. One is an app on the phone. The other runs on a computer and reaches the phone by cable or Wi-Fi.

**In short**

- An assistant on your phone, with the AI you like: [Mika](https://github.com/wangzan101/Mika) or [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse).
- Seeing or touching the screen is hard for you: [Panda](https://github.com/Ayush0Chaudhary/blurr) or [Handy AI](https://github.com/fainir/handy-ai) (ours). Both are on Google Play.
- You want to approve the risky steps: [Pinky](https://github.com/DIYgod/pinky).
- Claude Code or Codex should use the phone, for example to test your app: [Mobile MCP](https://github.com/mobile-next/mobile-mcp).
- Your own scripts in Python, or many phones: [Mobilerun](https://github.com/droidrun/mobilerun), formerly DroidRun.

## Apps that run on the phone

No root needed, and as a rule no computer. You turn on Android's accessibility permission and connect an AI. Mika also uses Android's Wireless debugging and leads you through switching it on.

| Project | Stars | Android | Which AI | Licence | Last release |
|---|---|---|---|---|---|
| [Mika](https://github.com/wangzan101/Mika) | 12,400 | 12 or newer to operate apps, 14 recommended | Your key for Claude, GPT, Gemini and many more, a local model, or your ChatGPT account | Apache 2.0 | Dec 29, 2026 |
| [Operit](https://github.com/AAswordman/Operit) | 10,500 | 8 or newer, 64-bit ARM | Your key for OpenAI, Claude, Gemini and others, or a local model | Source-available: MIT with an exclusion for the company Anthropic | Sep 18, 2026 |
| [Eta](https://github.com/Mangi-11/Eta) | 4,000 | 14 or newer | Your own key, or a Codex or Grok subscription. Root is optional and adds functions | GPL 3.0 | Dec 29, 2026 |
| [Pinky](https://github.com/DIYgod/pinky) | 3,700 | 10 to 17 | Your key for Claude, GPT, Gemini and others, or a local model. Also works from a computer | Apache 2.0 | Dec 30, 2026, "pre-alpha" |
| [OpenDroid](https://github.com/JMAN730/opendroid) | 1,400 | 8 or newer | Your key for Gemini, Claude and others, or a local model | Apache 2.0 | Nov 10, 2026 |
| [Panda](https://github.com/Ayush0Chaudhary/blurr) | 1,000 | 8 or newer | Gemini | Not for commercial use, so not open source in the strict sense | No release on GitHub, last change in January 2026 |
| [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) | 330 | 11 or newer | Your ChatGPT plan, or a key for OpenAI, Claude, Gemini or Grok | MIT | Dec 20, 2026, a beta |
| [Handy AI](https://github.com/fainir/handy-ai) (ours) | 2 | 11 or newer | Claude, with your own key | MIT | Nov 13, 2026 |

## Tools that run on a computer

The phone is connected with ADB, Android's own tool for developers. You turn on USB debugging on the phone.

| Project | Stars | For | Which AI | Licence | Last change |
|---|---|---|---|---|---|
| [Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) | 26,900 | Trying a model that was trained for phones | AutoGLM, on your own computer or through a service with an API key | Apache 2.0 | March 2026 |
| [Mobile MCP](https://github.com/mobile-next/mobile-mcp) | 11,700 | Claude Code, Codex, Cursor and other agents. iPhones too | The one your agent uses | Apache 2.0 | December 2026 |
| [Mobilerun](https://github.com/droidrun/mobilerun) | 10,600 | Python scripts, the command line, many phones. iPhones too | Theirs, or your own | MIT | December 2026 |
| [Mobile-Agent](https://github.com/X-PLUG/MobileAgent) | 9,500 | Research, from Alibaba | GUI-Owl, its own model | MIT | December 2026 |
| [AppAgent](https://github.com/TencentQQGYLab/AppAgent) | 6,900 | Research, from Tencent, begun in 2023 | GPT-4 with pictures, or Qwen | MIT | March 2025 |
| [mobile-use](https://github.com/minitap-ai/mobile-use) | 3,500 | Automating tasks and tests. iPhone simulators too | Claude, GPT, Gemini and others | Apache 2.0 | December 2026 |
| [Android-MCP](https://github.com/CursorTouch/Android-MCP) | 960 | Claude, Codex and other agents, with nothing to install on the phone | The one your agent uses | MIT | November 2026 |

## Before you install one

- **An APK from GitHub is not checked by Google Play.** Take it only from the project's own releases page. Google's Play Protect may block apps with the accessibility permission that come from a browser. That says something about the permission, not yet about the app.
- **The accessibility switch is grey?** On Android 13 and newer: **Settings > Apps > the app > ⋮ > Allow restricted settings**.
- **The AI company gets your screen.** Every step sends a picture or the text of it, unless you run the model yourself. Close what is private.
- **The app is free, the AI usually is not.** One task takes several steps, and each step is one request to the model.
- **Every one of them makes mistakes.** Try something harmless first and learn how to stop it.

## How we made this list

We make Handy AI, so we are not neutral. It is by far the smallest here, and it is in the list because of the people it is made for. We did not try the others. What we write comes from their own pages and from GitHub's numbers, read on December 30, 2026. Left out: apps whose code is not public, such as Gemini, zerotap and Lumtap. Those are in our comparison of [AI apps that use your Android phone for you](https://gethandyai.app/ai-apps-that-use-your-android-phone).

Do you want Claude in particular? [Can Claude control an Android phone?](can-claude-control-an-android-phone.md)

One is missing, or something changed? [Open an issue](https://github.com/fainir/handy-ai/issues/new).
