# Bill Sakha

Voice-first electricity bill payment for Karnataka. The user speaks in Kannada (or English or Hindi), hears the bill, says yes, approves a simulated UPI request, and hears a confirmation. No typing.

## Run it
No install, no API keys, no build step.

1. Download or clone this repo.
2. Open `index.html` in Chrome (desktop or Android). Allow the microphone when asked.
3. Press the mic and say: "Bill yeshtu?" Then "Haudu".

Or serve locally: `python3 -m http.server 8000` and open http://localhost:8000.

## How it works
- Speech to text: browser Web Speech API (`kn-IN`, with `en-IN` and `hi-IN`).
- Text to speech: browser `speechSynthesis`. If the device has no Kannada voice, it speaks Roman Kannada.
- Flow is a small state machine: ASK, CONFIRM, PAY, DONE, MORE, END, ERROR.
- Bill data and payment are mocked in the page. Three demo customers, including one overdue with a late fee.

## When things go wrong
- Low confidence (below 0.6) or noise: asks again; after 2 misses switches listening to English; after 3 shows a helpline button.
- Accents and spellings: yes/no/bill words matched across Kannada, Roman Kannada, English and Hindi, with fuzzy matching.
- Mixed language like "bill pay maadi" works. Saying "English" or "Hindi" switches language.
- Unclear answer at confirmation: repeats the amount, never pays on a guess.
- Silence: prompts once at the first timeout, ends the session at the second.
- No mic or unsupported browser: large tap buttons do the same steps.

## For judges
Open "Judge panel" on the page. It shows state, last heard text and confidence, and has buttons to simulate speech and noise, so the flow can be tested without a microphone.

## Limits
Chrome's Kannada recognition varies by accent and noise. Real deployment would use a Kannada-tuned speech model and the utility's payment API.
