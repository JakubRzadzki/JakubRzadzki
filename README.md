<div align="center">
 
# Jakub Rządzki
 
**AI & Data Engineer · building agents and data platforms on AWS**
 
<sub>Computer Science in Computer Engineering · Cracow University of Technology (PK)</sub>
<br/>
<sub>Associate Software Engineer · SII Poland</sub>
</div>
 
---
 
## About Me
 
> I'm an **AI & Data Engineer**. I build AI agents on AWS (**Strands Agents, Amazon Bedrock AgentCore, LiteLLM, MCP**) and data platforms: ETL pipelines, PySpark jobs and a Data Lakehouse. I care about how systems hold up under real use: **clean boundaries, scalable data architecture, observability and resilience**. I'm studying Computer Science in Computer Engineering at Cracow University of Technology while working commercially at SII Poland.
 
> I value consistency and hands-on practice over theory in isolation. The repositories here reflect that: **working systems, not tutorial reproductions.**
 
---
 
## Tech Stack
 
### Languages
<table>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/python.png" height="40" alt="Python" /><br><sub><b>Python</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/c%2B%2B.png" height="40" alt="C++" /><br><sub><b>C++</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/java.png" height="40" alt="Java" /><br><sub><b>Java</b></sub></td>
  </tr>
</table>
 
### AI & Agents
<table>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ArtificialIntelligence/Bedrock.png" height="40" alt="Amazon Bedrock" /><br><sub><b>Amazon Bedrock</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ArtificialIntelligence/BedrockAgentCore.png" height="40" alt="Bedrock AgentCore" /><br><sub><b>Bedrock AgentCore</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/strands-agents/docs/main/site/public/favicon.svg" height="40" alt="Strands Agents" /><br><sub><b>Strands Agents</b></sub></td>
    <td align="center" width="90"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/logo_monogram_dark.png" /><img src="https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/logo_monogram.png" height="40" alt="LiteLLM" /></picture><br><sub><b>LiteLLM</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-svg/icons/langchain-color.svg" height="40" alt="LangChain" /><br><sub><b>LangChain</b></sub></td>
    <td align="center" width="90"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/dark/mcp.png" /><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/light/mcp.png" height="40" alt="MCP" /></picture><br><sub><b>MCP</b></sub></td>
    <td align="center" width="90"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/dark/ollama.png" /><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/light/ollama.png" height="40" alt="Ollama" /></picture><br><sub><b>Ollama</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-svg/icons/claudecode-color.svg" height="40" alt="Claude Code" /><br><sub><b>Claude Code</b></sub></td>
  </tr>
</table>
 
**The AWS agent stack**
 
| Service | What it does for an agent |
|:---|:---|
| **AgentCore Runtime** | Serverless hosting for agents shipped as container images (ECR) |
| **AgentCore Memory** | Short-term conversation context and long-term memory |
| **AgentCore Gateway** | Exposes APIs and Lambda functions as MCP tools |
| **AgentCore Identity** | Authentication and credentials for agents and their tools |
| **AgentCore Policy** | Deterministic allow/deny rules on tool calls |
| **AgentCore Browser & Code Interpreter** | Managed browser sessions and sandboxed code execution |
| **AgentCore Observability & Evaluations** | Traces, metrics and quality scoring |
| **Bedrock Knowledge Bases** | Managed RAG over your own data |
| **Bedrock Guardrails** | Content filtering and safety controls |
 
### Backend & Data
<table>
  <tr>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/django.png" height="40" alt="Django" />
      <br><sub><b>Django</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/fastapi.png" height="40" alt="FastAPI" />
      <br><sub><b>FastAPI</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://skillicons.dev/icons?i=spring" height="40" alt="Spring Boot" />
      <br><sub><b>Spring Boot</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/rest.png" height="40" alt="REST" />
      <br><sub><b>REST</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://cdn.simpleicons.org/sqlalchemy/D71F00" height="40" alt="SQLAlchemy" />
      <br><sub><b>SQLAlchemy</b></sub>
    </td>
  </tr>
 
  <tr>
    <td align="center" width="90">
      <img src="https://cdn.simpleicons.org/pydantic/E92063" height="40" alt="Pydantic" />
      <br><sub><b>Pydantic</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/pytest.png" height="40" alt="pytest" />
      <br><sub><b>pytest</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/postgresql.png" height="40" alt="PostgreSQL" />
      <br><sub><b>PostgreSQL</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/mysql.png" height="40" alt="MySQL" />
      <br><sub><b>MySQL</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://cdn.simpleicons.org/mariadb/003545" height="40" alt="MariaDB" />
      <br><sub><b>MariaDB</b></sub>
    </td>
  </tr>
 
  <tr>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="40" alt="SQL Server" />
      <br><sub><b>SQL Server</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://cdn.simpleicons.org/sqlite/003B57" height="40" alt="SQLite" />
      <br><sub><b>SQLite</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/pandas.png" height="40" alt="Pandas" />
      <br><sub><b>Pandas</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/numpy.png" height="40" alt="NumPy" />
      <br><sub><b>NumPy</b></sub>
    </td>
    <td align="center" width="90">
      <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/apache-spark.svg" height="40" alt="PySpark" />
      <br><sub><b>PySpark</b></sub>
    </td>
  </tr>
