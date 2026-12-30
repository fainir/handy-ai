# Can Claude control an Android phone?

**Yes, but not with the Claude app alone.** The Claude app can hand something to another app, such as a draft message or an alarm. To have Claude open apps, tap, type and swipe, you need either a computer with Claude Code, or an app on the phone that connects to Claude.

| Way | What Claude can do | You need | Cost |
|---|---|---|---|
| [The Claude app](#1-the-claude-app-for-android) | Draft messages and emails, set alarms and timers, read and add calendar entries, show places on a map | The app | Part of every plan |
| [Claude Code with Mobile MCP](#2-claude-code-on-a-computer) | See the screen, open apps, tap, type, swipe | A computer, a USB cable, USB debugging | A paid Claude plan. Mobile MCP is free |
| [An app on the phone](#3-an-app-on-the-phone-no-computer), such as Handy AI (ours) | The same, without a computer | Android 11 or newer, the accessibility permission, an Anthropic API key | You pay Anthropic for what you use |

## 1. The Claude app for Android

Ask in the chat, for example "Set an alarm for 7 tomorrow" or "Draft a WhatsApp message to my study group that tonight is cancelled". For a message, Claude writes the text and opens the app with it. You press Send. It works on every plan.

It cannot tap around in other apps, see your contacts, or create reminders on Android. The whole list is in [Anthropic's help page](https://support.claude.com/en/articles/11869629-use-claude-with-android-apps).

Two things that sound similar and are not:

- **Claude Code in the Claude app** is the other way around. Your phone steers Claude, and Claude works on your computer or in the cloud ([Claude Code on mobile](https://code.claude.com/docs/en/mobile)).
- **Claude Duet** works in the accounts you connect and in its own browser in the cloud, not in the apps on your phone ([what it can and cannot do](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)).

## 2. Claude Code on a computer

Best for testing your own app, or for a job that you want to watch on a big screen. [Mobile MCP](https://github.com/mobile-next/mobile-mcp) is a free, open-source connection between Claude Code and a phone.

1. On the phone, open **Settings > About phone** and tap **Build number** seven times. Then turn on **USB debugging** in **Developer options**. On some phones the menus have other names.
2. On the computer, install [Node.js](https://nodejs.org/en/download/) 20 or newer and Android's [platform tools](https://developer.android.com/tools/releases/platform-tools). On a Mac with Homebrew: `brew install --cask android-platform-tools`
3. Plug the phone in, allow the computer on the phone's screen, and check:

   ```bash
   adb devices
   ```

   Your phone has to be in the list with the word `device` behind it.
4. Add the connection to Claude Code:

   ```bash
   claude mcp add mobile-mcp -- npx -y @mobilenext/mobile-mcp@latest
   ```

5. Start `claude` and ask: "Open the Settings app on my phone and tell me which Android version it has."

Mobile MCP sends anonymous usage numbers to its makers. To turn that off, add `-e DO_NOT_TRACK=1` in front of the `--` in the command.

It also works without Mobile MCP. Claude Code can call `adb` itself: `adb exec-out screencap -p > screen.png` takes a picture of the screen, `adb shell input tap 540 1200` taps on it. Mobile MCP makes it easier, because it also gives Claude a list of the buttons and fields on the screen.

**In Codex:** `codex mcp add mobile-mcp -- npx -y @mobilenext/mobile-mcp@latest`

## 3. An app on the phone, no computer

Best for everyday tasks, and for people who have trouble seeing or touching the screen. An app with Android's accessibility permission may read the screen and tap in other apps. Claude decides what to tap.

[Handy AI](../README.md) is ours: open source, built only for Claude, made first for blind, low-vision and motor-impaired people.

1. Install it from [Google Play](https://play.google.com/store/apps/details?id=com.claudeagent.phone).
2. Get a key in the [Anthropic console](https://console.anthropic.com/settings/keys) and save it in the app. Anthropic bills the key by use. A Free or Pro plan does not cover that. Max, Ultra and Team plans come with [a monthly amount for the API](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans) that does.
3. Say or type: "Read the text on this screen." Android asks for the accessibility permission once.

Other apps with public code that accept a Claude key include Mika, Pinky, OpenPhoneUse and OpenDroid. How they differ: [open-source AI agents for Android](open-source-ai-agents-for-android.md).

## Is it safe?

It is about as safe as handing your unlocked phone to someone who is helpful and sometimes wrong.

- **Claude gets to see the screen.** Every step sends a picture or the text of the screen to Anthropic, including messages and notifications on it.
- **It can tap the wrong thing**, even Send or Buy. Start with something harmless, watch, and know where the Stop button is.
- **Text on the screen can try to mislead it.** A message or a web page may contain instructions that did not come from you.
- **Keep passwords and payments to yourself.**
- **Turn USB debugging off** when you are done. A computer you have allowed can control the phone.

## Questions

**Do I need root?** No, for none of the three.

**Does it work without a cable?** Yes. Android 11 and newer have **Wireless debugging** in the developer options. Pair once with `adb pair`, then connect with `adb connect` ([Android's guide](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi)).

**Can ChatGPT or Gemini do it?** Gemini can use some apps on some new phones by itself. For ChatGPT you need a separate app. We keep a comparison of [apps that use an Android phone for you](https://gethandyai.app/ai-apps-that-use-your-android-phone).

**And an iPhone?** Mobile MCP also works with a real iPhone on a cable. Handy AI is for Android only.

---

We make Handy AI, so we are not neutral about the third way. Checked on December 30, 2026 against the pages linked above. We read the steps for Mobile MCP in its documentation and did not run them on a phone. Something is wrong or out of date? [Open an issue](https://github.com/fainir/handy-ai/issues/new).
