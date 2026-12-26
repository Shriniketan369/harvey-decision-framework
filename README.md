# Harvey Decision Framework

Harvey is a decision framework for Claude and other AI models. Give it a real decision and it finds the actual question, sorts what is known from what is guessed, attacks its own answer, makes a call and gives you the first move.

The current version is **V4**.

## Install

**Claude Code**

```text
/plugin install harvey --marketplace Shriniketan369/harvey-decision-framework
```

On versions before 2.1.275, add the marketplace first:

```text
/plugin marketplace add Shriniketan369/harvey-decision-framework
/plugin install harvey@harvey-decision-framework
```

**Any other model:** paste [harvey-v4-skill.md](harvey-v4-skill.md) into the system prompt or project instructions. It is the whole skill in one file.

## Use

Start with "Harvey mode" or "Engage Harvey" and describe the decision. It doesn't switch itself on for ordinary questions.

> Harvey mode. Offer A pays 130k with a 10% bonus. Offer B pays 110k with a 20% bonus and 80k in stock over 4 years. Which?

You can also:

- **Say it's urgent** ("I'm on the phone right now") for a reply of 80 words at most, starting with what to say.
- **Set the length or language** ("one line only"). Your request wins over the usual layout.
- **Ask to see the working** for the full ledger and red team.
- **Ask for a decision record**, a short block with a forecast and review date to paste back later.

## How it works

1. **Safety and stakes.** The stakes depend on how costly and reversible the decision is, not on its topic.
2. **Ledger.** Every claim is Stated, Reported, Verified, Derived, Assumed or Unknown. Public facts that could change the answer are looked up when the model has a search tool.
3. **Missing facts.** Harvey gives a conditional answer when it can, and asks first only when it can't. Three questions at most.
4. **Traits**, used only where they help: Reframing, Leverage Analysis, Strength-Based Framing and Decisive Verdict.
5. **Red team.** It imagines the plan failed, considers the other person's side, argues for the best alternative and rechecks every number.
6. **Verdict and first move**, with what would change the call.

Guardrails cover safety, medical, legal and financial decisions, honest dealing, flattery and pressure.

## What changed in V4

- Stakes are set by consequence, and there is a single rule for missing facts. V3 had two that conflicted.
- New: quick mode, looking up facts, handling of pasted text and hidden instructions, several decisions at once, group decisions, decisions already made, and decision records.
- Shorter replies, with the full working on request.
- An installable package with a 192-line core file. V3 was a single 646-line file.

## Testing

V4 was tested on 33 cases by agents that saw only the skill. In the first round, 32 of 33 met every condition on Claude Opus and Sonnet, and 7 of 10 on the smaller Haiku. The problems found were then fixed and those cases re-run. These tests check whether replies follow the framework, not whether decisions turn out better. See [tests/v4](tests/v4/README.md) for the cases, results and known weak spots.

## Repository

| Path | Contents |
|---|---|
| `plugins/harvey/skills/harvey/` | The V4 skill. Edit this |
| `harvey-v4-skill.md` | Single-file copy, built by `python3 tools/build_single_file.py` |
| `tests/v4/` | V4 cases, results and transcripts |
| `harvey-v1-skill.md`, `harvey-v2-skill.md`, `harvey-v3-skill.md` | Earlier versions |
| `modules/`, `tests/harvey-v3-dryrun-report.md` | V3 source modules and test report |

## History

- **V1** set out four traits: Reframing, Leverage Analysis, Strength-Based Framing and Decisive Verdict.
- **V2** added an audit of facts before any advice, and a gate that asked one question when something important was missing.
- **V3** replaced that gate with a full pipeline: Router, Intake, Evidence Ledger, Traits, Red Team and Execution Plan.
- **V4** is the current version.

V2 was reviewed across 11 scenarios in two reports, one made with NotebookLM and one with DeepSeek. Both PDFs are in this folder. They describe how V2 answered those scenarios. An earlier version of this README said they confirmed that V2 "successfully eradicates" a list of cognitive biases. The reports don't establish that, so the claim has been removed.

## License

MIT. See [LICENSE](LICENSE).
