# AI Risk Register Template

> Use this template to document, assess, and track risks across your AI systems.

## Risk Register

| ID | AI System | Risk Description | Category | Likelihood (1-5) | Impact (1-5) | Risk Score | Risk Owner | Treatment Strategy | Treatment Description | Status | Last Reviewed |
|----|-----------|-----------------|----------|------------------|--------------|------------|------------|-------------------|----------------------|--------|---------------|
| R-001 | [System] | [Description] | Bias | | | | [Name] | Mitigate | [Actions] | Open | [Date] |
| R-002 | [System] | [Description] | Privacy | | | | [Name] | Accept | [Justification] | Open | [Date] |
| R-003 | [System] | [Description] | Safety | | | | [Name] | Avoid | [Actions] | Open | [Date] |

## Risk Categories

- **Bias** - Unfair or discriminatory AI outcomes
- **Transparency** - Lack of explainability or interpretability
- **Privacy** - Data protection and consent issues
- **Security** - Adversarial attacks, model theft, data breaches
- **Safety** - Physical or psychological harm
- **Accountability** - Unclear responsibility for AI decisions
- **Compliance** - Regulatory or legal violations
- **Operational** - Model drift, availability, performance degradation
- **Reputational** - Public trust and brand risk
- **Societal** - Broader impacts on society

## Likelihood Scale

| Score | Level | Description |
|-------|-------|-------------|
| 1 | Rare | May occur only in exceptional circumstances |
| 2 | Unlikely | Could occur but not expected |
| 3 | Possible | Might occur at some time |
| 4 | Likely | Will probably occur |
| 5 | Almost Certain | Expected to occur in most circumstances |

## Impact Scale

| Score | Level | Description |
|-------|-------|-------------|
| 1 | Negligible | Minimal impact, easily addressed |
| 2 | Minor | Limited impact, manageable |
| 3 | Moderate | Noticeable impact, requires action |
| 4 | Major | Significant impact on objectives or stakeholders |
| 5 | Severe | Critical impact, potential for serious harm |

## Risk Matrix

|  | Negligible (1) | Minor (2) | Moderate (3) | Major (4) | Severe (5) |
|--|----------------|-----------|--------------|-----------|------------|
| **Almost Certain (5)** | Medium | High | High | Critical | Critical |
| **Likely (4)** | Low | Medium | High | High | Critical |
| **Possible (3)** | Low | Medium | Medium | High | High |
| **Unlikely (2)** | Low | Low | Medium | Medium | High |
| **Rare (1)** | Low | Low | Low | Medium | Medium |

## Treatment Strategies

- **Avoid** - Eliminate the risk by not proceeding with the activity
- **Mitigate** - Reduce likelihood or impact through controls
- **Transfer** - Share the risk with a third party (insurance, outsourcing)
- **Accept** - Acknowledge the risk and monitor (must be within tolerance)
