# gemma CLI

Terminal client for a shared, self-hosted Gemma 4 26B gateway. One Python 3 file, no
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

Limits: 5 requests per minute per person (no personal daily cap); the gateway tells you
when a limit resets. The model runs on free Kaggle GPUs and sleeps after 30 idle
minutes, so the first request after a quiet spell prints "Starting the model on
Kaggle..." and waits (usually 2-5 minutes) before answering.

**Do not send confidential, client, patient (PHI) or personal data.** The model
runs on third-party cloud GPUs (Kaggle) reached through an ngrok tunnel.

## Admin

`gemma-admin` (same repo) manages users and the Kaggle session (`add`, `revoke`,
`list`, `usage`, `status`, `up`, `down`); it needs `GEMMA_API_URL` and
`GEMMA_ADMIN_KEY`. See the gateway README.
