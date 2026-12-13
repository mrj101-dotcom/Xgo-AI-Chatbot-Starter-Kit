# AI Chatbot Starter Kit

**Version: 1.3.2**  •  **Price: US$49 one-off**  •  Works offline, no account needed

## What's new in v1.3.0 (Dec 2026)

- New screens in `chatbot.html`: **Chat**, **All FAQs**, **Settings**, and **Help & Privacy** — separate tabs, all buttons working.
- Settings now let you change the business name and contact details in the app (saved on your device) instead of editing code for everyday changes; the FAQ list is still editable in the file.
- Navy / teal / gold theme, larger 18px text, realistic layout. No external requests, replies are instant.

## Settings, help, privacy & offline mode

- **Settings:** in-app Settings screen (HTML products) or `config.example.json` / `--settings` (Python products). Change names, defaults, and limits there — no code editing needed for everyday changes.
- **Help:** in-app Help screen, plus this README. Every screen and button is labelled in plain English.
- **Privacy:** see `PRIVACY.md` in this pack. Works offline, no account, no tracking, nothing sent anywhere.
- **Offline mode:** the built-in features run on your own device with no internet connection and no API key. A live connection, if you want one later, needs your own account/API key — see the Honest limits section below.


**Price: US$49 one-off**
**By Joel Garland — Xgo AI**

## What it is

A single-file HTML/JavaScript chatbot template (`chatbot.html`) that answers from a built-in FAQ list you edit yourself. No external AI API key is required for the demo version, and it works offline in a browser — just open the file.

## What is included

- `chatbot.html` — the whole chatbot in one file: page, styles, chat window, and the FAQ list
- `README.md` — this file, with setup and how to connect it to your own AI provider later

## How to use

1. Open `chatbot.html` in a browser. Try asking it one of the example questions, like "What are your opening hours?" or "How much is delivery?"
2. Edit the FAQ list. Search for `EDIT ME — YOUR FAQ LIST` in the file. Replace the example questions and answers with your own business's real questions and answers. Keep each answer short and true.

## Try it — example

- You type: `What are your opening hours?`
- It answers: `We are open Monday to Friday, 9am to 5pm, and Saturday 9am to 12pm. We are closed on Sundays and public holidays.`
- You type: `Do you sell purple elephants?`
- It answers honestly that it has no answer in its FAQ list, and gives your contact details instead of guessing.
- Empty messages do nothing, questions are limited to 500 characters, and the **Clear** button empties the chat and restarts the welcome message.
3. Change the business name, colours, and welcome message at the top of the file — they are marked `EDIT ME`.
4. Save the file and put it on your website, or send it to your web person with a note saying "please add this to our site".

## How it answers

- It looks for keywords in what the visitor types and matches them to your FAQ list.
- If it finds a match, it gives your answer.
- If it does not find a match, it says so honestly and offers your contact details — it does not invent an answer.
- It does not learn, remember visitors, or send data anywhere. All answers come from the FAQ list in the file.

## How to connect it to your own AI provider later

The demo version does not call any AI service, so there is no API key to leak and no per-message cost. If you later want real AI answers:

1. Choose a provider (for example OpenAI, Anthropic Claude, or Google Gemini) and create your own API key in that provider's dashboard. Never put an API key directly into a public web page — anyone who views the page source could copy it.
2. The safe way is a small server-side step: your website sends the visitor's question to your own server, your server calls the AI provider with your key, and your server sends the answer back. Ask your web developer to build that step, or use your provider's official guidance for a website chatbot.
3. Keep the FAQ list as a fallback. If the AI service is down, or the answer is not confident, the chatbot should fall back to your FAQ answers or to your contact details.
4. Test every answer before you go live, and check the AI's answers regularly — AI can invent prices, dates, and policies.

## Honest limits

- Demo only. This is a starter template with a keyword FAQ, not a real AI chatbot. It will not understand questions that are not in your FAQ list, and it will not answer in its own words.
- It does not take bookings, take payments, or check stock, prices, or availability. Do not present it as if it can.
- It stores nothing and sends nothing anywhere. If you add an AI provider later, that provider's privacy and data rules will apply — read them first.
- Check every FAQ answer before you publish it. Wrong answers on your website are your responsibility, even if they came from a template.
- This kit is for your own business use. You may use it on your own website, but do not resell the kit itself as your own work.

**US$49 one-off.**

## Speed — quicker response time

- **Replies are instant.** The chatbot answers from its built-in FAQ list in the browser, with no artificial delay — the old 300 ms pause has been removed.
- It works offline, with no API key and no network call. Live speed, if a buyer later connects their own AI provider, depends on that provider.
- Speed here means the demo answers instantly — not a claim to be faster than ChatGPT, Grok, or any big platform.

## How Xgo compares with the big platforms — honestly

- **Simple:** single-file or standard-library code a buyer can read, edit, and run on their own computer. No hidden service, no black box, no 100-file install.
- **Offline demo, no subscription:** the demo runs with no account, no API key, and no internet connection. One-off price, no monthly fee, no per-message bill.
- **Yours to keep:** the files are the buyer's to run and change. No account to be locked out of, no platform change that takes a feature away overnight.
- **Honest limits, in writing:** every pack says what it does not do.

We do **not** claim to outperform Grok / xAI, OpenAI, or any big platform on capability, speed, or scale. They are far bigger systems, built by far bigger teams. Xgo wins on being small, simple, readable, cheap, and yours.

## Google Gemini (1.3.2)

**What Gemini can do:** Google's Gemini models (for example `gemini-3.8-flash`) understand text and images, handle long documents, and answer fast through the Gemini API. You use your own API key from Google AI Studio — see `GEMINI.md` for the exact endpoint, model, and setup.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, up to 64,000 tokens of output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**What this product does with it:** Optional upgrade: instead of answering only from the built-in FAQ list, send the visitor's question to Gemini's `generateContent` endpoint and show the answer. This needs your own server-side code or proxy — never put your API key in `chatbot.html`, because anyone who views the page source could copy it. The FAQ-only version keeps working offline with no key at all.

**Honest limits:** This product does not beat Gemini on raw capability, model size, or scale — Gemini is Google's model, and this starter simply gives you a simple way to use it. Gemini needs internet, your own key, and Google's usage terms (which may include charges). The product still works fully offline without Gemini. Gemini can get things wrong, so check its answers before acting on them. What Xgo offers instead is honest and simple: a one-off price, no subscription, no account needed, and a starter made to help people.

## Future-proofing (v1.3.2 — Dec 2026)

- **Version:** 1.3.2.
- **New in 1.3.2:** Gemini 3 models — default `gemini-3.8-flash`, pro option `gemini-3-pro` — see `GEMINI.md`; version bump only, no price change. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open chatbot.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no platform API here: it is a single HTML file with keyword matching. If browsers change, test it in a current Chrome / Firefox / Safari and keep the JavaScript plain (no frameworks, no external scripts).
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.
