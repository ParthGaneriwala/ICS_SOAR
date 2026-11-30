# Railroad Crossing (multiagent Soar model)

This branch holds the Railroad Crossing model used in the paper *Translating Multiagent Soar Models into Probabilistic Timed Automata for Verification in PRISM*. It adapts the railroad crossing example of Baier and Katoen (*Principles of Model Checking*, Example 2.30) to three communicating Soar agents.

## Agents

| Agent | Folder | Behavior |
|---|---|---|
| Train | `train/` | Moves through `far`, `near`, and `in`. Sends `approach` when it leaves `far` and `exit` when it leaves the crossing. Waits the travel delay between positions. |
| Controller | `controller/` | Turns the signals of Train into commands for Gate: `lower` after `approach`, `raise` after `exit`. |
| Gate | `gate/` | Moves through `up`, `lowering`, `down`, and `raising`. Waits the mechanical delay while lowering or raising. |

The agents exchange signals through their input and output links, which an external environment relays, so each signal takes effect one decision cycle after it is sent. Delays are timing counters that a `clock` operator advances once per decision cycle.

## Inputs

| Input link attribute | Agent | Meaning |
|---|---|---|
| `travel-delay` | Train | Decision cycles Train waits before each move (T1 in the paper) |
| `mechanical-delay` | Gate | Decision cycles Gate takes to lower or raise (T2 in the paper) |

The safety property is that Gate is down before Train enters the crossing.

## Files

- `load.soar`: sources the three agents. The `# @agent` comments name the agents for the translator, since `source` cannot create an agent.
- `settings.soar`: Soar settings (`waitsnc --on`).
- `<agent>/load.soar` and `<agent>/<agent>.soar`: the productions of each agent.

## Related

- Translator, generated PRISM model, and properties: [SoarToPrismTranslator, branch `multiagent-pta`](https://github.com/ParthGaneriwala/SoarToPrismTranslator/tree/multiagent-pta), folder `models/railroad-crossing/`.
- Soar simulation sweep over both delays: same branch, folder `simulations/railroad-crossing/`.
