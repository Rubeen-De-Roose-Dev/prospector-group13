# The observatory

The observatory shows how Prospector handles your design, step by step. It is a second window: click **Open the observatory** at the top of the page (Prospector has a yellow hexagon, the observatory a blue one). It follows the current design live and works the same during a run and afterwards. It only shows the current design of your own browser: a new design or "start over" replaces it.

![The observatory, with its four parts numbered](images/obs-overview.png)

The window has four parts.

## 1. The hub

![The hub](images/obs-hub.png)

Each hexagon is a part of Prospector, in its own colour:

| Node | What it is |
|---|---|
| <img src="images/icons/orchestrator.png" width="20" height="20" alt=""> Orchestrator (yellow, centre) | plain code, no model, that runs the stages in a fixed order and stores every checked result |
| <img src="images/icons/cartographer.png" width="20" height="20" alt=""> <img src="images/icons/surveyor.png" width="20" height="20" alt=""> <img src="images/icons/outfitter.png" width="20" height="20" alt=""> <img src="images/icons/assayer.png" width="20" height="20" alt=""> <img src="images/icons/inspector.png" width="20" height="20" alt=""> Cartographer (cyan), Surveyor (green), Outfitter (orange), Assayer (blue), Inspector (white) | the five agents |
| <img src="images/icons/user.png" width="20" height="20" alt=""> You (white outline, top) | the user, who approves each stage |
| <img src="images/icons/model-chat.png" width="20" height="20" alt=""> <img src="images/icons/model-embed.png" width="20" height="20" alt=""> <img src="images/icons/tool-search.png" width="20" height="20" alt=""> <img src="images/icons/tool-checks.png" width="20" height="20" alt=""> Small grey hexagons | the two models (llama3 for the answers, nomic-embed-text for the search) and the two read-only tools (`search_catalogue`, `policy_checks`); each lights up in the colour of the agent it works for |

The moving parts mean:

| What you see | What it means |
|---|---|
| A node lights up and breathes | that node acts in this step; dimmed nodes wait |
| A line draws itself from the orchestrator to an agent | the orchestrator hands a stage to that agent; every handoff goes through the orchestrator, because agents never talk to each other |
| A white pulse runs along the line to the model | the agent's request is waiting for the model; the bottom line counts the seconds |
| A dashed ring turns around a tool or model | that tool or model is working |
| Small squares fly out | results come back |
| Dots on the ring around the orchestrator | the checked items stored in the design, in the colour of the agent that proposed them |
| A check on an agent | you approved its stage |
| The ring closes into one solid yellow ring | the design is complete |
| Red | something was refused or failed, for example a tool the agent may not use, a model answer that failed the checks, a blocking policy check, or a request the server refused (a double click, a wrong order, an approval without the HIGH findings ticked). On the timeline these steps are also full height with a white top, so they do not rely on colour alone |

## 2. The player

![The player](images/obs-player.png)

Play, pause or step through the run, or drag over the timeline (one tick per step, in the colour of whoever acts). The keys are Space, Left, Right, Home and End. The sentence above the player says in words what happens in the current step.

## 3. The trace graph

![The trace graph, with the chain of one block selected](images/obs-trace.png)

It shows each stage as one row, read from left to right:

1. **Handoff:** the orchestrator gives the stage to an agent.
2. **Tool call:** the tool that ran first, if any.
3. **Model call:** one dot per attempt. A red ring means the attempt failed: code rejected the answer, or the model did not answer in time or at all. A rejected or late answer gets one retry; when the model server cannot be reached, the stage stops at once.
4. **Answer items:** the needs, blocks, findings and test marks that passed the checks.
5. **You:** your approval.

Click any dot to follow its chain back and forward. For example, a block leads back to the need it serves, to the words in the host label it was quoted from, to the search that offered it and to the model call that chose it. Escape clears the selection.

When a step fails, the error screen of the Prospector page shows a reference and a link, **See this step in the observatory**, which opens the observatory at exactly that request.

## 4. The evidence log

<img src="images/obs-log.png" width="460" alt="A stage card in the evidence log">

The current step comes first. Each stage gets a card with four parts:

- **Why:** the rule that started the stage. No model chooses the order.
- **Access:** the tools this agent may use, the tool that code ran for it, and whether the permission check allowed it. Agents never ask for a tool themselves.
- **Boundary and scope:** what went to the model (field names and counts, never the text), the one part of the design the stage may write, and the trust boundaries it crosses.
- **Identity:** the session alias and the request ID that the server set. The alias is a keyed hash of the design ID; the ID itself is never shown, because it grants access to the design.

At the plan stage the log also shows the **RAG search** (see step 4 of [WALKTHROUGH.md](WALKTHROUGH.md)), as a grid of every need against every building block:

- each cell holds the cosine score, where 1 means the same meaning;
- the block that was not offered to the Outfitter is dimmed;
- a ✓ marks the block the Outfitter chose.

Click a need to see the exact query text, each block description and a strip of the first 48 of the 768 numbers in each vector.

The header shows how many of the design's model calls are used.

> [!note]
> The observatory shows only real events from the server, and never a prompt, a raw model answer, the design ID or a key. Set `OBSERVE_ENABLED=false` to switch it off: the button disappears and `/observe` answers 404.
