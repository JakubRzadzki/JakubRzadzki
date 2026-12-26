<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Jakub Rządzki, AI and Data Engineer. Pixel-art Kraków at night: a hooded coder on a rooftop, St. Mary’s Basilica, Wawel Castle and the Wawel dragon breathing fire." />
</p>

I build **AI agents on AWS** and the **data platforms** that feed them. I do it at SII Poland, while studying Computer Science in Computer Engineering at Cracow University of Technology. I learn by building, so everything below is a working system.

<p align="center">
  <img src="./assets/sheet.svg" width="100%" alt="Character sheet. Class: AI and Data Engineer. Guild: SII Poland. School: Cracow University of Technology. Home: Kraków, Poland. Trophies: Claude Certified Developer – Foundations; Red Hat System Administration I (course); INF.02 and INF.03 (state IT exams)." />
</p>

<h2><img src="./assets/h-work.svg" height="32" alt="What I do" /></h2>

<p align="center">
  <img src="./assets/work.svg" width="100%" alt="A factory in the clouds: raw data goes through bronze, silver and gold machines and reaches an AI agent, a robot that answers with it." />
</p>

- **Agents:** built with Strands Agents, shipped as container images to Amazon Bedrock AgentCore, models behind LiteLLM, tools over MCP. Developers and non-technical colleagues use them in their daily work.
- **Data:** delta-load ETL in Python, PostgreSQL and AWS Lambda, PySpark jobs, and moving sources into a medallion lakehouse.
- **Costs:** dashboards that show what our tools really cost. I combine GitHub costs with AWS CUR 2.0 and charge them back to the right projects, so no złoty, euro or dollar slips away.
- **Backend and ops:** APIs in FastAPI, Django and Spring Boot, Docker, GitHub Actions, and Grafana dashboards that show when something breaks.

<h2><img src="./assets/h-projects.svg" height="32" alt="Projects" /></h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JakubRzadzki/Local-RAG-System"><img src="./assets/p-rag.svg" width="100%" alt="A llama in glasses reads documents and types an answer with source markers" /></a>
      <br/><b><a href="https://github.com/JakubRzadzki/Local-RAG-System">Local RAG System</a></b>
      <br/>Chat with your own documents, 100% locally. Answers stream in with the exact sources they came from. The RAG pipeline is written from scratch.
      <br/><sub>Python · FastAPI · React · pgvector · Ollama · Docker</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JakubRzadzki/NO_HANDS"><img src="./assets/p-hands.svg" width="100%" alt="A webcam tracks a hand and the cursor on the screen follows it" /></a>
      <br/><b><a href="https://github.com/JakubRzadzki/NO_HANDS">NO_HANDS</a></b>
      <br/>Control a computer with your hand, eyes or head through an ordinary webcam. Made for people who can’t, or don’t want to, use a mouse.
      <br/><sub>Python · MediaPipe · pynput · pytest · mypy</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JakubRzadzki/visual_algo"><img src="./assets/p-edvr.svg" width="100%" alt="Heapsort drawn as a tree and as bars" /></a>
      <br/><b><a href="https://github.com/JakubRzadzki/visual_algo">EDVR Algorithm Visualizer</a></b>
      <br/>Run an algorithm in a sandbox and watch every step. University project, built and defended with a course partner.
      <br/><sub>Go · Gin · React · TypeScript · Docker</sub>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/p-hotel.svg" width="100%" alt="Two guests want the last room, one of them gets a 409" />
      <br/><b>Hotel Booking System</b>
      <br/>Two guests, one room left, same second. Booking backend that handles the race, with JWT auth.
      <br/><sub>Java · Spring Boot · Spring Security · Docker</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JakubRzadzki/colloq"><img src="./assets/p-colloq.svg" width="100%" alt="Student notes on a cork board, the best one climbs to first place" /></a>
      <br/><b><a href="https://github.com/JakubRzadzki/colloq">Colloq</a></b>
      <br/>Note sharing for students: ranking, versions and reviews, so the good notes rise to the top.
      <br/><sub>FastAPI · React · TypeScript · PostgreSQL</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JakubRzadzki/Rubik_cube"><img src="./assets/p-cube.svg" width="100%" alt="A 3D Rubik’s Cube solving itself" /></a>
      <br/><b><a href="https://github.com/JakubRzadzki/Rubik_cube">Rubik’s Cube</a></b>
      <br/>A 3D cube you can grab and turn with the mouse. A side project to stay close to C++.
      <br/><sub>C++17 · Raylib</sub>
    </td>
  </tr>
</table>

<h2><img src="./assets/h-stack.svg" height="32" alt="Inventory" /></h2>

