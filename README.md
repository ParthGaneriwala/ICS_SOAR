# Attention at a Security Checkpoint (multiagent Soar model)

This branch holds the Attention model used in the paper *Translating Multiagent Soar Models into Probabilistic Timed Automata for Verification in PRISM*. It implements the Attention task of Amundson et al. (DASC 2025) as three communicating Soar agents: an operator inspects the people approaching a checkpoint one at a time to find an attacker before a deadline, optionally guided by a bounding box from an automatic target recognition system.

## Agents

| Agent | Folder | Behavior |
|---|---|---|
| Environment | `environment/` | Starts the trial and sends `transition-mission` to the other agents. |
| Scenario | `scenario/` | Chooses the attacker among the twenty people. With a box, the boxed person is the attacker with probability `box-accuracy` and every other person shares the rest; without a box, the choice is uniform. The choice uses numeric-indifferent preferences, which Soar resolves with its softmax policy. |
| Mission | `mission/` | Inspects people in order. Each inspection takes the inspection time; the trial ends when the attacker is tagged (`Tagged`), the deadline passes (`Deadline`), or everyone has been inspected without a tag (`Not-Tagged`, `Complete`). |

The inspection time and the deadline are timing counters that a `tick` operator advances once per decision cycle.

## Inputs

| Input link attribute | Agent | Meaning |
|---|---|---|
| `scenario.inspection-time` | Mission | Decision cycles per inspection (I in the paper) |
| `scenario.deadline` | Mission | Deadline in decision cycles (D in the paper) |
| `scenario.use-box` | Scenario, Mission | 1 if the bounding box cue is shown, 0 otherwise |
| `scenario.box-accuracy` | Scenario | Probability that the boxed person is the attacker |

## Files

- `load.soar`: sources the three agents. The `# @agent` comments name the agents for the translator, since `source` cannot create an agent.
- `settings.soar`: Soar settings, including the softmax selection policy (`decide indifferent-selection --softmax`).
- `<agent>/load.soar`, `<agent>/<agent>-propose.soar`, and `<agent>/operators/<agent>-apply.soar`: the propose and apply productions of each agent.

## Related

- Translator, generated PRISM model, and properties: [SoarToPrismTranslator, branch `multiagent-pta`](https://github.com/ParthGaneriwala/SoarToPrismTranslator/tree/multiagent-pta), folder `models/attention/`.
- Soar Monte Carlo simulation of the tagging probability: same branch, folder `simulations/attention/`, or [ICS_MATRICS, branch `Attention_external`](https://github.com/ParthGaneriwala/ICS_MATRICS/tree/Attention_external).
