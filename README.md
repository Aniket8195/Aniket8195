<h1 align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&amp;height=205&amp;color=0:070A14,42:132443,67:145663,100:1D1638&amp;text=ANIKET%20PATIL&amp;fontColor=E1FFF9&amp;fontSize=74&amp;fontFamily=monospace&amp;fontAlignY=50&amp;animation=fadeIn" alt="Aniket Patil" width="100%">
</h1>

<p align="center"><strong>Full Stack Developer</strong> · Pune, India</p>

<p align="center"><kbd>aniket@dev: ~</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3300&amp;pause=410&amp;color=77E8CE&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=%24+whoami+%E2%86%92+full-stack+developer;%24+stack+%E2%86%92+Next.js+%2B+Spring+Boot;%24+cloud+%E2%86%92+AWS+%2B+GitHub+Actions" alt="Terminal readout cycling through my role, web stack, and cloud tools">
</p>

<p align="center">
  <a href="#selected-projects">Projects</a>
  · <a href="#employment-journey">Journey</a>
  · <a href="#tech-stack">Stack</a>
  <br>
  <a href="https://www.linkedin.com/in/aniket-patil-578244228">LinkedIn</a>
  · <a href="https://leetcode.com/u/Aniket9518/">LeetCode</a>
  · <a href="https://github.com/Aniket8195?tab=repositories">Repositories</a>
</p>

I’m a software consultant at **Coforge**, building customer-facing web applications with **Next.js** and **Spring Boot**. I also built a proof of concept that lets business users query databases in plain English using AWS Bedrock and retrieval-augmented generation.

## Selected projects

### [BrowseMind](https://github.com/Aniket8195/BrowseMind)

<p align="center"><kbd>Chrome extension · BrowseMind</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3600&amp;pause=410&amp;color=A9BCFF&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=Chrome+%E2%86%92+capture+browsing+history;pgvector+%E2%86%92+find+relevant+pages;Ollama+%E2%86%92+answer+with+citations" alt="BrowseMind flow: Chrome capture, pgvector search, and answers with citations">
</p>

A local-first Chrome extension and web app that lets you search your browsing history and ask questions about the pages you’ve visited. It stores activity in IndexedDB and uses Ollama and Supabase pgvector to retrieve relevant pages and cite them in answers.

`Next.js` · `Chrome Manifest V3` · `IndexedDB` · `Ollama` · `pgvector`

<details>
<summary><strong>Trace a BrowseMind query</strong></summary>

```mermaid
flowchart TD
    accTitle: BrowseMind browsing history and question flow
    Chrome["Chrome extension"] -->|captures history| Local[("IndexedDB")]
    Local -.->|periodic sync| Index[("Supabase pgvector")]
    App["Next.js app"] query@-->|semantic search| Index
    Index context@-->|relevant pages| App
    App -->|sends prompt with context| Model["Ollama"]
    Model answer@-->|answer with citations| App

    query@{ animation: slow }
    context@{ animation: slow }
    answer@{ animation: slow }
    classDef browser fill:#142039,stroke:#a9bcff,color:#f4f7ff
    classDef data fill:#12312f,stroke:#77e8ce,color:#edfffa
    class Chrome,App browser
    class Local,Index,Model data
```

</details>

### StudyWiz

<p align="center"><kbd>React web app · StudyWiz</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3600&amp;pause=410&amp;color=77E8CE&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=React+%E2%86%92+browse+study+rooms;API+gateway+%E2%86%92+route+requests;Eureka+%E2%86%92+discover+services" alt="StudyWiz flow: React study rooms, API gateway routing, and Eureka discovery">
</p>

A study-room platform for finding study partners and joining public or private rooms. Its backend includes room, user, and video services, an API gateway, and Eureka for service discovery.

`React` · `Java` · `Spring Boot` · `Spring Cloud`

[Backend](https://github.com/Aniket8195/StudyWiz) · [Frontend](https://github.com/Aniket8195/StudyWizApp)

<details>
<summary><strong>Trace a StudyWiz request</strong></summary>

```mermaid
flowchart TD
    accTitle: StudyWiz request routing and service discovery
    UI["React web app"] request@-->|room request| Gateway["Spring Cloud Gateway"]
    Gateway route@-->|routes requests| Services
    Gateway -.->|discovers instances| Eureka["Eureka registry"]
    Services -.->|register instances| Eureka
    subgraph Services["Spring Boot services"]
        Rooms["Rooms"]
        Users["Users"]
        Video["Video"]
    end

    request@{ animation: slow }
    route@{ animation: slow }
    classDef web fill:#142039,stroke:#a9bcff,color:#f4f7ff
    classDef service fill:#12312f,stroke:#77e8ce,color:#edfffa
    class UI web
    class Gateway,Rooms,Users,Video,Eureka service
```

</details>

## Employment journey

<p align="center"><kbd>aniket@dev: ~/career $ git log --reverse</kbd><br>
  <img width="520" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=22&amp;duration=1650&amp;pause=350&amp;color=77E8CE&amp;background=0B1321&amp;width=520&amp;height=118&amp;multiline=true&amp;groups=3,3,3&amp;lines=01++INTELLICURIA;++++Dec+2024+%E2%80%93+Mar+2025;++++Full+Stack+Developer+Intern;02++PRANACHAIN;++++Mar+2025+%E2%80%93+Aug+2025;++++Software+Engineer+Intern;03++COFORGE;++++Aug+2025+%E2%80%93+Present;++++Software+Consultant" alt="Career timeline: Intellicuria, full stack developer intern from December 2024 to March 2025. PranaChain, software engineer intern from March to August 2025. Coforge, software consultant since August 2025.">
</p>

<details>
<summary><strong>View roles and highlights</strong></summary>

| Company | Dates | Role and work |
| :--- | :--- | :--- |
| Intellicuria | Dec 2024 – Mar 2025 | **Full Stack Developer Intern** · Built features for Clinisio with React, Node.js, and TypeScript. |
| PranaChain | Mar 2025 – Aug 2025 | **Software Engineer Intern** · Built a React and TypeScript frontend and automated AWS deployments with GitHub Actions. |
| Coforge | Aug 2025 – Present | **Software Consultant** · Worked on customer-facing Next.js and Spring Boot applications and prototyped natural-language database queries with AWS Bedrock. |

</details>

## Tech stack

![TypeScript, React, Next.js, Java, Spring, PostgreSQL, AWS, and Docker](https://skillicons.dev/icons?i=ts,react,nextjs,java,spring,postgres,aws,docker&perline=8)

| Area | Tools |
| :--- | :--- |
| Frontend | React, Next.js, TypeScript |
| Backend | Java, Spring Boot, Node.js, Express |
| Data & AI | PostgreSQL, MongoDB, pgvector, AWS Bedrock, Ollama |
| Cloud & delivery | AWS, Docker, Kubernetes, GitHub Actions |

**AWS Certified Developer – Associate** · **500+ data structures and algorithms problems solved**

<p align="center">
  <a href="https://www.linkedin.com/in/aniket-patil-578244228"><img src="https://capsule-render.vercel.app/api?type=rect&amp;section=footer&amp;height=76&amp;color=0:070A14,52:132443,100:125B66&amp;text=OPEN%20TO%20COLLABORATE&amp;fontColor=A5FFED&amp;fontSize=27&amp;fontFamily=monospace&amp;fontAlignY=58&amp;animation=twinkling" alt="Connect with Aniket on LinkedIn to collaborate" width="100%"></a>
</p>

<p align="center">Spring Boot · React · AWS</p>