<table>
  <tr>
    <td><b>AI and agents</b></td>
    <td><img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ArtificialIntelligence/Bedrock.png" height="34" alt="Amazon Bedrock" title="Amazon Bedrock" />&nbsp; <img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ArtificialIntelligence/BedrockAgentCore.png" height="34" alt="Bedrock AgentCore" title="Bedrock AgentCore" />&nbsp; <img src="https://raw.githubusercontent.com/strands-agents/docs/main/site/public/favicon.svg" height="34" alt="Strands Agents" title="Strands Agents" />&nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/logo_monogram_dark.png" /><img src="https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/logo_monogram.png" height="34" alt="LiteLLM" title="LiteLLM" /></picture>&nbsp; <img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-svg/icons/langchain-color.svg" height="34" alt="LangChain" title="LangChain" />&nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/dark/mcp.png" /><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/light/mcp.png" height="34" alt="MCP" title="MCP" /></picture>&nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/dark/ollama.png" /><img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-png/light/ollama.png" height="34" alt="Ollama" title="Ollama" /></picture>&nbsp; <img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-svg/icons/claudecode-color.svg" height="34" alt="Claude Code" title="Claude Code" /><br/><sub>Amazon Bedrock · Bedrock AgentCore · Strands Agents · LiteLLM · LangChain · MCP · Ollama · Claude Code</sub></td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/python.png" height="34" alt="Python" title="Python" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/java.png" height="34" alt="Java" title="Java" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/c%2B%2B.png" height="34" alt="C++" title="C++" /><br/><sub>Python · Java · C++</sub></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/fastapi.png" height="34" alt="FastAPI" title="FastAPI" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/django.png" height="34" alt="Django" title="Django" />&nbsp; <img src="https://skillicons.dev/icons?i=spring" height="34" alt="Spring Boot" title="Spring Boot" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/rest.png" height="34" alt="REST" title="REST" />&nbsp; <img src="https://cdn.simpleicons.org/sqlalchemy/D71F00" height="34" alt="SQLAlchemy" title="SQLAlchemy" />&nbsp; <img src="https://cdn.simpleicons.org/pydantic/E92063" height="34" alt="Pydantic" title="Pydantic" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/pytest.png" height="34" alt="pytest" title="pytest" /><br/><sub>FastAPI · Django · Spring Boot · REST · SQLAlchemy · Pydantic · pytest</sub></td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/apache-spark.svg" height="34" alt="PySpark" title="PySpark" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/pandas.png" height="34" alt="Pandas" title="Pandas" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/numpy.png" height="34" alt="NumPy" title="NumPy" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/postgresql.png" height="34" alt="PostgreSQL" title="PostgreSQL" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/mysql.png" height="34" alt="MySQL" title="MySQL" />&nbsp; <img src="https://cdn.simpleicons.org/mariadb/003545/7fb4dc" height="34" alt="MariaDB" title="MariaDB" />&nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="34" alt="SQL Server" title="SQL Server" />&nbsp; <img src="https://cdn.simpleicons.org/sqlite/003B57/7fb4dc" height="34" alt="SQLite" title="SQLite" /><br/><sub>PySpark · Pandas · NumPy · PostgreSQL · MySQL · MariaDB · SQL Server · SQLite</sub></td>
  </tr>
  <tr>
    <td><b>AWS</b></td>
    <td><img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-s3.svg" height="34" alt="S3" title="S3" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-lambda.svg" height="34" alt="Lambda" title="Lambda" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-glue.svg" height="34" alt="Glue" title="Glue" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-athena.svg" height="34" alt="Athena" title="Athena" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-eventbridge.svg" height="34" alt="EventBridge" title="EventBridge" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-step-functions.svg" height="34" alt="Step Functions" title="Step Functions" />&nbsp; <img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/aws-ec2.svg" height="34" alt="EC2" title="EC2" />&nbsp; <img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/Containers/ElasticContainerRegistry.png" height="34" alt="ECR" title="ECR" />&nbsp; <img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/ManagementGovernance/CloudWatch.png" height="34" alt="CloudWatch" title="CloudWatch" />&nbsp; <img src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/main/dist/Database/Neptune.png" height="34" alt="Amazon Neptune" title="Amazon Neptune" /><br/><sub>S3 · Lambda · Glue · Athena · EventBridge · Step Functions · EC2 · ECR · CloudWatch · Amazon Neptune</sub></td>
  </tr>
  <tr>
    <td><b>Ops</b></td>
    <td><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/docker.png" height="34" alt="Docker" title="Docker" />&nbsp; <img src="https://skillicons.dev/icons?i=githubactions" height="34" alt="GitHub Actions" title="GitHub Actions" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/grafana.png" height="34" alt="Grafana" title="Grafana" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/git.png" height="34" alt="Git" title="Git" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/linux.png" height="34" alt="Linux" title="Linux" /><br/><sub>Docker · GitHub Actions · Grafana · Git · Linux</sub></td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td><img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/react.png" height="34" alt="React" title="React" />&nbsp; <img src="https://cdn.simpleicons.org/tailwindcss/38B2AC" height="34" alt="TailwindCSS" title="TailwindCSS" />&nbsp; <img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/vite.png" height="34" alt="Vite" title="Vite" /><br/><sub>React · TailwindCSS · Vite</sub></td>
  </tr>
</table>

<h2><img src="./assets/h-offduty.svg" height="32" alt="Off duty" /></h2>

<p align="center">
  <img src="./assets/garage.svg" width="100%" alt="A home gym at night: a swinging heavy bag, boxing gloves and a loaded barbell, and next to it a hooded player in an armchair with a gamepad, playing a knight-by-the-campfire game on an old TV." />
</p>

K1 kickboxing, the gym and story-driven games. I’ve played every Soulsborne, and it turns out to be good training for debugging.

<h2><img src="./assets/h-activity.svg" height="32" alt="Activity" /></h2>

<p align="center">
  <a href="https://github.com/JakubRzadzki"><img src="https://streak-stats.demolab.com/?user=jakubrzadzki&background=111a33&border=96473a&stroke=96473a&ring=f0b541&fire=ff7a2f&currStreakNum=f6e7c8&sideNums=f6e7c8&currStreakLabel=f0b541&sideLabels=5fae98&dates=a9c2bd&border_radius=0" alt="GitHub streak" /></a>
</p>
<p align="center">
  <a href="https://github.com/JakubRzadzki"><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jakubrzadzki&theme=github_dark" width="95%" alt="Contribution graph" /></a>
</p>

<p align="center">
  <a href="https://jakubrzadzki.github.io/portfolio_website/"><img src="./assets/b-portfolio.svg" height="48" alt="Portfolio" /></a>
  &nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/jakub-r%C4%85dzki-35b6413a0/"><img src="./assets/b-linkedin.svg" height="48" alt="LinkedIn" /></a>
</p>
