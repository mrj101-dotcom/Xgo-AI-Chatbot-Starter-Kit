# AI Chatbot Starter Kit

**Price: US$49 one-off**
**By Joel Garland — Garland AI**

## What it is

A single-file HTML/JavaScript chatbot template (`chatbot.html`) that answers from a built-in FAQ list you edit yourself. No external AI API key is required for the demo version, and it works offline in a browser — just open the file.

## What is included

- `chatbot.html` — the whole chatbot in one file: page, styles, chat window, and the FAQ list
- `README.md` — this file, with setup and how to connect it to your own AI provider later

## How to use

1. Open `chatbot.html` in a browser. Try asking it one of the example questions, like "What are your opening hours?" or "How much is delivery?"
2. Edit the FAQ list. Search for `EDIT ME — YOUR FAQ LIST` in the file. Replace the example questions and answers with your own business's real questions and answers. Keep each answer short and true.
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
