<h1 align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&amp;height=205&amp;color=0:070A14,42:132443,67:145663,100:1D1638&amp;text=ANIKET%20PATIL&amp;fontColor=E1FFF9&amp;fontSize=74&amp;fontFamily=monospace&amp;fontAlignY=50&amp;animation=fadeIn" alt="Aniket Patil" width="100%">
</h1>

<p align="center"><strong>Full Stack Developer</strong> · Pune, India</p>

<p align="center"><kbd>aniket@dev: ~</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3300&amp;pause=410&amp;color=77E8CE&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=%24+whoami+%E2%86%92+full-stack+developer;%24+stack+%E2%86%92+Next.js+%2B+Spring+Boot;%24+cloud+%E2%86%92+AWS+%2B+GitHub+Actions" alt="Terminal readout cycling through my role, web stack, and cloud tools">
</p>

<p align="center">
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

### StudyWiz

<p align="center"><kbd>React web app · StudyWiz</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3600&amp;pause=410&amp;color=77E8CE&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=React+%E2%86%92+browse+study+rooms;API+gateway+%E2%86%92+route+requests;Eureka+%E2%86%92+discover+services" alt="StudyWiz flow: React study rooms, API gateway routing, and Eureka discovery">
</p>

A study-room platform for finding study partners and joining public or private rooms. Its backend runs four Spring Boot microservices behind an API gateway, with Eureka for service discovery.

`React` · `Java` · `Spring Boot` · `Spring Cloud`

[Backend](https://github.com/Aniket8195/StudyWiz) · [Frontend](https://github.com/Aniket8195/StudyWizApp)

## AWS & delivery

<p align="center"><kbd>GitHub Actions · AWS frontend delivery</kbd><br>
  <img width="570" src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&amp;size=21&amp;duration=3600&amp;pause=410&amp;color=FFD28A&amp;background=0B1321&amp;center=true&amp;vCenter=true&amp;width=570&amp;height=57&amp;lines=%24+build+%E2%86%92+React+%2B+TypeScript;%24+deploy+%E2%86%92+Amazon+S3;%24+serve+%E2%86%92+CloudFront+over+HTTPS" alt="Frontend delivery stages: build with GitHub Actions, publish to S3, serve through CloudFront">
</p>

A simplified view of the AWS frontend delivery setup I worked with at **PranaChain**.

```mermaid
flowchart LR
    Code["React app"] --> CI["GitHub Actions"]
    CI --> Bucket[("Amazon S3")]
    Bucket --> Edge["CloudFront"]
    Cert["AWS Certificate Manager"] -.-> Edge
    Edge --> Browser["Browser"]

    classDef app fill:#142039,stroke:#8ba8ff,color:#f4f7ff
    classDef aws fill:#302014,stroke:#ffbc65,color:#fff2d9
    class Code,CI,Browser app
    class Bucket,Edge,Cert aws
```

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
  <img src="https://capsule-render.vercel.app/api?type=rect&amp;section=footer&amp;height=76&amp;color=0:070A14,52:132443,100:125B66&amp;text=OPEN%20TO%20COLLABORATE&amp;fontColor=A5FFED&amp;fontSize=27&amp;fontFamily=monospace&amp;fontAlignY=58&amp;animation=twinkling" alt="Open to collaborate" width="100%">
</p>

<p align="center">Spring Boot · React · AWS</p>
