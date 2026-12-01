# gemma CLI

Terminal client for a shared Gemma 4 26B gateway. One Python 3 file, no
dependencies (Python 3.8+, macOS/Linux).

## Install

```bash
mkdir -p ~/bin
curl -fsSL https://raw.githubusercontent.com/MAINAKSAHA07/gemma-cli/main/gemma -o ~/bin/gemma
chmod +x ~/bin/gemma
# add ~/bin to PATH if it isn't already:  export PATH="$HOME/bin:$PATH"
gemma login                # paste the gateway URL and your personal key
```

`gemma login` saves `~/.config/gemma/config.json` with permissions 600. You can
use `GEMMA_API_URL` and `GEMMA_API_KEY` environment variables instead.

## Use

```bash
gemma "Explain Kubernetes architecture in 5 bullets"
git diff | gemma "Review this diff"
cat app.py | gemma -s "You are a terse senior reviewer" "Find bugs"
gemma chat                 # multi-turn; /reset clears history, /exit quits
gemma --no-stream -t 0.2 "Give me a regex for ISO dates"
```

Limits: 5 requests per minute and 100 per day per person; the gateway tells you
when a limit resets.

**Do not send confidential, client, patient (PHI) or personal data.** The model
runs on free-tier APIs whose providers may log prompts.

## Admin

`gemma-admin` (same repo) manages users; it needs `GEMMA_API_URL` and
`GEMMA_ADMIN_KEY`. See the gateway README.
