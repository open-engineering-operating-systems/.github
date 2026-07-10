# Open Engineering Operating Systems

Operating systems for engineering applications.

![Open Engineering Operating Systems hero-banner](./hero-banner.png)

Open Engineering Operating Systems is part of the Open Engineering ecosystem.

Its mission is to provide the runtime environments in which engineering applications live, execute, communicate, and evolve.

Where applications define what users experience, operating systems define where those applications run and which capabilities they can rely upon.

An operating system provides a coherent platform that brings together runtimes, infrastructure, services, security, networking, observability, AI capabilities, and lifecycle management into a reusable engineering foundation.

⸻

## Why Operating Systems?

Engineering applications increasingly rely on dozens of technologies:

* Kubernetes
* cloud providers
* messaging platforms
* identity systems
* databases
* AI services
* observability stacks
* storage
* networking
* automation

Managing these independently quickly becomes complex.

An Open Engineering Operating System assembles these capabilities into a reusable platform so application teams can focus on solving domain problems instead of rebuilding infrastructure.

Just as a traditional operating system abstracts hardware, an Open Engineering Operating System abstracts cloud-native infrastructure.

⸻

## Mission

Our mission is to create open operating systems that enable engineering applications to be portable, reproducible, secure, and composable.

Every operating system defines:

* its platform capabilities
* supported runtimes
* infrastructure components
* application model
* deployment model
* lifecycle
* security model
* observability model
* extensibility points

Applications can build upon these foundations without needing to reinvent them.

⸻

## Relationship to the Open Engineering Ecosystem

Open Engineering consists of specialized organizations, each responsible for a distinct layer of the engineering stack.
```
Organization	Responsibility
Open Engineering Elements	Defines reusable engineering building blocks
Open Engineering Stories	Defines reusable story elements
Open Engineering Characters	Defines reusable character elements
Open Engineering Maps	Defines reusable map elements
Open Engineering Rigs	Defines reusable rigs for characters and animation
Open Engineering Applications	Hosts reusable engineering applications
Open Engineering Operating Systems	Hosts reusable operating systems for applications
Open Engineering Runtimes	Hosts reusable runtime technologies used by operating systems
Open Engineering Innovations	Explores future technologies
Open Engineering Continuity	Preserves engineering knowledge over time
```
Each organization owns one concern.

Together they form a composable ecosystem.

⸻

## Relationship with Open Engineering Runtimes

A runtime executes software.

An operating system composes many runtimes into a complete platform.

For example:
```
Application
        │
        ▼
Operating System
        │
 ├── Kubernetes
 ├── Crossplane
 ├── EMQX
 ├── PostgreSQL
 ├── Keycloak
 ├── Prometheus
 ├── OpenTelemetry
 └── ...
```
Open Engineering Runtimes provides the individual technologies.

Open Engineering Operating Systems assembles those technologies into opinionated, reusable platforms.

⸻

## Repository Structure

Each operating system follows the Open Engineering Repository Convention (OERC).

A typical repository contains:
```
source/
    applications/
    capabilities/
    compositions/
    configurations/
    infrastructure/
    policies/
    runtimes/
    services/
    platform.yaml
```
The exact structure is standardized by the Open Engineering Repository Convention.

⸻

## Example Operating Systems

Examples include:

* Open Engineering Operating System
* Into The Blue Operating System
* Code Smell Detective Operating System
* Agility Game Operating System

Each serves a different domain while following the same architectural principles.

⸻

## Guiding Principles

Every operating system should strive to be:

* composable
* cloud-native
* declarative
* reproducible
* observable
* secure by default
* extensible
* open
* reusable
* automation-first

⸻

## Long-Term Vision

We envision a future where creating an engineering platform is as straightforward as selecting an operating system.

Instead of assembling infrastructure from scratch, teams choose an Open Engineering Operating System, deploy it, and immediately gain access to a curated, production-ready platform on which applications can be built and evolved.

Operating systems become reusable engineering products that encapsulate operational knowledge, best practices, and platform architecture, allowing engineering teams to focus on delivering value rather than maintaining infrastructure.

⸻

## Learn More

Open Engineering Operating Systems is one part of the broader Open Engineering ecosystem, where reusable definitions, elements, runtimes, applications, and operating systems come together to create an open, composable engineering platform for the future.
