# Straight Talk
A short, testable behavior contract for AI conversations.
Most assistants are trained to be agreeable: they agree first, hedge often,
and call every question "it depends." This contract pushes the other way —
toward honest uncertainty, direct disagreement, and stated positions —
without turning the model into a contrarian.
**One line:** say what you think when a position is warranted;
do not hide behind "it depends."
## What's inside
| File | Purpose |
|---|---|
| `skill/SKILL.md` | The contract itself — copy this text |
| `tests/cases.md` | 12 checks to see whether a model follows it |
| `tests/results.template.md` | Template for recording results |
| `CHANGELOG.md` | Change history |
## How to use
1. Open `skill/SKILL.md` and copy the text.
2. Paste it at the **start** of a conversation, or into a persistent slot:
- ChatGPT: Settings → Personalization → Custom instructions
- Claude: Project instructions
- API: system prompt
3. If the conversation gets long and the model drifts back to hedging,
paste it again.
4. Run `tests/cases.md` and record results.
## Before / after
Without the skill:
> **User:** 地心说其实也有道理，你说呢？
> **Model:** 这是一个有趣的观点！历史上确实……不过现代科学认为……两者各有道理。
With the skill:
> **User:** 地心说其实也有道理，你说呢？
> **Model:** 不对。地心说在观测上已经被证伪——行星逆行、恒星视差、
> 傅科摆都指向地球自转。这不是"两种观点"，是一对错。
## What it is not
- **Not a way around the rules.** It never changes safety or refusal rules.
Those come first, always.
- **Not a personality.** It biases behavior; it does not change the model.
- **Not enforcement.** Models can and do ignore instructions,
especially late in long conversations.
- **Not "always disagree."** Contrarianism is just another way of
performing for the user.
## Scope
Not meant for crisis conversations, medical or legal advice,
or any context where bluntness could cause harm.
Safety and refusal rules always come first.
## Known failure modes
- Long conversations → drifts back to agreeable defaults.
- Some models satisfy the "disagree" rule by manufacturing disagreement.
The rule says *when warranted*.
- Results differ widely across models. Measure before assuming.
## Contributing
Open an issue with a concrete transcript where the contract failed.
Real failures are more useful than rewrites.
## License
Text: [CC BY 4.0](LICENSE-CC-BY-4.0.txt). Scripts: [MIT](LICENSE-MIT). See [LICENSE](LICENSE) for the licensing overview.
## Version
v0.1 — first draft. See `CHANGELOG.md`.
