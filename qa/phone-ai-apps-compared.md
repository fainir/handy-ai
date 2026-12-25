# The page "AI apps that can use your Android phone for you"

[The page](https://gethandyai.app/ai-apps-that-use-your-android-phone/) compares seven apps that operate an Android phone for a person. It exists because ChatGPT recommends Handy AI for this need: from 18 to 23 December 2026 it sent 66 of 375 store visitors and 43 of 155 installs (Play Console, visitors and installs by source). In three months Google had never shown gethandyai.app for a search about this, because no page on the site answered it.

## Rules for this page

- Say who each app is for. Describe Handy AI only as an app for people who are blind, have low vision or have a motor impairment. Google Play lets an app plan and carry out actions through the accessibility permission only if it is an accessibility tool, and Handy AI is declared as one ([Google's rule](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en): "A general assistant that is voice-activated, for example, that targets a large user population ... would not qualify"). Never sell it here, or on the home page, as a helper for everyone.
- Send people to another app when it fits them better. Gemini comes first for people with a supported phone.
- Say that we make Handy AI and that the other six were not tested.

## What the page says and where it comes from (read on 2026-12-26)

| Statement | Source |
|---|---|
| Gemini: multi-step tasks in select apps, "a beta feature", in the background, the person completes the final step; examples "Book a ride to the airport", "Order pizza for delivery", "Add milk and eggs to my grocery cart" | [Google's guide](https://support.google.com/gemini/answer/16940971?hl=en) |
| Gemini: Pixel 10, 10 Pro, 10 Pro XL, 11, 11 Pro, 11 Pro XL, 11 Pro Fold; Samsung Galaxy S26 series, Z Flip 8, Z Fold 8, Tab S12 series; Motorola Signature 27; India, Japan, South Korea (not on Pixel), the UK, the US; 18 or over; English, Japanese, Korean, Spanish; permission for each app; daily limits | [Google's guide](https://support.google.com/gemini/answer/16940971?hl=en) |
| Handy AI: a key can be sent to the phone from a computer with a one-time code | [Set-up page](../docs/setup.html) |
| Gemini: "During automation, Gemini takes screenshots, which can include any info visible in the app. Screenshots are reviewed by trained reviewers and used to improve Google services if History is on." | [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en#mydata_screen_automation) |
| Gemini: screen automation is ticked in the column "Without a Google AI plan", so no paid plan is needed | [Google's table of plans](https://support.google.com/gemini/answer/16275805?hl=en) |
| Voice Access: for "anyone who has difficulty manipulating a touch screen (e.g. due to paralysis, tremor, or temporary injury)"; commands "open Gmail", "scroll down", "tap next"; uses the accessibility permission; no price and no in-app purchases shown | [Google Play](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.voiceaccess) |
| Voice Access: Android 8.0 or newer | The version Google Play stores for the app, read from its page |
| Voice Access: collects crash logs, diagnostics, app interactions, in-app search history, installed apps, other actions and device numbers. Screen content and audio are not in the list | [Google Play, data safety](https://play.google.com/store/apps/datasafety?id=com.google.android.apps.accessibility.voiceaccess) |
| Voice Access: English, Spanish, German, Italian, French, Portuguese, Japanese | [Google's guide](https://support.google.com/accessibility/android/answer/6151848?hl=en) |
| Voice Access does not work out a whole task | Its guide and [list of commands](https://support.google.com/accessibility/android/answer/6151854?hl=en) name single steps only |
| Panda: "helps people with visual and motor disabilities"; the WhatsApp example; "announces what it's doing as it does it, and vibrates when it starts and finishes a task"; accessibility permission; in-app purchases | [Google Play](https://play.google.com/store/apps/details?id=com.blurr.voice) |
| Panda: Android 8.0 or newer | The version Google Play stores for the app, read from its page |
| Panda: reads screen text and layout through the accessibility service, and takes screenshots "when visual context is needed"; sends "conversations, screen context, and other prompt material" to "Google (Gemini and related AI)" | [Its privacy policy](https://www.steepwind.com/privacy-policy) |
| Panda: sign-in with Google, an email code or Microsoft; "On the free plan, your data is used to train our models. On Pro and Bring Your Own Key, your data is used only if you choose that." No prices on the site | [Its privacy policy](https://www.steepwind.com/privacy-policy) |
| Handy AI: Android 11 or newer, step limit, up to 10 included steps for each Android profile, offered as "Try included Claude"; what each step sends (task, recent actions, screenshot) | [README](../README.md) |
| Handy AI: included steps pass through the Betterloop gateway, which does not keep the request and keeps the encrypted reply for up to one hour | [README](../README.md), [privacy policy](../docs/privacy.html) |
| Handy AI: Claude is told not to pay, delete or type passwords unless asked. "That is an instruction to the model, not a sandbox: the service can tap anything you can"; Stop ends a task | [README](../README.md), "Safety" |
| Handy AI: no account needed for the included steps or for your own key | [Privacy policy](../docs/privacy.html) |
| zerotap: "An AI agent for Android"; its small label on the screen pauses or stops a task; typing or speaking, saved tasks (Quick Actions), scheduled tasks, Android 8 and later, free actions every month after a Google sign-in, plans, or a one-time unlock with your own key or ChatGPT account | [Its website](https://zerotap.app/) |
| zerotap: a second app, zerotap agent, from GitHub does the tapping, "because Google Play doesn't allow both in one"; accessibility permission | [Its page about the agent](https://zerotap.app/agent) |
| zerotap Cloud (free actions and plans): "our server may send your task and the screen content needed to carry it out" to Google's Gemini API, or to OpenRouter, which passes it to "the provider of the selected AI model (for example Google, OpenAI or Anthropic)"; screen content "is NOT stored on our servers" | [Its privacy policy](https://zerotap.app/privacy-policy) |
| zerotap: "Screen content and commands are used for the task in progress, then discarded"; with your own key, "straight from your phone to the provider" | [Its website](https://zerotap.app/) |
| OpenPhoneUse: Android 11 or newer, MIT license, not on Google Play; ChatGPT sign-in or a key for OpenAI, Claude, Gemini, Grok; the app is free and the AI is paid to its provider; needs the accessibility permission; asks before "the payments and security changes it recognises", "never types your passwords"; data goes "from your phone straight to that provider" | [Its README](https://github.com/joungminsung/OpenPhoneUse) |
| OpenPhoneUse: Play Protect blocks the install; the guide says to turn "Scan apps with Play Protect" off, install, and "turn it back on right away" | [Its README](https://github.com/joungminsung/OpenPhoneUse), "Install" |
| Lumtap: "contains no AI and never acts on its own"; "It uses Android's Accessibility permission, which you turn on yourself"; Claude, ChatGPT (you turn on Developer mode first, [its setup guide](https://lumtap.tech/docs)), Cursor, Grok Bot; you watch while it works; Android 8.0 or newer; email code; connector; one-time purchase | [Its website](https://lumtap.tech/), [Google Play](https://play.google.com/store/apps/details?id=app.lumtap) |
| Lumtap: "Our servers do not store screenshots, screen text or anything you type"; banking, payment, wallet, password, SMS, app store and Settings apps "blocked by default" | [Google Play](https://play.google.com/store/apps/details?id=app.lumtap) |
| Google Play's rule about apps that act on their own, and the exception for accessibility tools | [Google's policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en) |
| Louie Voice Control: older lists suggest it for blind people ([one of them](https://www.pathstoliteracy.org/resource/louie-voice-control-free-android-app-control-your-apps-just-voice-commands)); its page `com.visioapps.louie` answered "not found" for India, the US and the UK | Google Play, read on 2026-12-26 |

Left out on purpose: Twent (about 100 installs, similar to zerotap), and tools that drive a phone from a computer.

## Keep it true

Read the sources again by 26 March 2027, Gemini first, because its list of phones and countries grows. If the free steps in Handy AI change, change its cost line and the cost column.
