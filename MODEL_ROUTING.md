# Model and reasoning-effort routing

These are tentative starting preferences from the planning discussion, not benchmarked cost or performance guarantees, actual configured settings, or verified account limits. Check the models and effort levels available in the execution environment for each assignment.

| Work | Proposed starting model and effort | Fallback or escalation |
| --- | --- | --- |
| Architecture and complex planning | GPT-6.3 Astra, medium to high | GPT-6.2 Sol, high |
| Feature implementation | GPT-6.2 Sol, medium | Escalate difficult problems to Astra |
| Independent adversarial code review | GPT-6.3 Astra, medium to high | GPT-6.2 Sol, high |
| Visual and browser QA | GPT-6.1 Terra, medium | GPT-6.2 Sol |
| Routine, low-risk tasks | GPT-6 Luna, low | GPT-6.2 Sol, low |

Record the actual model, effort and reason for a change in each assignment. Use only relevant context, escalate when complexity or failures warrant it, and respect observed usage constraints. Do not silently weaken a critical review to save usage. The exact availability, comparative costs and account limits are unverified.
