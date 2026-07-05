# password-strength-checker
A clean, local-first website that evaluates password strength in real-time to help users create highly secure credentials.
# Passcheck

A simple, no-nonsense password strength checker that runs entirely in your browser. No sign-ups, no servers, no tracking. Just open the file and start typing.

I built this because I wanted a tool that actually tells you *why* a password is weak instead of just showing a red bar and leaving you guessing. Passcheck breaks down the strength score, estimates how long it would realistically take someone to crack your password, and can even check it against known data breaches — all without ever sending your actual password anywhere.

## Why I made this

Most password checkers online feel like a black box. You type something in, get a color, and that's it. I wanted something that:

- Explains its scoring in plain language, not just a number
- Never touches a server unless you specifically ask it to
- Works completely offline if needed
- Is small enough to read the entire source code in one sitting

## What it does

**Strength scoring**
Uses entropy-based calculations to rate your password and gives you a realistic crack-time estimate, not some scary marketing number.

**Breach checking (optional)**
If you want to check whether your password has shown up in a known breach, Passcheck uses the Have I Been Pwned API the safe way — through k-anonymity. Only the first 5 characters of your password's SHA-1 hash ever leave your browser. The full hash, and definitely the full password, never gets sent anywhere.

**Password generator**
Need a stronger password or passphrase? There's a built-in generator that uses your browser's own secure random number generator (`crypto.getRandomValues`), so nothing is predictable or reused from a wordlist sitting on a server somewhere.

**Criteria checklist**
A straightforward checklist tells you exactly what's missing from your password:
- At least 12 characters
- An uppercase letter
- A lowercase letter
- A number
- A symbol
- Not a common or obvious password

**Fully client-side**
Everything happens in your browser tab. Close the tab, and nothing is left behind — no cookies you didn't agree to, no analytics scripts, no hidden database.

## How it works

1. You type a password into the box. It stays in your browser's memory for that tab only.
2. Passcheck instantly shows you a strength meter, a crack-time estimate, and a checklist of what could be improved.
3. If you want, you can turn on the breach check. Only a small hash prefix gets sent out — your real password never leaves the page.

## Running it

There's no installation and no build step. This is a single static HTML file.

```bash
git clone <your-repo-url>
cd passcheck
```

Then just open `passwordanalayzer.html` in any modern browser. That's it. You can also host it on GitHub Pages, Netlify, or literally any static file host, since there's no backend involved.

## Frequently asked questions

**Do you store what I type?**
No. There's no server-side database and no analytics tracking. Your password never leaves the tab unless you turn on the breach check yourself.

**How exactly does the breach check work?**
Your password gets hashed with SHA-1 right there in your browser. Only the first 5 characters of that hash are sent to the Have I Been Pwned range API. The server on the other end never sees the rest of the hash, let alone your actual password.

**Is this open source?**
Yes. It's a single static HTML file, so you can read every line of the source, copy it, modify it, or run it completely offline.

**Should I actually type my real password in here?**
For checking the general strength of a password pattern you use, sure, go ahead. But if you're the cautious type, just type a similar-strength example instead. The scoring only cares about structure — length, character variety, patterns — not the actual identity of the password.

## Tech behind it

- Plain HTML, CSS and JavaScript — no frameworks, no dependencies
- `crypto.getRandomValues` for secure random generation
- SHA-1 hashing done locally for the breach check
- Have I Been Pwned's k-anonymity range API for the optional breach lookup

## Contributing

This started as a personal project, but if you spot a bug or have an idea to make the entropy calculation smarter or the UI cleaner, feel free to open an issue or send a pull request.

## License

Feel free to use, copy, or modify this for your own projects. A mention or link back is always appreciated but not required.
