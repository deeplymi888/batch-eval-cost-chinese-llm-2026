# 2026 Batch Evaluation Cost Notes for Chinese LLM APIs

Notes for overseas teams that run large evaluation jobs, synthetic data checks, or LLM-as-a-judge loops and want pay-as-you-go pricing with no upfront prepayment.

> Console: [https://token.flopti.app/tokens](https://token.flopti.app/tokens)

## Discounted models

| Model | Discount vs. official list |
|---|---|
| DeepSeek V4.1 Flash | 73% off |
| GLM 5.3 / 5.4 | Up to 65% off |
| Kimi K3 | 57% off |
| Qwen4 Max | 42% off |

AI video models on the same console: HappyWan 43% off, PixVerse 37% off, Seedance 32% off.

## How to budget an eval run

1. Count input and output tokens on a small sample before the full run.
2. Put the cheapest suitable model on the bulk pass. DeepSeek V4.1 Flash is the largest listed discount.
3. Keep a stronger model only for disagreements or a final review slice.
4. Record cost per 1,000 judged items so the next run is comparable.

Public list prices used earlier for comparison, per 1M input / output tokens: DeepSeek V4.1 Flash $0.15 / $0.60 off-peak and $0.30 / $1.20 peak; Claude Sonnet 5.6 $2 / $10; Claude Opus 5.6 $4 / $20; GPT-6.3 Astra $8 / $40.

Volume onboarding: `support@flopti.app`.

China-based users buying US ChatGPT / Codex gift cards with Alipay or WeChat Pay: [https://token.flopti.app/](https://token.flopti.app/)
