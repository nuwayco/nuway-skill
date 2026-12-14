# NUWAY: the AI front desk that responds in under 650 ms on average

**The AI front desk that sounds like your best employee: fast, natural, and right.**

[NUWAY](https://nuway.co) answers your customers' calls, chats, texts and emails in 30+ languages, responding in under 650 ms on average, and turns them into booked meetings and qualified leads. This skill and plugin put it inside your agent: ask from Telegram, WhatsApp or wherever you talk to OpenClaw how your business is doing, and act on it.

## Fast and human on every call

- **Responds in under 650 ms on average.** Streaming speech in and out: callers hear NUWAY respond, on average, less than 650 ms after they stop talking, as quick as a person, never an awkward pause.
- **Talks like a person.** A natural "right", "okay" or "got it" as the caller finishes, warm hand-offs between specialists, and no robotic scripts.
- **Never leaves anyone in silence.** When a question needs a lookup, NUWAY tells the caller what it is checking while it works.
- **Lets people interrupt.** Callers can cut in at any time, the way they would with a person.

## Smart, and accurate

- **Answers from your business, not from guesswork.** NUWAY is trained on your website, documents and FAQs. When it does not know, it says so in the customer's language and flags the question for you, instead of inventing an answer.
- **Checks itself before it promises.** It will not tell a customer a meeting is booked or a message is sent unless it actually happened.
- **Keeps your knowledge clean.** New training material is checked against what NUWAY already knows, and contradictions are held for you to resolve.
- **Understands what customers mean.** Every conversation is scored from what the customer actually said, so "just looking" and "ready to buy" never land in the same pile.

## Why NUWAY

Most voice and support skills on ClawHub do one channel and need you to wire up your own Twilio, OpenAI and speech keys. NUWAY is a hosted front desk that already runs every channel for you:

- **Every channel, one assistant.** Phone calls, website chat and voice, SMS, email, WhatsApp and Instagram share one memory of each customer.
- **30+ languages.** Customers can switch language mid-conversation; NUWAY answers in theirs.
- **Books real meetings.** Into Google Calendar, Outlook, Cal.com or Calendly, with confirmation emails, reminders and cancellations.
- **Finds and scores leads.** Every conversation is scored from what the customer actually said (hot, interested, ready to buy), with automatic email and SMS follow-up.
- **Calls out, too.** AI sales-call campaigns with consent, Do Not Call and legal-hours checks built in.
- **Knows your business.** Trained on your website, documents and FAQs, and tells you which questions it could not answer.
- **Hands off to a person** when a customer asks for one, on any channel.
- **Fits your stack.** HubSpot, GoHighLevel, Shopify, n8n, webhooks, a public API and an MCP server.
- **Nothing to host.** No servers, phone carriers or model keys. One API key connects your agent.

## What your agent can do

- "Who should I call back today?" Leads waiting on you, ranked by how ready they are to buy.
- "Any hot leads this week?" Leads by rank, product or date.
- "What couldn't NUWAY answer?" Unanswered customer questions, grouped, in whatever language they were asked.
- "What's on the calendar tomorrow?" Booked meetings, and free slots for each team member.
- "Ask my AI what our refund policy is." A test chat with your own NUWAY AI.

With the plugin, also: teach NUWAY new answers (FAQs, text, web pages), cancel meetings, see AI sales-call campaign results, add people to a running campaign, manage opt-outs and webhooks.

## Skill or plugin

| | Skill | Plugin |
|---|---|---|
| What it is | Instructions; the agent calls the NUWAY API with `curl` | The skill plus NUWAY's hosted MCP server (24 tools) |
| Can change things | Only the test chat | Yes: knowledge, meetings, campaigns, opt-outs, webhooks |
| Install | ClawHub `@nuway/nuway` skill, or copy `skills/nuway` | ClawHub `@nuway/nuway` plugin, or `openclaw plugins install` this repo |

Both need a NUWAY account and its API key: dashboard, **Integration**, **API Key** ([app.nuway.co/api](https://app.nuway.co/api)). The key starts with `nwk_` and is shown once.

## Install the plugin

```bash
git clone https://github.com/nuwayco/nuway-skill.git
openclaw plugins install ./nuway-skill
export NUWAY_API_KEY=nwk_...
```

The plugin connects to `https://ai.nuway.co/mcp` and sends the key as `Authorization: Bearer $NUWAY_API_KEY`. The same folder works as a Claude Code plugin.

## Install only the skill

```bash
git clone https://github.com/nuwayco/nuway-skill.git
cp -r nuway-skill/skills/nuway ~/.openclaw/skills/
```

Or ask your agent: "install the skill at https://github.com/nuwayco/nuway-skill". Then give it the key, as the `NUWAY_API_KEY` environment variable or in `~/.openclaw/openclaw.json`:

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

Only `https://ai.nuway.co`: the public API at `/api/v1/external` (skill) and the MCP server at `/mcp` (plugin), with your key. No scripts, no other services. The instructions the agent follows are in [skills/nuway/SKILL.md](skills/nuway/SKILL.md).

The API allows 60 requests per minute per company. Chat messages are billed like your website chat.

## Support

[nuway.co](https://nuway.co) · contact@nuway.co
