# DevOpsFlow – Automated CI/CD Deployment Portal

**DevOpsFlow** is a college mini-project designed to provide a clean, intuitive web portal for visualizing and managing automated CI/CD workflows, build pipelines, deployment histories, and team operations.

## Objectives

- Provide a unified web interface to monitor CI/CD pipelines and deployment statuses.
- Demonstrate modern, lightweight front-end engineering using pure web standards without heavy frameworks.
- Establish automated repository verification using GitHub Actions on every push and pull request to `main`.
- Maintain a clean, modular project structure suitable for collaborative team development.

## Planned Features

- **Portal Home (`index.html`)**: Overview of DevOpsFlow, quick navigation, and system summary.
- **Operations Dashboard (`dashboard.html`)**: High-level metrics, build health indicators, and recent activity feed.
- **CI/CD Pipeline Viewer (`pipeline.html`)**: Visual stage-by-stage breakdown (Build, Test, Security Scan, Deploy).
- **Deployments Tracker (`deployments.html`)**: Environment deployment logs, release versions, and rollback status tracking.
- **Team & Roles (`team.html`)**: Project contributors, DevOps roles, and ownership overview.

## Project Structure

```text
DevOpsFlow/
├── index.html
├── dashboard.html
├── pipeline.html
├── deployments.html
├── team.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/
├── .github/
│   └── workflows/
│       └── ci.yml
├── README.md
└── .gitignore
```

## Technology Stack

- **HTML5** – Semantic page structure across all portal views
- **CSS3** – Shared responsive global styling (`css/style.css`)
- **Vanilla JavaScript (ES6+, Strict Mode)** – Shared client-side interactivity (`js/script.js`)
- **GitHub Actions** – Continuous Integration workflow (`.github/workflows/ci.yml`)

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/aviral739/DevOpsFlow.git
   ```
2. Open `index.html` directly in any modern web browser or serve the directory with a static file server.
