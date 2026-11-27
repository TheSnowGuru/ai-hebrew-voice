# Hebrew TTS / STT Pitfalls

Practical notes for building Hebrew voice agents. Most issues come from three facts: Hebrew is written **without vowels**, it is **gendered** almost everywhere, and real calls are full of **English and numbers**.

## Text-to-Speech (TTS)

### 1. Missing vowels (ניקוד) → wrong pronunciation
Unvocalized Hebrew is ambiguous. `ספר` can be *sefer* (book), *sapar* (barber) or *safar* (counted). TTS engines guess from context and sometimes guess wrong — especially on names, short phrases and isolated words.

- Test every fixed phrase (greeting, closing, confirmations) by ear.
- For problem words, add partial niqqud (only the letters that disambiguate), or rephrase.
- Prefer full sentences over fragments — context improves the engine's guess.

### 2. Numbers: let the LLM write them out
Digits are the #1 source of bad Hebrew TTS. `3` can be *shalosh* / *shlosha* / *shlishi* depending on gender and role; `14:30` and `149.90` are read inconsistently.

- Instruct the model to output numbers **as Hebrew words** (all templates here do).
- Amounts: "מאה ארבעים ותשעה שקלים ותשעים אגורות", not "149.90 ₪".
- Times: "שתיים וחצי בצהריים", always with בבוקר/בצהריים/בערב.
- Phone numbers: digit by digit, grouped 3–3–4, then ask for confirmation.
- Dates: "העשרים ושמונה בנובמבר" — avoid `28/11` (and never US-style `11/28`).

### 3. Gender agreement
Hebrew verbs, adjectives and pronouns agree with gender. An agent that switches between "אני בודק" and "אני בודקת" mid-call sounds broken.

- Fix the agent's gender with `{{agent_gender}}` and match it to the TTS voice.
- Address the caller neutrally until gender is clear: plural ("תגידו לי"), infinitive ("צריך ללחוץ"), or impersonal ("אפשר…").
- Never guess the caller's gender from their name.

### 4. Mixed Hebrew/English (code-switching)
Brand names, product names and tech terms ("אפליקציה", "וואטסאפ", "Wi-Fi") are common.

- Write foreign words the way they're said in Hebrew when the engine mispronounces them (`וואטסאפ` instead of `WhatsApp`).
- Spell acronyms explicitly if needed ("סי-וי-וי").
- Keep RTL/LTR mixing out of spoken output where possible — some engines reorder or skip LTR runs.

### 5. Symbols and abbreviations
`₪`, `%`, `׳`, `״`, `וכו׳`, `ת״ז`, `א׳–ה׳` may be read literally, skipped, or mangled.

- Expand abbreviations: "תעודת זהות", "ראשון עד חמישי".
- Don't read URLs or emails aloud — offer to send them by SMS.

### 6. Prosody
- Short sentences. Hebrew TTS gets flat on long clauses.
- One question per turn.
- Use commas and dashes to force pauses in phone numbers and confirmations.

## Speech-to-Text (STT)

### 1. Numbers come back in every format
Callers say "אפס חמש שתיים…", "חמישים ושתיים…", or mix in English digits. STT may return words, digits, or a mix.

- Normalize before using: map Hebrew number words to digits in your tool layer.
- Always read back what you captured and ask for confirmation.

### 2. Names and spelling
Israeli names come from many languages; STT often mis-transcribes them.

- Ask the caller to spell: "ד׳ כמו דוד".
- Confirm by reading back, and store the raw transcript alongside the parsed value.

### 3. Prefixes glued to words
Hebrew attaches prepositions and conjunctions (ו, ב, ל, ה, מ, ש) to the next word. "ולמחר", "שבשמונה" — keyword matching on raw text misses these.

- Match intents with the LLM, not with regex on raw transcripts.

### 4. Short confirmations
"כן", "לא", "אה", "אוקיי", "בסדר", "סבבה" are short and easily dropped or confused with noise.

- For critical confirmations, ask a question whose answer is more than one syllable, or repeat the key detail and ask again.

### 5. Background noise, accents, speed
Calls come from cars, streets and speakerphones; callers speak fast, with Russian, Arabic, French, Amharic and English accents.

- Tune endpointing (silence timeout) — too aggressive cuts callers off mid-number.
- Allow barge-in, but don't treat every "אהה" as an interruption.

## Conversation design

- **AI disclosure:** for outbound calls, say up front that this is an automated/digital assistant where required (see `{{ai_disclosure}}`).
- **Escalation:** always give an immediate path to a human on explicit request.
- **Sensitive data:** never ask for full card numbers, CVV or passwords by voice.
- **Emergencies:** route to מד״א (101), police (100), fire (102) before anything else.

---

*By [Speaq.Ai](https://speaq.ai) — Hebrew AI voice agents for businesses.*
