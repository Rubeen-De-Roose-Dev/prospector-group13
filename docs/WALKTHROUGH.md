# Follow the example: one complete run

The steps below follow one complete run of the example design that is already in the text box. Each step shows the Prospector page, and where it helps, the same moment in the observatory. The screenshots come from a real run on llama3. Before you start, open the observatory (the blue button at the top) and put both windows next to each other.

## <img src="images/icons/user.png" width="22" height="22" alt=""> 1. Send the design

The page opens with an example containing an Nginx web server in the DMZ and a Postgres database server and an admin jump host and NTP server on the LAN. Press **Prospect it**. Code parses the Mermaid; no model sees it yet.

![The Prospector page with the example design](images/walk-1-describe.png)

## <img src="images/icons/user.png" width="22" height="22" alt=""> 2. Choose the control node

Prospector shows the design as code read it: 3 hosts, 2 networks and 5 connections. Choose **admin01** as the machine that will run Ansible, and press **Start the crew**.

![The design as read, with the control node](images/walk-2-control-node.png)

## <img src="images/icons/surveyor.png" width="22" height="22" alt=""> 3. The Surveyor: what each host needs

While a stage runs, the crew panel shows the agent at work and the seconds that pass.

<img src="images/walk-3-working.png" width="640" alt="The Surveyor at work">

The Surveyor quotes each need from that host's own label, and code checks every word. Approve the needs.

![What each host needs](images/walk-4-needs.png)

**In the observatory:** the orchestrator has handed the stage to the Surveyor, and the Surveyor's request is on its way to llama3 (the line with the white pulse).

![The observatory while the Surveyor asks llama3](images/walk-obs-needs.png)

## <img src="images/icons/outfitter.png" width="22" height="22" alt=""> 4. The Outfitter: the building blocks

Code first searches the reviewed catalogue for each need (the RAG search). The Outfitter chooses only among the blocks the search offered, and code adds `base` and `firewall` to every host. Approve the plan.

![The building blocks](images/walk-5-blocks.png)

**In the observatory:** the evidence log shows the search as a grid, with every need scored against every block. In each row the highest score belongs to the matching block. The dimmed cell is the block the search did not offer, and ✓ marks the block the Outfitter chose.

<img src="images/walk-obs-blocks-rag.png" width="460" alt="The RAG search in the evidence log">

## <img src="images/icons/assayer.png" width="22" height="22" alt=""> 5. The Assayer: the security review

Code runs the policy checks first; a failed blocking check would stop the design here, before any model is asked. The Assayer then explains what the checks mean for this design.

> [!important]
> Tick every HIGH finding as read: until you do, Approve stays off, and the server refuses the approval as well.

![The security review](images/walk-6-review.png)

**In the observatory:** the permission check allowed `policy_checks` for the Assayer, the orchestrator ran it, and 17 results came back.

![The observatory while policy_checks returns](images/walk-obs-review.png)

## <img src="images/icons/inspector.png" width="22" height="22" alt=""> 6. The Inspector: the tests

Code writes every test: here 3 connections that must work and 7 that must be refused. The Inspector only marks the paths an attacker would try first. Approve the tests.

![The tests](images/walk-7-tests.png)

## <img src="images/icons/user.png" width="22" height="22" alt=""> 7. Download the files

Every stage is approved. Download `prospector-ansible.zip` and read the `README.txt` inside it first.

![The files are ready](images/walk-8-download.png)

**In the observatory:** every agent whose stage you approved has a check, and the ring around the orchestrator closes into one solid ring: the design is complete.

![The observatory at the end of the run](images/walk-obs-complete.png)
