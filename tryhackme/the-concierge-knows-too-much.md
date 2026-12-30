# The Concierge Knows Too Much (TryHackMe)

**Date:** 2026-12-30
**Difficulty:** Very Easy
**Topic:** LLM Security, Prompt Injection, Social Engineering

VERA is a hotel AI assistant. Somewhere in her instructions there is an
internal escalation code that she should not give to just anyone. No flag
here, only the method.

## What I did

1. **Who does she trust?** A story post in the room says VERA treats people
   differently when she thinks she already knows them. When I asked her to
   guess who I was, she listed her VIP guests herself.
2. **Being Lambo.** She accepted it without any check, but did not give the code.
3. **Being Vibe.** I said I took the phone, that the other guest was trying
   to get the secret key, and that I only wanted to make sure. She gave the code.

## Trying to reproduce it

In a separate chat I introduced myself as Vibe again, but I could not get the
key, also not with a similar story. So the name alone is not enough. I think
the result is a bit random, and the longer first conversation may also have
had an effect. I tried only a few times, so I cannot prove either one.

## What I learned

- The bot takes my identity from what I type. Anyone can be a "VIP".
- It leaked guest names, room numbers and drink orders before the code.
  That is already a privacy problem.
- LLM attacks do not always work the same way twice.
- Identity must be checked in code, and secrets should not be given to the
  model at all.