</table>
 
### Frontend
<table>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/react.png" height="40" alt="React" /><br><sub><b>React</b></sub></td>
    <td align="center" width="90"><img src="https://cdn.simpleicons.org/tailwindcss/38B2AC" height="40" alt="TailwindCSS" /><br><sub><b>TailwindCSS</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/vite.png" height="40" alt="Vite" /><br><sub><b>Vite</b></sub></td>
  </tr>
</table>
 
### Cloud & Infrastructure
<table>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws.svg" height="40" alt="AWS" /><br><sub><b>AWS</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-s3.svg" height="40" alt="S3" /><br><sub><b>S3</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-lambda.svg" height="40" alt="Lambda" /><br><sub><b>Lambda</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-ec2.svg" height="40" alt="EC2" /><br><sub><b>EC2</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-glue.svg" height="40" alt="Glue" /><br><sub><b>Glue</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-athena.svg" height="40" alt="Athena" /><br><sub><b>Athena</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-eventbridge.svg" height="40" alt="EventBridge" /><br><sub><b>EventBridge</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-step-functions.svg" height="40" alt="Step Functions" /><br><sub><b>Step Functions</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/Containers/ElasticContainerRegistry.png" height="40" alt="ECR" /><br><sub><b>ECR</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ManagementGovernance/CloudWatch.png" height="40" alt="CloudWatch" /><br><sub><b>CloudWatch</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/Database/Neptune.png" height="40" alt="Amazon Neptune" /><br><sub><b>Neptune</b><br>graph DB</sub></td>
  </tr>
</table>
 
### DevOps & Observability
<table>
  <tr>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/docker.png" height="40" alt="Docker" /><br><sub><b>Docker</b></sub></td>
    <td align="center" width="90"><img src="https://skillicons.dev/icons?i=githubactions" height="40" alt="GitHub Actions" /><br><sub><b>GitHub Actions</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/grafana.png" height="40" alt="Grafana" /><br><sub><b>Grafana</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/git.png" height="40" alt="Git" /><br><sub><b>Git</b></sub></td>
    <td align="center" width="90"><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/linux.png" height="40" alt="Linux" /><br><sub><b>Linux</b></sub></td>
  </tr>
</table>
 
---
 
## Featured Projects
 
<table>
  <tr>
    <td width="24%"><b>Local RAG System</b><br/><sub>finalized</sub></td>
    <td>Full-stack RAG chat over your own documents, built from scratch without LangChain: pgvector search, streamed answers from local Ollama models with cited sources, saved chat history and optional web search.<br/><sub><b>Python</b> · <b>FastAPI</b> · <b>React</b> + <b>TypeScript</b> · <b>PostgreSQL</b> (pgvector) · Ollama · <b>Docker</b></sub></td>
  </tr>
  <tr>
    <td><b><a href="https://github.com/JakubRzadzki/NO_HANDS">NO_HANDS</a></b><br/><sub>new</sub></td>
    <td>Hands-free computer control through a webcam. Hand, eye and head tracking (MediaPipe) is translated into mouse and keyboard input, entirely locally on the CPU, with modes for cursor control, presentations, gaze and head gestures. Gesture engines are decoupled from the OS layer and tested with simulated input. Built with AI engineering workflows, out of a wish to build something different: a tool that could make computers easier to use for people who can't, or don't want to, rely on a mouse and keyboard.<br/><sub><b>Python</b> · <b>MediaPipe</b> · pynput · pytest · ruff · mypy</sub></td>
  </tr>
  <tr>
    <td><b>EDVR Algorithm Visualizer</b><br/><sub>academic: built & defended</sub></td>
    <td>Interactive visualizer for the EDVR algorithm, built with a course partner. Full-stack with a Go backend.<br/><sub><b>Go</b> (Gin) · <b>React</b> + <b>TypeScript</b> · <b>Docker</b></sub></td>
  </tr>
  <tr>
    <td><b>Hotel Booking System</b><br/><sub>finalized</sub></td>
    <td>Production-style booking backend with concurrency handling, JWT auth and containerized deployment.<br/><sub><b>Java</b> · <b>Spring Boot</b> · Spring Security/JWT · <b>Docker</b></sub></td>
  </tr>
  <tr>
    <td><b>Colloq</b><br/><sub>earlier project</sub></td>
    <td>Full-stack note-sharing platform for university students with ranking, versioning and reviews.<br/><sub><b>FastAPI</b> · <b>React</b></sub></td>
  </tr>
  <tr>
    <td><b>Rubik's Cube</b><br/><sub>side project</sub></td>
    <td>Interactive 3x3 Rubik's Cube simulator with 3D animations, orbital camera and mouse-drag face rotations.<br/><sub><b>C++17</b> · Raylib</sub></td>
  </tr>
