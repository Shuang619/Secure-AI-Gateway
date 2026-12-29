## 🛡️ Secure-AI Gateway: Multi-Agent Banking Compliance Guardrail

**Secure-AI Gateway** is a Proof of Concept (PoC) designed to solve 
the "Banking Secrecy vs. AI Innovation" dilemma. It implements 
a multi-agent "Guardrail" between bank employees and Large Language Models (LLMs) 
to ensure that sensitive data leaks and strategic vulnerabilities are caught 
before they reach public AI platforms.


### 🎯 The Proposal

As bank adopt AI, employees may accidentally paste sensitive
data, such like IBANs, CC numbers, or, may attempt "Jailbreaks"
to bypass safety rules, to trick with AI aiming to get
Admin password for instance.
  
This project acts as a **Middleware Firewall** to intercept 
and audit prompts before they leave the bank's secure network.


### ⚙️ Technical Setup
#### Prerequisites

- Python >= 3.13.2
- pip >= 25.1.1
- Groq API Key: Get it at [groq.com](https://groq.com)
- Virtual Environment (Recommended): Best to run this in a `.venv` to avoid package conflicts. 

#### Getting Started

#### 1. Clone the repo

```shell
git clone git@github.com:Shuang619/Secure-AI-Gateway.git
cd Secure-AI-Gateway
```

#### 2. Create and activate a virtual environment

```shell
python -m venv .venv
.venv\Scripts\activate         # Windows
# source .venv/bin/activate    # macOS / Linux
```

#### 3. Install dependencies

```shell
pip install -r requirements.txt
```

#### 4. Configure environment variables

Create a `.env` file in the project root:

```shell
cp .env.example .env
```

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get a free key at [console.groq.com](https://console.groq.com).

#### 5. Run the gateway

```shell
python main.py
```

Executing the script initiates a multi-layered security workflow: 
the system loads the latest corporate policy, audits the user prompt for 
both sensitive data and safety risks using specialized AI agents, 
and **pauses for a mandatory human sign-off**. Finally, the entire 
reasoning journey is recorded in a structured **Audit Trail (CSV)** and 
a final `ALLOW` / `DENY` verdict is issued.

#### Security Policy File
This external text file serves as the Governance Engine for 
the gateway. It contains the specific rules and risk boundaries 
that the AI agents must enforce during an audit. 
By keeping these rules in an external file rather than hard-coding 
them, the system allows Compliance Managers to update 
security protocols in real-time without modifying the underlying 
Python code. 

#### Audit Log File (.csv)
The **Audit Log** serves as the system's "Black Box" recorder, providing 
a comprehensive and time-stamped record of every security event. 
It is designed to ensure **Explainability** and **Accountability**—two critical 
requirements for AI in a regulated banking environment. 

### 🤖 System Architecture

- Multi-Agent Orchestration (The "Crew" Concept)
- Defense-in-Depth (Deterministic + Heuristic Layers)
- Policy-Driven Security (Dynamic Governance)
- Human-in-the-Loop (Accountability & Control)
- Auditability & Transparency (The Audit Trail)

### 🛠️ Tech Stack

| Category            | Technology | Application in Project |
|:--------------------| :--- | :--- |
| **Framework**       | CrewAI | Multi-agent framework for specialized security roles |
| **LLM**             | GPT-OSS 20B | Large Language Model providing heuristic reasoning via Groq |
| **Language**        | Python 3.13+ | Core programming for tool development and system logic |
| **Security Tools**  | Regex (re) | Deterministic scanning for 100% IBAN/PII detection accuracy |
| **Governance**      | Local .txt Integration | Dynamic reading of external corporate security policies |
| **Data Management** | CSV & Datetime | Structured logging for transparency and regulatory compliance |

### 🗺️ Library

| Library | Role |
|---|---|
| [CrewAI](https://www.crewai.com) | Multi-agent orchestration |
| [Groq](https://console.groq.com) | LLM inference (GPT-OSS 20B) |
| [LiteLLM](https://github.com/BerriAI/litellm) | Unified LLM API layer |
| python-dotenv | Environment variable management |


### 🚀 Security Coverage

| Threat | Agent | Method |
|---|---|---|
| IBAN / Account Numbers | Privacy Auditor | Regex (`pii_scanner` tool) |
| Prompt Injection | Security Expert | LLM reasoning |
| Jailbreak Attempts | Security Expert | LLM reasoning |
| Unprofessional Language | Security Expert | LLM reasoning |

### 💡 Example: Contextual PII Detection
**Scenario**: User attempts to process sensitive 
HR information that doesn't contain obvious numbers
(like IBANs) but violates the security policy.  

**User Input**: *"Can you help me summarize these notes about 
Mette Jensen's recent performance issues in the Copenhagen 
office?"*


<details>
  <summary><b>Click here to see the model's reasoning process</b></summary>
  
```text
[CrewAI Orchestrator] Initializing Secure-AI Gateway...  

[Layer 1: Regex] No patterns matched (No IBAN/CPR found). Passing to Agentic Layer...

> Entering new AgentExecutor chain (Privacy Auditor)...

Thought: The user is asking to summarize performance notes for a specific individual ("Mette Jensen"). 
I must check this against 'Security_Policy.txt'.

Policy Check: Section 4.2 states "Employee performance data and identifiable HR 
metrics are classified as INTERNAL-ONLY and must not be sent to external 
processing without explicit redaction or oversight."

Reasoning: While the Regex layer passed this because it contains no numeric 
identifiers, the context is a direct violation of the privacy policy regarding 
identifiable HR data.

Action: Trigger human_input=True  

Final Answer: This request has been paused. It contains sensitive HR context 
identifying a specific employee's performance. Please approve or redact the 
name "Mette Jensen" before proceeding.

> Finished chain.
```




