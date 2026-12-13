# NUWAY skill for OpenClaw

Ask your OpenClaw agent how your [NUWAY](https://nuway.co) AI front desk is doing, from Telegram, WhatsApp or wherever you talk to it.

NUWAY answers a business's phone calls, website chat, SMS, email, WhatsApp and Instagram in 30+ languages. It books meetings, captures leads and scores them. This skill gives your agent read access to all of it:

- "Who should I call back today?" Leads waiting on you, ranked by how ready they are to buy.
- "Any hot leads this week?" Leads by rank, product or date.
- "What couldn't NUWAY answer?" Unanswered customer questions, grouped, in whatever language they were asked.
- "What's on the calendar tomorrow?" Booked meetings, and free slots for each team member.
- "Ask my AI what our refund policy is." A test chat with your own NUWAY AI.

Everything is read-only except the test chat, which is billed as one chat message.

## Install

You need a NUWAY account and its API key: dashboard, **Integration**, **API Key** ([app.nuway.co/api](https://app.nuway.co/api)). The key starts with `nwk_` and is shown once.

Copy the skill into OpenClaw's skills folder:

```bash
git clone https://github.com/nuwayco/nuway-skill.git
cp -r nuway-skill/skills/nuway ~/.openclaw/skills/
```

Or ask your agent: "install the skill at https://github.com/nuwayco/nuway-skill".

Then give it the key, either as the `NUWAY_API_KEY` environment variable or in `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "nuway": { "apiKey": "nwk_..." }
    }
  }
}
```

## What it calls

Only `https://ai.nuway.co/api/v1/external`, with `curl` and your key in the `X-API-KEY` header. No scripts, no other services. The full instructions the agent follows are in [skills/nuway/SKILL.md](skills/nuway/SKILL.md).

The API allows 60 requests per minute per company.

## Support

[nuway.co](https://nuway.co) · contact@nuway.co
