<h1 align="center">I'm Eden Viner</h1>
<!-- <h3 align="center">B.Sc. in Computer Science</h3> -->

### 👨‍💻 About Me

I'm a Computer Science graduate with a strong interest in **software engineering, backend development, and system design**.

I enjoy building **scalable backend systems, distributed services, and infrastructure-oriented applications** that process data in real time and expose clean APIs.

My projects focus on designing **production-style architectures**, integrating modern technologies, and solving practical engineering problems.

Currently I’m working on **TaskForge – a distributed task execution platform** designed to coordinate workers, manage asynchronous workloads, and execute tasks across distributed systems, featuring an intelligence layer for dynamic task routing, prioritization, and execution optimization.

I'm actively looking for a **software engineering role in the high-tech industry**.

---

### 🛠 My Skills:
[![My Skills](https://skillicons.dev/icons?i=java,py,cpp,c,js,nodejs,linux,docker,git,github,postgres,mysql,mongodb,html,css,idea,pycharm,powershell,kali,ai&perline=10)](https://skillicons.dev)

---

## 🚀 Featured Project

### Database Monitoring & Security Platform

A platform designed to monitor database traffic through a **reverse proxy layer**, analyze SQL queries in real time, detect suspicious activity using **AI-assisted analysis**, and provide a **system management dashboard** for monitoring, alerting, and operational visibility.

**System Design Highlights**

- Reverse proxy layer for **database query interception**
- AI-based **SQL anomaly detection pipeline**
- Real-time **query traffic monitoring and analysis**
- Operational dashboard for **alerts and query visibility**
- Backend services for **query processing and system coordination**

**System Architecture**

```mermaid
flowchart LR
    Client[Application Client]
    Proxy[Reverse Proxy Layer]
    Analyzer[Query Analysis Engine]
    AI[AI Suspicious Query Detection]
    Backend[Backend Services]
    Dashboard[Monitoring Dashboard]
    DB[(Database)]

    Client --> Proxy
    Proxy --> Analyzer
    Analyzer --> AI
    AI --> Backend
    Backend --> Dashboard
    Proxy --> DB
