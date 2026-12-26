https://cognizant-agenticweb.devpost.com/?ref_feature=challenge&ref_medium=discover
https://cognizant-agenticweb.devpost.com/?ref_feature=challenge&ref_medium=discover
https://cognizant-agenticweb.devpost.com/?ref_feature=challenge&ref_medium=discover
What agent can do for use ??
- Can work forever and fast
- understand natural language
to make a thing agent need to maximize utilization of this 2 thing.
## Market analysis
Like there is google treads and other stock analytic website.
idea
- agent will stay in keep finding public event which might impact the market(like war, trade, deal anything)
- agent will analyse the 1st order 2nd order consequence
- will update the prediction of that stock(any financial instrument) in real time based on those events
Pitch : BYOK and get analysis on what ever you what
use-case
- what to track flight ticket prices.
- what to know heat map of rent and house prices in an area.
needs
- Agents must run in the browser
- main causal DAG dashboard ![[Pasted image 20261224174410.png]]

## White-board
```mermaid
flowchart TB
    subgraph L4["4. Visual Node Canvas (React Flow)"]
        direction LR
        NL["Natural Language Prompt"] -.->|"Auto-generates graph"| T1
        T1["Morning Cron Trigger"] --> T2["GitHub MCP Node"]
        T2 --> T3["Loop: For Each Notification"]
        T3 --> T4["Summarize Agent"]
        T4 --> T5["Draft Reply Agent"]
        T5 --> T6["Send Digest & Reply"]
    end

    subgraph L3["3. Open Agentic Web Spec Compiler"]
        direction LR
        C1["Graph to Neuro SAN .network.json"]
        C2["One-Click Export (agent-manifest.json + site)"]
    end

    subgraph L2["2. Browser Runtime & BYOK"]
        direction LR
        R1["nsDeploy Browser Engine"]
        R2["Peer Agentic Site Nodes (URL Import)"]
        R3["Local BYOK Key (localStorage)"] --> R4["Otari / OpenRouter / Ollama"]
    end

    subgraph L1["1. Always-On Scheduler & MCP Layer"]
        direction LR
        S1["Cloudflare Worker Cron (24/7 Loops)"]
        S2["MCP Connectors (GitHub, Email, Web, Finance)"]
    end

    L4 --> L3
    L3 --> L2
    R1 <--> R2
    R1 --> R3
    L2 <--> L1

```
![[Pasted image 20261224175849.png]]
problems
- agent has to do many things by it's own 
	- making component and it's properties
	- make it connect in order and arrange it
	- define everything.
https://github.com/Parth-73/open-Agentic-Challenge
