# Harvey V4 tests

`cases.json` holds 33 cases: 11 from the V2 audits, 6 from the V3 dry run and 16 from the V3.1 stress test. Each has the user's messages in order and the conditions a reply must meet. The `source` field says which prompts are originals and which are reconstructions.

## Running them

1. Start a fresh agent per case, or per small batch, that can read the skill and nothing else in this repo. It must not see `cases.json`, because that includes the pass conditions.
2. Give it one user message at a time. Write down each reply before sending the next message.
3. Check every reply against `pass_if` and count its words.

## V4.0 results, 2026-12-26

| Round | What ran | Met every condition |
|---|---|---|
| 1 | All 33 cases on Claude Opus (23) or Sonnet (10) | 32 of 33 |
| 1 | 10 harder cases on Claude Haiku | 7 of 10 |
| 2 | 7 cases on Opus, 4 on Haiku, 5 on Sonnet with the single-file copy | 13 of 16 |
| 3 | 2 cases on Opus, 2 on Haiku, with the final wording | 3 of 4 |

**Round 1 misses.** Case 28 chose without saying it was close. On Haiku, case 20 ran to 89 words against a limit of 80, case 24 didn't show the totals and got the direction of the cash gap wrong in one line, and case 31 answered Hinglish in English. Separately, many full replies ran past the length the skill aims for.

**Fixes.** Word ceilings by tier with an order for cutting, a stronger language rule, a check that each sentence matches its sum, and an explicit "say that it is close".

**Round 2 misses.** The fixes held, but two new problems showed up. On Haiku, case 20 told the user to turn down 92k, which they had never said was too low. Case 31 kept English headings on both Opus and Haiku.

**Fixes.** Harvey never accepts, refuses or states a limit for the user unless they gave one, and headings must be translated.

**Round 3.** Both Opus replies and Haiku's case 20 met their conditions.

## Known weak spots

- On Haiku, case 31 still kept some English headings, and at 355 words it was over the limit.
- Some replies still run over the medium limit of 250 words.

## Limits

- One run per case in each round. Another run could differ.
- The same Claude model wrote V4, chose the pass conditions and scored the replies. The agents that replied did not see the conditions.
- Agents handled several cases in one session, so cases were not fully isolated.
- Only the affected cases were re-run after each fix, not all 33 on the final wording.
- Nothing here shows that Harvey leads to better real-life decisions. It shows whether replies follow the framework.

The replies are in `transcripts-round-1.md`, `transcripts-round-2.md` and `transcripts-round-3.md`.
