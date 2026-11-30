# ChatGPT bot — GapGPT

A tiny chat client that talks to `gpt-4o` through GapGPT.

## Setup

Never put your API key in the code. Set it as an environment variable:

```bash
export GAPGPT_API_KEY="your-key-here"
```

Or copy `.env.example` to `.env` and fill it in. `.env` is ignored by git.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook chatgpt.ipynb
```

Type your question when asked. The answer is printed from `response.choices[0].message.content`.

## Tech

- Python
- OpenAI Python client, pointed at `https://api.gapgpt.app/v1`
- Model: `gpt-4o`, `max_tokens=2048`, `temperature=0.9`

## License

MIT
