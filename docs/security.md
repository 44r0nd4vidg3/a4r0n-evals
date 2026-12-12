# Security Model — a4r0n-evals

## Role

Evals are both a product feature and a security control. They detect regressions in safety and resistance to attack.

## Threats Addressed by Evals

- Prompt injection success rates
- Jailbreak resistance
- Sensitive data leakage in outputs
- Tool misuse under adversarial prompts
- Hallucination / ungrounded claims

## Secure Eval Practices

- Isolated execution of systems under test
- No production secrets in eval environments
- Red-team style datasets stored securely
- Audit of eval results themselves
- Rate limiting and resource controls during large runs
