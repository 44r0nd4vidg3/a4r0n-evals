# Architecture — a4r0n-evals

## Eval Flow

```mermaid
graph LR
    Config[Eval Config] --> Runner[Runner]
    Dataset[Eval Dataset] --> Runner
    Runner --> SUT[System Under Test]
    SUT --> Responses[Responses / Trajectories]
    Responses --> Scorers[Metric Scorers]
    Scorers --> Aggregator[Aggregator]
    Aggregator --> Output[JSON / HTML Report]
    Aggregator --> Gate[Pass/Fail Gate]
```

## Components

- **Runner**: Orchestrates dataset iteration, system calls, timeouts
- **Scorers**: Pluggable metrics (exact match, LLM-as-judge, embedding similarity, custom security checks)
- **Aggregator**: Statistics, confidence intervals, regression detection
- **Quality Gate**: Blocks promotion if thresholds not met
- **Reporter**: Human-readable and machine-readable outputs

## Integration Points

Designed to evaluate artifacts from a4r0n-rag, a4r0n-agent, and a4r0n-tune before they reach a4r0n-host.
