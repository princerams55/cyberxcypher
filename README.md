<img width="128" height="128" alt="app_logo" src="https://github.com/user-attachments/assets/01af3c59-c3bf-4ec2-882e-b2e0b041568f" />


CyberXCypher

Build your own secret language, then chat in it over *any* app (WhatsApp, Facebook, Telegram, SMS…). Encode a message, paste the result into the chat, and your contact decodes it with the same language.

**Live demo:** https://princerams55.github.io/cyberxcypher/

## How it works

1. **Create a language.** Name it and stack as many ciphers as you like.
2. **Share it.** Tap *Share code* and send the language code to your contact privately. Agree on the passphrase separately.
3. **Encode.** Type a message, tap *Encode*, copy the result into any chat.
4. **Decode.** Your contact pastes the received text into CyberXCypher and taps *Decode*.

Everything is one screen: pick a language, edit its ciphers, and encode or decode right there.

## Languages and ciphers

A **language** is a named, ordered stack of ciphers. Encoding runs the stack top to bottom; decoding runs it in reverse. You can keep many languages, one per chat or group.

| Cipher | What it does |
|---|---|
| 🔒 Passphrase Lock | AES-256-GCM encryption. Key from PBKDF2-SHA256 (310,000 rounds) with a random salt per message. Built on the browser's Web Crypto API. |
| Caesar shift | Shifts letters by a chosen amount |
| Vigenère keyword | Shifts letters using a repeating keyword |
| Atbash mirror | A↔Z, B↔Y… |
| Reverse text | Reverses the message |
| Morse code | Letters and digits to dots and dashes |
| Roman numerals | Each letter/digit becomes a Roman numeral |
| Number code | A=1, B=2… |
| Letter-number grid | Each character becomes a code like `C4`, with a grid shuffled by your language's seed |
| Symbol swap | Swaps every character for a symbol: keyboard symbols (©★→∞), emoji faces, Braille, runes, Cyrillic + Greek, a mix of everything, or **your own symbols** |

Symbol swaps and grids use a random seed stored in the language, so each language has its own unique mapping. Tap 🎲 to reshuffle.

## Hide messages in photos (steganography)

After encoding a message in your language, you can hide the result inside a photo:

1. Tap **📷 Hide result in a photo** and pick any picture.
2. The message is tucked into the photo's pixels (the lowest bit of each colour value, a change of at most 1 out of 255, invisible to the eye).
3. **Save** or **Share** the new photo. Your contact opens CyberXCypher, taps **🔍 Reveal from a photo**, and then **Decode**.

Important: hidden messages only survive in the **original file**. WhatsApp, Facebook and Instagram compress normal photos and wipe the message. Send the photo as a **document/file** (WhatsApp "Document", Telegram "Send as file", email attachment, cloud link).

The photo is saved as PNG and resized to at most 1600 px on its longest side, which still leaves room for thousands of characters. Hiding is obscurity, not encryption: use a language with the 🔒 Passphrase Lock so the hidden text stays unreadable even if someone finds it.

## Security: it depends on your language

CyberXCypher shows a strength meter for every language:

- **Strong:** the language includes the 🔒 Passphrase Lock. Security then comes from AES-256 and your passphrase.
- **Weak:** only classical ciphers and symbol swaps. These are fun and look secret, but a determined person can crack them. Stacking more of them does not make them strong.

Put symbol swaps *after* the lock to make real ciphertext look like emoji or symbols.

## Honest limits

- Passphrase strength matters. Use several random words.
- Anyone with the passphrase can read every message in that chat. There is no forward secrecy.
- The language code contains seeds, shifts and keywords, so send it privately. It never contains your passphrase.
- Chat platforms can still see that you sent a message, to whom, and when. Only the content is hidden.
- Runs entirely in the browser. Languages are saved in local storage on your device; passphrases are never saved.
- Not independently audited. Treat as a prototype.

## Your logo

The page shows `logo.png` at the top. Upload your logo to the repository next to `index.html` and name it exactly `logo.png` (lowercase). It is also used as the browser tab icon. Without it, a simple lock icon is shown instead.

## Run locally

Open `index.html` in a browser. No build step, no dependencies.

## Deploy to GitHub Pages

Push `index.html`, `logo.png` and `README.md` to a repo → Settings → Pages → deploy from `main` branch, root folder.

## Roadmap

- **Share sheet:** send text from WhatsApp/Facebook straight into CyberXCypher to decode.
- **Custom keyboard:** encode as you type inside any chat app.
- **Native mobile app** (React Native or Flutter) with passphrases in the device keychain.
- QR-code language sharing, Argon2id key derivation, more ciphers (Polybius, Playfair, rail fence).
