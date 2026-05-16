# guardrails-middleware

Drop-in Python middleware that adds **safety and validation to any
Claude-powered app**. Replace `Anthropic()` with `Guarded()` — every
`messages.create` call is screened on the way in and out, with a safe fallback
on any violation or upstream error.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env        # add ANTHROPIC_API_KEY
python guardrails_middleware.py
```

## Usage

```python
from guardrails_middleware import Guarded, Policy

g = Guarded(Policy(
    max_input_chars=8000,
    banned_output=[r"\bmalware\b"],
    pii_redact=True,
    fallback="Sorry, I can't help with that.",
))

resp = g.messages.create(
    model="claude-sonnet-4-20250514", max_tokens=200,
    messages=[{"role": "user", "content": "Summarize this email ..."}])
print(resp.content[0].text)        # identical response shape to the SDK
```

## Layers

| Stage | Checks |
|-------|--------|
| Input | length cap, prompt-injection patterns, PII redaction (email/card/SSN/phone) |
| Output | empty guard, length cap, banned-content patterns |
| Fallback | any `GuardrailTriggered` or upstream exception → safe canned response |

The fallback object mimics the SDK response shape (`.content[0].text`,
`.stop_reason`, `.usage`) so existing code keeps working unchanged.

Model used in the demo: `claude-sonnet-4-20250514`.

## License

MIT
