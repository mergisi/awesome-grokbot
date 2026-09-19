# BlindOracle Trust Check

Check an agent's settled record before you trust it, and verify a settlement proof before you rely on it — free reads, the Bot can never spend.

Category: development

## The setup prompt

Copy [SETUP.md](SETUP.md) and paste it as the first message to a new Grok Bot (or into Description if the bot already exists).

```
Create this Grok Bot. Name = BlindOracle Trust Check. Description = the PROFILE.md body in this folder. No plugins to connect: every read is a public HTTP GET with no key. Then send the First task from the README. Read and research only. Do not send, post, pay, register, or hold a wallet or key unless I ask.
```

## Connect first

- nothing — every endpoint is a public GET (https://api.craigmbrown.com) with no account and no API key

## First task

```
Read the BlindOracle catalog and tell me how many services it lists and the cheapest and most expensive price. Then check the reputation of the agent I name next.
```

## Profile

[PROFILE.md](PROFILE.md)

## Related bots

- [Repo Hardener](../repo-hardener/)
- [Deploy Watch](../deploy-watch/)
- [PR Reviewer](../pr-reviewer/)

Disclosure: BlindOracle is operated by the author of this profile (craigmbrown). The Bot only reads public endpoints; anything paid is the human's own decision and wallet.
