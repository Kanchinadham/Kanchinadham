# Hi, I’m Skanchinadham 👋

I’m a software engineer with 3–4 years of experience. I build backend services in Java and monitoring tools in Python. My recent projects explore three parts of incident response — spotting a problem, investigating it and tracking it through resolution.

## Featured projects

| Source code | What you can try | Live demo |
| --- | --- | --- |
| [Live System Monitor](https://github.com/Kanchinadham/live-system-monitor) | Stream CPU load, memory and disk usage from a Linux host to a browser using Python and Server-Sent Events. | [Dashboard](https://live-system-monitor-23bg.onrender.com/) · [Health](https://live-system-monitor-23bg.onrender.com/health) |
| [Incident Tracker API](https://github.com/Kanchinadham/incident-tracker-api) | Create, track and resolve incidents through a Java REST API that validates severity and status. | [API](https://incident-tracker-api-ehh1.onrender.com/incidents) · [Health](https://incident-tracker-api-ehh1.onrender.com/health) |
| [AI DevOps Agent](https://github.com/Kanchinadham/ai-devops-agent) | Check service health, flag unusual response times and run read-only diagnostics with Python. | [Dashboard](https://ai-devops-agent-zzl3.onrender.com/) · [Health](https://ai-devops-agent-zzl3.onrender.com/health) |

> **Demo notes**  
> The demos run on Render in Singapore. After inactivity, the first request can take a minute or more. Use sample data only in the incident API. Its records are shared, temporary and stored in memory.

The monitor shows metrics from its hosting environment. The agent dashboard shows which features are active. Scheduled checks require an always-on host and a configured interval. Optional OpenAI analysis requires an API key.

## Tools I use

- **Development** — Java, Python, SQL, Git and Linux
- **Infrastructure** — Docker, Kubernetes, AWS and GitHub Actions

## Build and deployment

GitHub Actions builds the containers and runs smoke tests before deployment to Render. The monitor and incident API also include Kubernetes manifests and AWS ECS Fargate templates for deployments outside Render.

| Project | Deployment guide | Build status |
| --- | --- | --- |
| Live System Monitor | [Docker, Kubernetes & AWS](https://github.com/Kanchinadham/live-system-monitor/blob/main/DEPLOYMENT.md) | [![CI](https://github.com/Kanchinadham/live-system-monitor/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/Kanchinadham/live-system-monitor/actions/workflows/ci-cd.yml) |
| Incident Tracker API | [Docker, Kubernetes & AWS](https://github.com/Kanchinadham/incident-tracker-api/blob/main/DEPLOYMENT.md) | [![CI](https://github.com/Kanchinadham/incident-tracker-api/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/Kanchinadham/incident-tracker-api/actions/workflows/ci-cd.yml) |
| AI DevOps Agent | [Docker & Render](https://github.com/Kanchinadham/ai-devops-agent#deployment) | [![CI](https://github.com/Kanchinadham/ai-devops-agent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Kanchinadham/ai-devops-agent/actions/workflows/ci.yml) |
