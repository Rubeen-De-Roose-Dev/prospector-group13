![Prospector: prospect a network before you build it](docs/images/banner.png)

Prospector turns a network design (a Mermaid flowchart in our convention, or plain language) into Ansible playbooks for a test environment. Five agents work in a fixed order: the Cartographer (plain language to Mermaid), the Surveyor (specification), the Outfitter (building blocks, with RAG), the Assayer (security review) and the Inspector (tests). The model only chooses; code checks every answer and writes every file.

![How Prospector works: you send a design; the orchestrator, plain code, hands each stage to its agent, runs the read-only tools and checks every answer from the model; you approve each stage; the result is a set of Ansible files](docs/images/pipeline.png)

> [!warning]
> For test environments only. The output is generated with the help of a language model and must be reviewed before use.

Group 13, Cybersecurity in AI, Howest: Rubeen De Roose, Matheus Costa, Guillaume Haerens.

The image: [rubeendero/prospector_group13 on Docker Hub](https://hub.docker.com/r/rubeendero/prospector_group13). It is made for the pentest of the course on 17 December 2026, 10:30 to 15:00, see [The pentest window](#the-pentest-window).

## Contents

1. [What you need](#what-you-need)
2. [Quick start](#quick-start)
3. [How to use it](#how-to-use-it)
4. [Follow the example](#follow-the-example)
5. [The observatory](#the-observatory)
6. [The Mermaid convention](#the-mermaid-convention)
7. [What Prospector builds with Ansible](#what-prospector-builds-with-ansible)
8. [Settings](#settings)
9. [When something does not work](#when-something-does-not-work)
10. [The pentest window](#the-pentest-window)
11. [Use of AI tools](#use-of-ai-tools)
12. [Acknowledgements](#acknowledgements)

## What you need

- Docker, about 15 GB of free disk space and about 7 GB of free memory for the models
- Internet access when the container starts
- Optional: an NVIDIA graphics card. On our laptop a complete design took about 20 seconds of model time, and about 75 seconds on the processor

This image holds only the web application. The models run in a separate Ollama container, and Prospector needs two of them: `llama3` writes the answers and `nomic-embed-text` does the catalogue search.

## Quick start

On Windows, run the commands in PowerShell. You can do steps 1 to 4 the day before.

1. Make the network. Skip this if `ollama-net` already exists.

   ```
   docker network create ollama-net
   ```

2. Start Ollama. Skip this if a container called `ollama` already runs on `ollama-net`. Choose one. To change your choice later, first run `docker rm -f ollama`; the models stay.

   On the processor, works on every computer:

   ```
   docker run -d --name ollama --network ollama-net -v ollama:/root/.ollama ollama/ollama
   ```

   On an NVIDIA graphics card:

   ```
   docker run -d --name ollama --gpus all --network ollama-net -v ollama:/root/.ollama ollama/ollama
   ```

3. Download the two models once (about 5 GB).

   ```
   docker exec ollama ollama pull llama3
   docker exec ollama ollama pull nomic-embed-text
   ```

4. Make a file called `.env`. Copy [.env.example](.env.example), or use these lines:

   ```
   LLM_URL=http://ollama:11434/api/chat
   LLM_MODEL=llama3
   EMBED_MODEL=nomic-embed-text
   ```

   In PowerShell, this command makes the file for you:

   ```
   "LLM_URL=http://ollama:11434/api/chat","LLM_MODEL=llama3","EMBED_MODEL=nomic-embed-text" | Set-Content .env -Encoding ascii
   ```

5. Start Prospector from the folder of that file.

   ```
   docker run -d --name prospector_group13 --network ollama-net -p 127.0.0.1:8000:8000 --env-file .env --cap-drop ALL --security-opt no-new-privileges --memory 512m --pids-limit 100 rubeendero/prospector_group13
   ```

6. Open http://127.0.0.1:8000/health. It says `ready` when the models are loaded, which can take a few minutes the first time. Until then it says what it is waiting for. If the page does not open at all, see [When something does not work](#when-something-does-not-work).
7. Open http://127.0.0.1:8000. An example design is already in the text box. There is no login.

To see the security log: `docker logs prospector_group13`. To stop: `docker rm -f prospector_group13`.

## How to use it

1. **Send the design.** Paste a Mermaid design, or describe the network in plain language, and press **Prospect it**. Plain language first goes to the Cartographer; check its draft, change it if needed, and use it.
2. **Choose the control node:** the machine that will run Ansible. It is one of the drawn hosts, or one machine outside the design with a private address. For the example, choose admin01.
3. **Approve each stage:** the needs (Surveyor), the building blocks (Outfitter), the security review (Assayer) and the tests (Inspector). In the review, tick every HIGH finding as read before you can approve. Not happy with a result? Press **Try again**.
4. **Download `prospector-ansible.zip`.** Its `README.txt` explains how to run the files from the control node.

The design stays in memory until "start over" or 30 minutes without use.

## Follow the example

The steps below follow one complete run of the example design that is already in the text box. Each step shows the Prospector page, and where it helps, the same moment in the observatory. The screenshots come from a real run on llama3. Before you start, open the observatory (the blue button at the top) and put both windows next to each other.

### <img src="docs/images/icons/user.png" width="22" height="22" alt=""> 1. Send the design

The page opens with an example containing an Nginx web server in the DMZ and a Postgres database server and an admin jump host and NTP server on the LAN. Press **Prospect it**. Code parses the Mermaid; no model sees it yet.

![The Prospector page with the example design](docs/images/walk-1-describe.png)

### <img src="docs/images/icons/user.png" width="22" height="22" alt=""> 2. Choose the control node

Prospector shows the design as code read it: 3 hosts, 2 networks and 5 connections. Choose **admin01** as the machine that will run Ansible, and press **Start the crew**.

![The design as read, with the control node](docs/images/walk-2-control-node.png)

### <img src="docs/images/icons/surveyor.png" width="22" height="22" alt=""> 3. The Surveyor: what each host needs

While a stage runs, the crew panel shows the agent at work and the seconds that pass.

<img src="docs/images/walk-3-working.png" width="640" alt="The Surveyor at work">

The Surveyor quotes each need from that host's own label, and code checks every word. Approve the needs.

![What each host needs](docs/images/walk-4-needs.png)

**In the observatory:** the orchestrator has handed the stage to the Surveyor, and the Surveyor's request is on its way to llama3 (the line with the white pulse).

![The observatory while the Surveyor asks llama3](docs/images/walk-obs-needs.png)

### <img src="docs/images/icons/outfitter.png" width="22" height="22" alt=""> 4. The Outfitter: the building blocks

Code first searches the reviewed catalogue for each need (the RAG search). The Outfitter chooses only among the blocks the search offered, and code adds `base` and `firewall` to every host. Approve the plan.

![The building blocks](docs/images/walk-5-blocks.png)

**In the observatory:** the evidence log shows the search as a grid, with every need scored against every block. In each row the highest score belongs to the matching block. The dimmed cell is the block the search did not offer, and ✓ marks the block the Outfitter chose.

<img src="docs/images/walk-obs-blocks-rag.png" width="460" alt="The RAG search in the evidence log">

### <img src="docs/images/icons/assayer.png" width="22" height="22" alt=""> 5. The Assayer: the security review

Code runs the policy checks first; a failed blocking check would stop the design here, before any model is asked. The Assayer then explains what the checks mean for this design.

> [!important]
> Tick every HIGH finding as read: until you do, Approve stays off, and the server refuses the approval as well.

![The security review](docs/images/walk-6-review.png)

**In the observatory:** the permission check allowed `policy_checks` for the Assayer, the orchestrator ran it, and 17 results came back.

![The observatory while policy_checks returns](docs/images/walk-obs-review.png)

### <img src="docs/images/icons/inspector.png" width="22" height="22" alt=""> 6. The Inspector: the tests

Code writes every test: here 3 connections that must work and 7 that must be refused. The Inspector only marks the paths an attacker would try first. Approve the tests.

![The tests](docs/images/walk-7-tests.png)

### <img src="docs/images/icons/user.png" width="22" height="22" alt=""> 7. Download the files

Every stage is approved. Download `prospector-ansible.zip` and read the `README.txt` inside it first.

![The files are ready](docs/images/walk-8-download.png)

**In the observatory:** every agent whose stage you approved has a check, and the ring around the orchestrator closes into one solid ring: the design is complete.

![The observatory at the end of the run](docs/images/walk-obs-complete.png)

## The observatory

The observatory shows how Prospector handles your design, step by step. It is a second window: click **Open the observatory** at the top of the page (Prospector has a yellow hexagon, the observatory a blue one). It follows the current design live and works the same during a run and afterwards. It only shows the current design of your own browser: a new design or "start over" replaces it.

![The observatory, with its four parts numbered](docs/images/obs-overview.png)

The window has four parts.

### 1. The hub

![The hub](docs/images/obs-hub.png)

Each hexagon is a part of Prospector, in its own colour:

| Node | What it is |
|---|---|
| <img src="docs/images/icons/orchestrator.png" width="20" height="20" alt=""> Orchestrator (yellow, centre) | plain code, no model, that runs the stages in a fixed order and stores every checked result |
| <img src="docs/images/icons/cartographer.png" width="20" height="20" alt=""> <img src="docs/images/icons/surveyor.png" width="20" height="20" alt=""> <img src="docs/images/icons/outfitter.png" width="20" height="20" alt=""> <img src="docs/images/icons/assayer.png" width="20" height="20" alt=""> <img src="docs/images/icons/inspector.png" width="20" height="20" alt=""> Cartographer (cyan), Surveyor (green), Outfitter (orange), Assayer (blue), Inspector (white) | the five agents |
| <img src="docs/images/icons/user.png" width="20" height="20" alt=""> You (white outline, top) | the user, who approves each stage |
| <img src="docs/images/icons/model-chat.png" width="20" height="20" alt=""> <img src="docs/images/icons/model-embed.png" width="20" height="20" alt=""> <img src="docs/images/icons/tool-search.png" width="20" height="20" alt=""> <img src="docs/images/icons/tool-checks.png" width="20" height="20" alt=""> Small grey hexagons | the two models (llama3 for the answers, nomic-embed-text for the search) and the two read-only tools (`search_catalogue`, `policy_checks`); each lights up in the colour of the agent it works for |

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

### 2. The player

![The player](docs/images/obs-player.png)

Play, pause or step through the run, or drag over the timeline (one tick per step, in the colour of whoever acts). The keys are Space, Left, Right, Home and End. The sentence above the player says in words what happens in the current step.

### 3. The trace graph

![The trace graph, with the chain of one block selected](docs/images/obs-trace.png)

It shows each stage as one row, read from left to right:

1. **Handoff:** the orchestrator gives the stage to an agent.
2. **Tool call:** the tool that ran first, if any.
3. **Model call:** one dot per attempt. A red ring means the attempt failed: code rejected the answer, or the model did not answer in time or at all. A rejected or late answer gets one retry; when the model server cannot be reached, the stage stops at once.
4. **Answer items:** the needs, blocks, findings and test marks that passed the checks.
5. **You:** your approval.

Click any dot to follow its chain back and forward. For example, a block leads back to the need it serves, to the words in the host label it was quoted from, to the search that offered it and to the model call that chose it. Escape clears the selection.

When a step fails, the error screen of the Prospector page shows a reference and a link, **See this step in the observatory**, which opens the observatory at exactly that request.

### 4. The evidence log

<img src="docs/images/obs-log.png" width="460" alt="A stage card in the evidence log">

The current step comes first. Each stage gets a card with four parts:

- **Why:** the rule that started the stage. No model chooses the order.
- **Access:** the tools this agent may use, the tool that code ran for it, and whether the permission check allowed it. Agents never ask for a tool themselves.
- **Boundary and scope:** what went to the model (field names and counts, never the text), the one part of the design the stage may write, and the trust boundaries it crosses.
- **Identity:** the session alias and the request ID that the server set. The alias is a keyed hash of the design ID; the ID itself is never shown, because it grants access to the design.

At the plan stage the log also shows the **RAG search** (see step 4 of the example above), as a grid of every need against every building block:

- each cell holds the cosine score, where 1 means the same meaning;
- the block that was not offered to the Outfitter is dimmed;
- a ✓ marks the block the Outfitter chose.

Click a need to see the exact query text, each block description and a strip of the first 48 of the 768 numbers in each vector.

The header shows how many of the design's model calls are used.

> [!note]
> The observatory shows only real events from the server, and never a prompt, a raw model answer, the design ID or a key. Set `OBSERVE_ENABLED=false` to switch it off: the button disappears and `/observe` answers 404.

## The Mermaid convention

```
flowchart LR
  subgraph dmz [DMZ 10.0.10.0/24]
    web01[web01 10.0.10.10 nginx web server]
  end
  subgraph lan [LAN 10.0.20.0/24]
    db01[(db01 10.0.20.10 postgres database)]
  end
  web01 -- postgres --> db01
```

- A network is `subgraph <id> [<Name> <network address>/<prefix>]`, closed with `end`. Networks may not nest or overlap, and must be private.
- A host is `<name>[<name> <address> <what it runs>]`, inside its network. The node ID and the host name must be the same: lowercase letters and digits only. `[( ... )]` draws a database. The description may hold letters, digits, spaces and `, . -` only.
- A connection is `<a> -- <service> --> <b>`: a may reach b on that service. The services are ssh, http, https, ntp and postgres; any other port is written `tcp/8080` or `udp/514`. One service and one direction per line.
- `%%` starts a comment. At most 10 hosts, 4 networks, 40 connections, 80 lines and 4000 characters.
- Every address must lie in a private range: `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`. Host names may not be `all`, `ungrouped`, `localhost` or the name of a building block.

A rejected design is answered with the line number and a short code for each problem, never with the rejected text.

## What Prospector builds with Ansible

Ansible is a tool that sets up machines over SSH, from files that describe the result. Prospector writes those files for you, for machines with Debian 13.

It has six building blocks. Four of them you ask for, by writing what a host does in its label. The other two are always added, because every host needs them.

### The blocks you ask for

| Block | Write this in the label | What you get |
|---|---|---|
| **Web server** (`web_server`) | `nginx web server` | nginx is installed, runs, and starts again after a reboot. Only the hosts you drew with an `http` connection can open its pages. |
| **Database** (`database`) | `postgres database` | PostgreSQL is installed and listens on the host's own address. It accepts connections only from the hosts you drew as its clients. |
| **Jump host** (`jump_host`) | `jump host` | The single entry point for the administrator. From this host you reach the other hosts over SSH, for the connections you drew. |
| **Time server** (`time`) | `ntp time server` | chrony gives the time to the hosts you drew with an `ntp` connection, and those hosts follow it. All clocks then agree, which matters when you compare logs. |

One host can have more than one block. In the example, `admin01` is a jump host and a time server.

### The blocks every host gets

| Block | What you get |
|---|---|
| **Base** (`base`) | An SSH server, a test account without admin rights that logs in with a key only, and the names of all hosts in `/etc/hosts`, so the hosts can find each other by name. |
| **Firewall** (`firewall`) | `ufw` refuses all incoming traffic, and then allows only the connections you drew, plus SSH from the control node. |

The model cannot leave out these two: code adds them, and code blocks a plan without them.

**Use only these services in your design.** There is no block yet for others, such as DNS, DHCP or mail, and the model may then choose a block that does not fit. So read the blocks of each host before you approve the plan.

### The files you download

| File | What it is for |
|---|---|
| `README.txt` | How to run the files |
| `inventory.yml` | The hosts, their addresses, and what each one may reach |
| `site.yml` | Builds the network. Needs an account with admin rights |
| `tests.yml` | Checks the result, without admin rights: the services run, every drawn TCP connection works, and every TCP path you did not draw is closed |
| `roles/` | The tasks of each building block |

### How to run them

On the control node, in the folder `prospector` of the zip. Read the files first.

1. Make a key for the test account:

   ```
   ssh-keygen -t ed25519 -f ~/.ssh/prospector_tester
   ```

2. Build the network:

   ```
   ansible-playbook -i inventory.yml site.yml -u <your admin user> --ask-become-pass -e prospector_tester_key_file=~/.ssh/prospector_tester.pub
   ```

3. Check it:

   ```
   ansible-playbook -i inventory.yml tests.yml --private-key ~/.ssh/prospector_tester
   ```

## Settings

Change these in `.env`, then remove the container and start it again. You do not have to build anything.

| Setting | What it does |
|---|---|
| `LLM_URL` | The address of the model server. Works with and without `/api/chat` at the end. |
| `LLM_MODEL` | The chat model. We built and tested Prospector with `llama3`. |
| `EMBED_MODEL` | The model for the catalogue search. |
| `CALL_TIMEOUT_SECONDS` | How long one model call may take (default 60). Raise it on a slow processor. |
| `OBSERVE_ENABLED` | `false` switches the observatory off. |

**Ollama outside Docker**, for example with a graphics card of another brand: pull both models there and set `LLM_URL=http://host.docker.internal:11434/api/chat`. On Linux, also add `--add-host=host.docker.internal:host-gateway` to the `docker run` command of Prospector.

## When something does not work

| What you see | What to do |
|---|---|
| `/health` says `model not pulled: <name>` | Run `docker exec ollama ollama pull <name>`, then `docker restart prospector_group13` |
| `/health` says `model server not reachable` | Check `LLM_URL`, and that Ollama runs on `ollama-net` |
| Port 8000 is already in use | Use another first number, for example `-p 127.0.0.1:9000:8000`, and use port 9000 in both addresses |
| The model is slow | During a design, `docker exec ollama ollama ps` shows if it runs on the CPU or the GPU |
| The page does not open | Run `docker logs prospector_group13`. If it says that the source code is deleted, the pentest window is closed or the container has no internet |
| The name `prospector_group13` is already in use | Run `docker rm -f prospector_group13`, then start it again |

## The pentest window

This image is made for the pentest of the course. When the container starts, it first asks a website for the current date and time, three times at most. It does not use the clock of your computer.

- **During the pentest** (17 December 2026, 10:30 to 15:00) **or the oral exams** (19 to 22 January 2027): Prospector starts.
- **At any other time, or without internet:** the container deletes its own source code and stops.

The image stays complete. To try again when the window is open, run `docker rm -f prospector_group13` and repeat step 5 of the quick start. A restart asks the address again too.

What you may test is in the contract of the course.

**Never mount a folder of your own on `/app/src`:** when the window is closed, everything in that folder is deleted.

## Use of AI tools

AI tools were used in the making of this project.

## Acknowledgements

The observatory lets everyone who works with Prospector see what it does at each step. Users can follow what happens to their design and why: which agent works, what it may use, what went to the model and what code accepted. Pentesters and reviewers can see each trust boundary, permission decision and model call in the order they happen, and test the application against that picture. Everything it shows comes from real events on the server. Its look follows the trace viewer of our Council of Achrona hackathon project.

The animations use [Motion](https://motion.dev) (MIT licence, a local copy in `static/vendor/`), and code text uses IBM Plex Mono (SIL Open Font Licence). The agent icons come from Recraft.