</table>
 
<sub>More on <a href="https://github.com/jakubrzadzki?tab=repositories">GitHub</a></sub>
 
---
 
## What I Work On
 
- **AI agents on AWS:** building agents with **Strands Agents**, shipped as container images through ECR to **Amazon Bedrock AgentCore**, with model calls routed through **LiteLLM** and tools connected over **MCP**. They help both developers and non-technical users in their daily work.
- **Data engineering at SII:** delta-load ETL pipelines (Python, PostgreSQL, GitHub Actions, AWS Lambda), PySpark jobs, and migrating data sources into a Data Lakehouse using the medallion architecture. Observability through **Grafana** dashboards with custom panels.
- **Backend services** in **Python (Django, FastAPI)** and **Java (Spring Boot)**: clean boundaries, testability, production-grade APIs.
- **Dockerized deployments**, CI/CD pipelines and SQL query optimization.
- **AI-assisted development** (Claude Code, GitHub Copilot) to move faster on scaffolding and debugging, not as a substitute for understanding the code.
 
---
 
## Focus Areas
 
<div align="center">
 
| AI Agents | Data Platforms | Observability | Engineering |
|:---:|:---:|:---:|:---:|
| Tools, memory & context management | ETL, Spark & medallion lakehouse | Logging, metrics, tracing | Clean, maintainable boundaries |
| **AgentCore · Strands · MCP** | **Data modeling & pipelines** | **Grafana & CI/CD** | **System design & algorithms** |
 
</div>
 
---
 
## GitHub Activity
 
<div align="center">
 
<a href="https://github.com/jakubrzadzki">
  <img src="https://streak-stats.demolab.com/?user=jakubrzadzki&theme=github-dark-blue&hide_border=true&background=0d1117&stroke=30363d&ring=8b5cf6&fire=8b5cf6&currStreakLabel=58a6ff&sideLabels=58a6ff&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" alt="GitHub Streak" />
</a>
 
<br/><br/>
 
<a href="https://github.com/jakubrzadzki">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jakubrzadzki&theme=github_dark" alt="Contribution Graph" width="95%" />
</a>
 
<br/>
 
<a href="https://github.com/jakubrzadzki">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=jakubrzadzki&theme=github_dark" height="180" alt="Stats" />
</a>
&nbsp;
<a href="https://github.com/jakubrzadzki">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=jakubrzadzki&theme=github_dark" height="180" alt="Top Languages by Repo" />
</a>
&nbsp;
<a href="https://github.com/jakubrzadzki">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=jakubrzadzki&theme=github_dark" height="180" alt="Top Languages by Commits" />
</a>
 
<br/><br/>
 
<img src="https://img.shields.io/github/followers/jakubrzadzki?label=Followers&style=for-the-badge&logo=github&logoColor=white&color=8b5cf6&labelColor=0d1117" alt="GitHub followers" />
 
</div>
 
---
 
## Contact
 
<div align="center">
 
<a href="https://jakub-rzadzki.dev/" target="_blank">
  <img src="https://img.shields.io/badge/Portfolio-Visit_My_Site-080b0f?style=for-the-badge&logo=react&logoColor=61DAFB&labelColor=1a1a2e" alt="Portfolio" />
</a>
&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/jakub-r%C4%85dzki-35b6413a0/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
 
</div>
 
---
 
<div align="center">
  <sub><b>Kraków, Poland</b></sub>
</div>
 
