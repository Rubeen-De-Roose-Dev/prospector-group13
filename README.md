![Prospector: prospect a network before you build it](docs/images/banner.png)

Prospector turns a network design (a Mermaid flowchart in our convention, or plain language) into Ansible playbooks for a test environment. Five agents work in a fixed order: the Cartographer (plain language to Mermaid), the Surveyor (specification), the Outfitter (building blocks, with RAG), the Assayer (security review) and the Inspector (tests). The model only chooses; code checks every answer and writes every file.

![How Prospector works: you send a design; the orchestrator, plain code, hands each stage to its agent, runs the read-only tools and checks every answer from the model; you approve each stage; the result is a set of Ansible files](docs/images/pipeline.png)

> [!warning]
> For test environments only. The output is generated with the help of a language model and must be reviewed before use.

Group 13, Cybersecurity in AI, Howest: Rubeen De Roose, Matheus Costa, Guillaume Haerens.

The image: [rubeendero/prospector_group13 on Docker Hub](https://hub.docker.com/r/rubeendero/prospector_group13). It is made for the pentest of the course on 17 December 2026, 10:30 to 15:00, see [The pentest window](#the-pentest-window).

**The example settings file:** [env.example](env.example). Download it and rename it to `.env`.

**More documents:** [docs/WALKTHROUGH.md](docs/WALKTHROUGH.md) follows one complete run of the example, with screenshots. [docs/OBSERVATORY.md](docs/OBSERVATORY.md) explains how to read the second window.

## Contents

1. [The five agents and their tools](#the-five-agents-and-their-tools)
2. [What you need](#what-you-need)
3. [Quick start](#quick-start)
4. [How to use it](#how-to-use-it)
5. [What Prospector builds with Ansible](#what-prospector-builds-with-ansible)
6. [Limits](#limits)
7. [The Mermaid convention](#the-mermaid-convention)
8. [How Prospector is defended](#how-prospector-is-defended)
9. [The observatory](#the-observatory)
10. [Settings](#settings)
11. [When something does not work](#when-something-does-not-work)
12. [The pentest window](#the-pentest-window)
13. [Use of AI tools](#use-of-ai-tools)
14. [Acknowledgements](#acknowledgements)

## The five agents and their tools

An agent is one job for the language model, with its own instructions, its own input and its own checks. An orchestrator, plain code without a model, runs the agents in a fixed order. You approve every stage. Agents never talk to each other.

| Agent | What it does | Tool it may use | What code checks |
|---|---|---|---|
| <img src="docs/images/icons/cartographer.png" width="20" height="20" alt=""> Cartographer | Turns plain language into a Mermaid design. A design in Mermaid skips this agent. | none | The draft must pass the same parser as a design you write yourself. |
| <img src="docs/images/icons/surveyor.png" width="20" height="20" alt=""> Surveyor | Finds out what each host needs, quoted from the label of that host. | none | Every word of a need must be a word of that host's own label. |
| <img src="docs/images/icons/outfitter.png" width="20" height="20" alt=""> Outfitter | Chooses the building blocks for each need. | `search_catalogue` | It may choose only among the blocks the search offered. Code adds `base` and `firewall` to every host. |
| <img src="docs/images/icons/assayer.png" width="20" height="20" alt=""> Assayer | Explains what the security checks mean for this design. | `policy_checks` | It may name only hosts and blocks of the plan. A failed blocking check stays failed. |
| <img src="docs/images/icons/inspector.png" width="20" height="20" alt=""> Inspector | Marks the paths an attacker would try first. | none | It answers only with path numbers and a reason from a fixed list. Code writes every test. |

Both tools are read-only. `search_catalogue` searches the reviewed catalogue of building blocks by meaning (RAG). `policy_checks` runs fixed security checks on the plan. The model never calls a tool itself: the orchestrator runs the tool before the model call, and only when the permission table allows that tool for that agent.

## What you need

- Docker, about 15 GB of free disk space and about 7 GB of free memory for the models
- Internet access when the container starts
- Optional: an NVIDIA graphics card. On our laptop a complete design took about 20 seconds of model time with the graphics card, and about 75 seconds on the processor.

This image holds only the web application. The models run in a separate Ollama container, and Prospector needs two models: `llama3` writes the answers and `nomic-embed-text` does the catalogue search.

**To use the files Prospector makes:**

- Every host of the design runs Debian 13.
- One machine is the control node: the machine that runs Ansible. It has Ansible installed. ansible-core 2.15 or newer is enough, because the files use only built-in modules.
- The control node has SSH access with sudo rights to every host.

## Quick start

On Windows, run the commands in PowerShell. You can do steps 1 to 4 the day before. Step 5 works only during the pentest window.

1. Make the network. Skip this if `ollama-net` already exists.

   ```
   docker network create ollama-net
   ```

2. Start Ollama. Skip this if a container called `ollama` already runs on `ollama-net`. Choose one of the two commands below.

   On the processor (this works on every computer):

   ```
   docker run -d --name ollama --network ollama-net -v ollama:/root/.ollama ollama/ollama
   ```

   On an NVIDIA graphics card:

   ```
   docker run -d --name ollama --gpus all --network ollama-net -v ollama:/root/.ollama ollama/ollama
   ```

   To change your choice later, first run `docker rm -f ollama`. The models stay.

3. Download the two models once (about 5 GB).

   ```
   docker exec ollama ollama pull llama3
   docker exec ollama ollama pull nomic-embed-text
   ```

4. Make the settings file. Download [env.example](env.example) and rename it to `.env`, or make a file called `.env` with these lines:

   ```
   LLM_URL=http://ollama:11434/api/chat
   LLM_MODEL=llama3
   EMBED_MODEL=nomic-embed-text
   ```

   In PowerShell, this command makes the file for you:

   ```
   "LLM_URL=http://ollama:11434/api/chat","LLM_MODEL=llama3","EMBED_MODEL=nomic-embed-text" | Set-Content .env -Encoding ascii
   ```

5. Start Prospector. Run the command in the folder that holds the `.env` file.

   ```
   docker run -d --name prospector_group13 --network ollama-net -p 127.0.0.1:8000:8000 --env-file .env --cap-drop ALL --security-opt no-new-privileges --memory 512m --pids-limit 100 rubeendero/prospector_group13
   ```

6. Open http://127.0.0.1:8000. While the models load, a message at the top says what Prospector is waiting for. This can take a few minutes the first time. An example design is already in the text box. There is no login.

To see the security log: `docker logs prospector_group13`. To stop: `docker rm -f prospector_group13`.

## How to use it

1. **Send the design.** Paste a Mermaid design, or describe the network in plain language, and press **Prospect it**. See "How to write a design" below for the format. Plain language first goes to the Cartographer. Check its draft, change it if needed, and use it.
2. **Choose the control node:** the machine that will run Ansible. It is one of the hosts in the design, or one machine outside the design with a private address. For the example, choose admin01.
3. **Approve each stage:** the needs (Surveyor), the building blocks (Outfitter), the security review (Assayer) and the tests (Inspector). In the security review, you must tick every HIGH finding as read before you can approve. If you are not happy with a result, press **Try again**.
4. **Download `prospector-ansible.zip`.** Its `README.txt` explains how to run the files from the control node.

The design stays in memory until you choose "start over", or until 30 minutes pass without use.

[docs/WALKTHROUGH.md](docs/WALKTHROUGH.md) follows the example from start to end, with screenshots.

## What Prospector builds with Ansible

Ansible is a tool that sets up machines over SSH, from files that describe the result. Prospector writes those files for you, for machines with Debian 13.

It has eight building blocks. Six of them you ask for, by writing what a host does in its label. The other two are always added, because every host needs them.

### The blocks you ask for

| Block | Write this in the label | What you get |
|---|---|---|
| **Web server** (`web_server`) | `nginx web server` | nginx is installed, runs, and starts again after a reboot. Only the hosts you drew with an `http` connection can open its pages. |
| **Database** (`database`) | `postgres database` | PostgreSQL is installed and listens on the host's own address. It accepts connections only from the hosts you drew as its clients. |
| **Jump host** (`jump_host`) | `jump host` | The single entry point for the administrator. From this host you reach the other hosts over SSH, for the connections you drew. |
| **Time server** (`time`) | `ntp time server` | chrony gives the time to the hosts you drew with an `ntp` connection, and those hosts follow it. All clocks then agree, which matters when you compare logs. |
| **DNS server** (`dns`) | `DNS server` | BIND 9 answers for the zone `prospector.internal`, with a name for every host of the design. It answers the hosts you drew with a `dns` (UDP) or `dnstcp` (TCP) connection. Set the DNS server on the other hosts yourself. |
| **File server** (`smb`) | `SMB file server` | Samba shares one read-only folder, called `prospector`, without a login. Only the hosts you drew with an `smb` connection can reach it. |

One host can have more than one block. In the example, `admin01` is a jump host and a time server.

### The blocks every host gets

| Block | What you get |
|---|---|
| **Base** (`base`) | An SSH server, a test account without admin rights that logs in with a key only, and the names of all hosts in `/etc/hosts`, so the hosts can find each other by name. |
| **Firewall** (`firewall`) | `ufw` refuses all incoming traffic, and then allows only the connections you drew, plus SSH from the control node. |

The model cannot leave out these two: code adds them, and code blocks a plan without them.

**Use only these services in your design.** There is no block yet for others, such as DHCP or mail, and the model may then choose a block that does not fit. So read the blocks of each host before you approve the plan.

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

## Limits

This is what Prospector expects from a design and from the network. It checks the size and the addresses itself, and says which line is wrong.

| Limit | Value |
|---|---|
| Target system | Debian 13 only |
| Services | Web server (nginx), database (PostgreSQL), jump host, time server (chrony), DNS server (BIND 9) and file server (Samba). There is no block for others, such as DHCP or mail. |
| Size of a design | At most 10 hosts, 4 networks and 40 connections. Mermaid: at most 80 lines and 4000 characters. Plain language: at most 1500 characters. |
| Addresses | IPv4 only, and only private ranges: `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`. Networks may not overlap. |
| Model calls | At most 2 per stage and 12 per design. After that, start over with a new design. |
| Memory | A design lives in memory only. It is gone after 30 minutes without use, after "start over", and after a restart. The server holds at most 20 designs. |
| Where it runs | On your own laptop, on `127.0.0.1`, without a login. |
| The output | For test environments only. Read every file before you run it. |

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
- A connection is `<a> -- <service> --> <b>`: a may reach b on that service. The services are ssh, http, https, ntp, postgres, dns, dnstcp, smb; any other port is written `tcp/8080` or `udp/514`. DNS uses `dns` for UDP/53 and `dnstcp` for TCP/53; the DNS building block publishes every drawn host under `prospector.internal`. Configure client resolvers separately to query the DNS host. SMB uses `smb` for TCP/445; the Samba block provides a read-only guest share named `prospector`, with SMB1 and NetBIOS disabled. The host firewall permits only drawn clients. One service and one direction per line.
- `%%` starts a comment. At most 10 hosts, 4 networks, 40 connections, 80 lines and 4000 characters.
- Every address must lie in a private range: `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`. Host names may not be `all`, `ungrouped`, `localhost` or the name of a building block.

A rejected design is answered with the line number and a short code for each problem, never with the rejected text.

## How Prospector is defended

**The one rule:** the model only proposes. Code checks every answer, and code writes every file. So a model that is wrong, or that a user tricked, cannot put its own text into an Ansible file.

A trust boundary is a place where data passes from a part we do not trust to a part we do. Prospector has four.

| Boundary | What we do not trust | The main protection |
|---|---|---|
| 1. Browser to server | Everything the user sends | The server checks every request: only known line shapes, only private addresses, fixed size limits. The server also keeps the order of the stages, so nobody can skip an approval. |
| 2. Server to model | The user's text inside the prompt | The text goes to the model as data between markers, never as an instruction. Each agent gets only the data it needs. A design has a fixed number of model calls, and each call has a time limit. |
| 3. Model to server | Every answer of the model | An answer must be one JSON object of a fixed shape. Code then checks its values against the design. A bad answer gets one retry; after a second one the stage stops. |
| 4. Server to tools and files | What the model asks for, the catalogue, the packages | An agent may use only the tools in its own row of a permission table. Code writes the Ansible files as data, and refuses every value that holds an Ansible template. |

**The catalogue search (RAG).** The search reads only the reviewed catalogue. Every catalogue file has a SHA-256 hash, and the app refuses to start when a file differs. Nothing a user sends is added to the catalogue, so a user cannot plant a text for the search to find. The Outfitter may then choose only among the blocks the search offered.

**The container.** The application runs as an ordinary user, without Linux capabilities, with limits on memory and processes. The image has no shell and no package manager. The page is published on `127.0.0.1` only.

## The observatory

The observatory is a second window that shows how Prospector handles your design, step by step. Press **Open the observatory** at the top of the page. It shows which agent works, which tool and model it uses, the search scores, every refusal and every approval. It never shows a prompt, a raw model answer, the design ID or a key. Set `OBSERVE_ENABLED=false` to switch it off.

![The observatory, with its four parts numbered](docs/images/obs-overview.png)

[docs/OBSERVATORY.md](docs/OBSERVATORY.md) explains the four parts.

## Settings

Change these in `.env`. Then run `docker rm -f prospector_group13` and repeat step 5 of the quick start. You do not have to build anything.

| Setting | What it does |
|---|---|
| `LLM_URL` | The address of the model server (Ollama). Works with and without `/api/chat` at the end. |
| `LLM_MODEL` | The chat model. We built and tested Prospector with `llama3`. |
| `EMBED_MODEL` | The model for the catalogue search. |
| `CALL_TIMEOUT_SECONDS` | How long one model call may take (default 60). Raise it on a slow processor. |
| `OBSERVE_ENABLED` | `false` switches the observatory off. |

**Ollama outside Docker**, for example with a graphics card of another brand: pull both models there and set `LLM_URL=http://host.docker.internal:11434/api/chat`. On Linux, also add `--add-host=host.docker.internal:host-gateway` to the `docker run` command of Prospector.

## When something does not work

| What you see | What to do |
|---|---|
| The page keeps saying `model not pulled: <name>` | Run `docker exec ollama ollama pull <name>`, then `docker restart prospector_group13` |
| The page keeps saying `model server not reachable` | Check `LLM_URL`, and that Ollama runs on `ollama-net` |
| Port 8000 is already in use | Use another first number, for example `-p 127.0.0.1:9000:8000`, and open http://127.0.0.1:9000 |
| The model is slow | During a design, `docker exec ollama ollama ps` shows if it runs on the processor (CPU) or the graphics card (GPU) |
| The page does not open | Run `docker logs prospector_group13`. If it says that the source code is deleted, the pentest window is closed or the container has no internet. |
| The name `prospector_group13` is already in use | Run `docker rm -f prospector_group13`, then repeat step 5 of the quick start |

## The pentest window

When the container starts, it first asks a website for the current date and time, three times at most. It does not use the clock of your computer.

- **During the pentest** (17 December 2026, 10:30 to 15:00) **or the oral exams** (19 to 22 January 2027): Prospector starts.
- **At any other time, or without internet:** the container deletes its own source code and stops.

**Never mount a folder of your own on `/app/src`:** when the window is closed, the container deletes everything in that folder.

The image stays complete. To try again when the window is open, run `docker rm -f prospector_group13` and repeat step 5 of the quick start. After a restart, the container asks the website again too.

What you may test is in the contract of the course.

## Use of AI tools

AI tools were used in the making of this project.

## Acknowledgements

The observatory lets everyone who works with Prospector see what it does at each step. Users can follow what happens to their design and why: which agent works, what it may use, what went to the model and what code accepted. Pentesters and reviewers can see each trust boundary, permission decision and model call in the order they happen, and test the application against that picture. Everything it shows comes from real events on the server. Its look follows the trace viewer of our Council of Achrona hackathon project.

The animations use [Motion](https://motion.dev) (MIT licence, a local copy in `static/vendor/`), and code text uses IBM Plex Mono (SIL Open Font Licence). The agent icons come from Recraft.
