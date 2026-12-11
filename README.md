# Social media agents for Claude Code

Three Claude Code subagents that run your Instagram and Facebook workflows and research LinkedIn leads. They prepare the work; publishing or contacting prospects requires the applicable user approval.

Looking for the Premiere Pro video editor (`/pr-agent`)? It has its own repo:
[premiere-pro-agent](https://github.com/barbavcariaso-hub/premiere-pro-agent).

| Agent | What it does |
| --- | --- |
| `instagram` | Reels, captions, carousels, stories, weekly plans, profile fixes, comments, replies, DMs, repurposing, viral research, insight audits. Sends each request to the right `ig-*` skill and runs them in order when a job needs more than one. |
| `facebook` | Page posts, group posts, Reel captions, comment and Messenger replies, weekly plans, Page bio fixes, reposting Instagram content for Facebook, and Page insights via Windsor.ai. |
| `linkedin` | Finds and qualifies ICP-fit prospects with public LinkedIn activity in the last 30 days and a working official business website; prepares a tailored connection request and three follow-up messages for approval before outreach. |

## Install

1. Install the Instagram skills the agents depend on:
   ```
   /plugin marketplace add Jakeschincariol/instagram-agent-skill
   /plugin install instagram-agent
   ```
2. Copy the agents:
   ```bash
   git clone https://github.com/barbavcariaso-hub/social-media-agents.git
   cp social-media-agents/agents/*.md ~/.claude/agents/
   ```
3. Restart Claude Code, then set up your voice file. Paste 3 of your own posts
   and say "write my voice.md from these". It's saved to
   `~/.claude/instagram/voice.md`, and the Instagram and Facebook agents read it.
4. Optional: connect Facebook Organic in Windsor.ai so the Facebook agent can
   read your Page insights.

## Usage

```
use the instagram agent to plan my week
facebook agent: turn my last reel into a Page post
linkedin agent: find 10 qualified functional medicine clinic leads in the United States
```

## Rules the agents follow

- They do not publish or send outreach until the user approves the exact content and recipients.
- The LinkedIn agent applies the user's ICP, then verifies meaningful LinkedIn activity dated within 30 days, then verifies a working official business website. It excludes candidates that fail any gate.
- The LinkedIn agent cites public evidence and separates research-qualified leads from sales-qualified opportunities.
- The LinkedIn agent drafts a connection request, then first, second, and final messages. It sends only after recipient and copy approval, checks the conversation between stages, and stops on any reply or opt-out.
- If an authorized LinkedIn sending tool is unavailable, the agent provides approved copy for the user to send and does not claim to have sent it.
- Instagram and Facebook copy goes through the `ig-human` humanizer.
- Drafts and plans are saved to `~/.claude/instagram/` and `~/.claude/facebook/`.
- The LinkedIn agent returns a source-backed lead table in chat by default.
