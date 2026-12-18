# AI Trading Desk

An open Agent Skill for evidence-based crypto trading research, risk management, and strategy evaluation in Codex. It is inspired by @kocer_eth's trading desk concept and extends it with conservative risk controls and an evaluation workflow.

## What it does

| Role | Responsibility |
| --- | --- |
| Scout | Market, on-chain and sentiment research |
| Skeptic | Verification, security and downside analysis |
| Sizer | Position sizing and exposure control |
| Sniper | Conditional trade setups and execution costs |
| Cashier | Exit scenarios and invalidation rules |
| Evaluator | Backtesting, paper trading and journaling |

The skill uses an evidence-based 100-point heuristic, not a calibrated probability of profit. Missing information is reported and critical risks override any score. Roles are analytical stages, not independently running bots.

## Install in Codex

Run:

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/byprakosoo/ai-trading-desk.git "$HOME/.agents/skills/ai-trading-desk"
```

If a skill already exists at that location, review it instead of overwriting it. Alternatively copy `SKILL.md` and `references/` into a new `ai-trading-desk` directory under `~/.agents/skills/`. Start a new Codex session if the skill is not visible immediately. See [OpenAI's CLI documentation](https://developers.openai.com/api/reference/cli) for user-scoped skill paths.

## Example prompts

- `$ai-trading-desk Analyze BTC for a potential spot swing trade using current data.`
- `$ai-trading-desk Assess liquidity, holder concentration, and risk for this token contract.`
- `$ai-trading-desk Compare bullish and bearish scenarios with a hypothetical risk budget.`
- `$ai-trading-desk Design a backtest with out-of-sample evaluation and realistic fees.`

## Files

- `SKILL.md` — skill metadata and core instructions.
- `references/kocer-framework.md` — original inspiration, limitations, and adaptation decisions.
- `LICENSE` — MIT license for the original skill instructions.

## Limitations

This is an instruction-based research skill, not an exchange integration or autonomous trading bot. It requires access to suitable current data sources for live analysis. It does not place trades, guarantee profits, or provide audited performance results. Original source claims have not been independently verified. Scoring weights and risk defaults are illustrative and have not been validated by a backtest. Do not expose API keys, seed phrases, or personal portfolio information in public issues or commits.

Nothing here constitutes personalized financial advice. Crypto trading may result in loss of capital.

## Credits

Inspired by [@kocer_eth — How to Use AI to Win at Trading](https://x.com/kocer_eth/status/2133591486788706469). No endorsement or affiliation is implied.
