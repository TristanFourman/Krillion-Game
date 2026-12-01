# Krillion Game — agent notes

Read this before editing. This is a deep-sea reverse-trivia game: the first accepted answer locks the round. Points: Plankton 10, Too Clever 15, Schooler 30, Rare 60, Deep Cut 85, One in a Krillion 100. Each point equals 10 metres.

Daily Dive is seven prompts selected deterministically from the UTC date. Puffer Party is server-authoritative: the server owns turns, timer, accepted answers, scores, lives and used-answer tracking. Never trust client-submitted scores or client clocks. Two lives per player; correct answers pass the puffer clockwise; if fuse has 8 seconds or less remaining, reset it to 8 seconds. Wrong answers consume time. Keep keyboard/mobile accessibility and never commit secrets.

Run with Node 20+: npm install && npm run dev. Run npm run build before committing UI changes.