<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:05050A,35:0F172A,75:1E1B4B,100:0284C7&height=210&section=header&text=M%20J&fontSize=58&fontColor=F8FAFC&fontAlignY=42&desc=SYSTEMS%20%E2%97%87%20ARCHITECTURE%20%E2%97%87%20CLOUD&descAlignY=66&descSize=13&animation=fadeIn" width="100%" alt="MJ Abstract Header"/>
</div>

<div align="center">
  <a href="https://iammjdev.vercel.app/">
    <img src="https://img.shields.io/badge/PORTFOLIO-05050A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio"/>
  </a>
  &nbsp;
  <a href="mailto:thinaphat.u@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-05050A?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/thinaphat-unardngarm-b48019341">
    <img src="https://img.shields.io/badge/LINKEDIN-05050A?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn"/>
  </a>
</div>

<br/>

<div align="center">
  <sub>
    Full-stack developer focused on <strong>web systems</strong> and <strong>cloud architecture</strong>.<br/>
    Building <strong>distributed, high-concurrency backends</strong> and the <strong>real-time frontends</strong> that sit on top of them<br/>
    — while exploring <strong>cloud infrastructure</strong> and <strong>AI integration</strong>.
  </sub>
</div>

<br/>

<div align="center">
  <table>
    <tr>
      <td width="33%" align="center" valign="top">
        <sub>◈ &nbsp; I N T E R F A C E</sub><br/><br/>
        <strong>Real-Time Frontends</strong><br/>
        <sub>Next.js · React · TypeScript</sub><br/>
        <sub>SSE · Zustand · Tailwind CSS</sub>
      </td>
      <td width="33%" align="center" valign="top">
        <sub>◈ &nbsp; E N G I N E</sub><br/><br/>
        <strong>Distributed Backends</strong><br/>
        <sub>Go (Fiber) · gRPC · Temporal</sub><br/>
        <sub>Microservices · Saga · Event-Driven</sub>
      </td>
      <td width="33%" align="center" valign="top">
        <sub>◈ &nbsp; F A B R I C</sub><br/><br/>
        <strong>Data &amp; Cloud</strong><br/>
        <sub>PostgreSQL · Redis · Kafka · NATS</sub><br/>
        <sub>Docker · OpenTelemetry · CI/CD</sub>
      </td>
    </tr>
  </table>
</div>

<br/>

---

<div align="center">
  <h3>✦ &nbsp; SELECTED WORKS &nbsp; ✦</h3>
</div>

<br/>

### `I.` CraftNode — Distributed Microservices Platform
<sub>`Private Repository` · Full-Stack Cloud &amp; Game-Hosting Infrastructure</sub>

```mermaid
flowchart LR
    A[Next.js<br/>Storefront & Panel] -->|gRPC / REST| B[Go Microservices<br/>Core Platform]
    B -->|Workflows| C[Temporal<br/>Saga & Compensation]
    B -.->|Traces & Metrics| D[OpenTelemetry<br/>Observability]
```

> Full-stack microservices platform engineered for resilient, distributed workflows — featuring **Go services communicating over gRPC**, **Temporal** for durable Saga orchestration with automated failure compensation, full **OpenTelemetry** observability, and **90+ automated tests** paired with a modern **Next.js** frontend.

<p>
  <img src="https://img.shields.io/badge/Go-09090B?style=flat-square&logo=go&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/gRPC-09090B?style=flat-square&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/Temporal-09090B?style=flat-square&logo=temporal&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/OpenTelemetry-09090B?style=flat-square&logo=opentelemetry&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/Next.js-09090B?style=flat-square&logo=nextdotjs&logoColor=38BDF8"/>
</p>

<br/>

<table>
  <tr>
    <td width="50%" valign="top">

#### `II.` [LuxAPI](https://github.com/Nova-Co/LuxAPI)
<sub>Kotlin Developer API for Cobblemon</sub>

Wraps Cobblemon's internals — storage, spawning, battles, dialogue, and NPCs — behind a small, ergonomic, well-documented layer so mod developers can build on **Fabric** and **NeoForge** without reverse-engineering source code.

<p>
  <img src="https://img.shields.io/badge/Kotlin-09090B?style=flat-square&logo=kotlin&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/Fabric-09090B?style=flat-square&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/NeoForge-09090B?style=flat-square&logoColor=38BDF8"/>
</p>

</td>
    <td width="50%" valign="top">

#### `III.` [Cobblemon-Boilerplate](https://github.com/iammjdev/Cobblemon-Boilerplate)
<sub>Cross-Loader Mod Template</sub>

Production-ready template for Cobblemon mods running on both **Fabric** and **NeoForge** from one codebase — featuring `CustomPacketPayload` networking, JSON config out of the box, Brigadier commands, and Kotlin-to-Java event interop.

<p>
  <img src="https://img.shields.io/badge/Java-09090B?style=flat-square&logo=openjdk&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/Gradle-09090B?style=flat-square&logo=gradle&logoColor=38BDF8"/>
</p>

</td>
  </tr>
</table>

<br/>

#### ✦ Experimental &amp; R&amp;D

<table>
  <tr>
    <td width="100%" valign="top">
      <strong><a href="https://github.com/iammjdev/ticketpulse-backend">TicketPulse</a></strong> — <em>High-Concurrency Flash-Sale Architecture Experiment</em> &nbsp;<sub>(R&amp;D Only · Not Deployed)</sub><br/><br/>
      <sub>
        An architectural proof-of-concept exploring <strong>zero-overselling</strong> under flash-sale spikes using atomic <strong>Redis Lua</strong> inventory locks, real-time virtual queueing via <strong>Redis ZSETs + SSE</strong>, and eventual-consistency order persistence through <strong>Kafka (KRaft)</strong> &amp; <strong>PostgreSQL</strong> (benchmarked at <code>5,800+ RPS</code> with k6), paired with a <a href="https://github.com/iammjdev/ticketpulse-frontend">Next.js 15 / React 19</a> client. Built purely for systems experimentation with no plans for production release.
      </sub><br/><br/>
      <img src="https://img.shields.io/badge/Go-0F172A?style=flat-square&logo=go&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Redis-0F172A?style=flat-square&logo=redis&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Apache%20Kafka-0F172A?style=flat-square&logo=apachekafka&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/PostgreSQL-0F172A?style=flat-square&logo=postgresql&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Next.js%2015-0F172A?style=flat-square&logo=nextdotjs&logoColor=94A3B8"/>
    </td>
  </tr>
</table>

<br/>

---

<div align="center">
  <h3>✦ &nbsp; TECHNOLOGY STACK &nbsp; ✦</h3>
  <sub>
    <img src="https://img.shields.io/badge/-Core%20Stack-1E1B4B?style=flat-square"/>
    &nbsp;
    <img src="https://img.shields.io/badge/-Familiar%20%26%20Exploring-0F172A?style=flat-square"/>
  </sub>
</div>

<br/>

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; F R O N T E N D &nbsp; &amp; &nbsp; U I</sub><br/><br/>
      <img src="https://img.shields.io/badge/React-1E1B4B?style=flat-square&logo=react&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/TypeScript-1E1B4B?style=flat-square&logo=typescript&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Next.js-1E1B4B?style=flat-square&logo=nextdotjs&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Tailwind%20CSS-1E1B4B?style=flat-square&logo=tailwindcss&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Zustand-1E1B4B?style=flat-square&logoColor=38BDF8"/>
    </td>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; B A C K E N D &nbsp; &amp; &nbsp; M I C R O S E R V I C E S</sub><br/><br/>
      <img src="https://img.shields.io/badge/Go%20(Fiber)-1E1B4B?style=flat-square&logo=go&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/gRPC-1E1B4B?style=flat-square&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Temporal-1E1B4B?style=flat-square&logo=temporal&logoColor=38BDF8"/>
      <br/>
      <img src="https://img.shields.io/badge/Java%20(Spring%20Boot)-0F172A?style=flat-square&logo=springboot&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Node.js%20(NestJS)-0F172A?style=flat-square&logo=nestjs&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/tRPC-0F172A?style=flat-square&logo=trpc&logoColor=94A3B8"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; D A T A &nbsp; &amp; &nbsp; E V E N T &nbsp; S T R E A M I N G</sub><br/><br/>
      <img src="https://img.shields.io/badge/PostgreSQL%20(RLS)-1E1B4B?style=flat-square&logo=postgresql&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Redis-1E1B4B?style=flat-square&logo=redis&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Kafka-1E1B4B?style=flat-square&logo=apachekafka&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/NATS-1E1B4B?style=flat-square&logo=natsdotio&logoColor=38BDF8"/>
      <br/>
      <img src="https://img.shields.io/badge/MySQL-0F172A?style=flat-square&logo=mysql&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/MongoDB-0F172A?style=flat-square&logo=mongodb&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Supabase-0F172A?style=flat-square&logo=supabase&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/RabbitMQ-0F172A?style=flat-square&logo=rabbitmq&logoColor=94A3B8"/>
    </td>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; C L O U D , &nbsp; I N F R A &nbsp; &amp; &nbsp; E D G E</sub><br/><br/>
      <img src="https://img.shields.io/badge/Docker-1E1B4B?style=flat-square&logo=docker&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Vercel-1E1B4B?style=flat-square&logo=vercel&logoColor=38BDF8"/>
      <br/>
      <img src="https://img.shields.io/badge/AWS%20%2F%20GCP-0F172A?style=flat-square&logo=googlecloud&logoColor=94A3B8"/>
      <img src="https://img.shields.io/badge/Kubernetes-0F172A?style=flat-square&logo=kubernetes&logoColor=94A3B8"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; A I &nbsp; &amp; &nbsp; I N T E L L I G E N T &nbsp; S Y S T E M S</sub><br/><br/>
      <img src="https://img.shields.io/badge/Claude%20%2F%20Gemini%20API-1E1B4B?style=flat-square&logo=anthropic&logoColor=38BDF8"/>
      <br/>
      <img src="https://img.shields.io/badge/Vector%20DB%20(Milvus%2Fpgvector)-0F172A?style=flat-square&logoColor=94A3B8"/>
    </td>
    <td width="50%" valign="top">
      <sub>◇ &nbsp; O B S E R V A B I L I T Y , &nbsp; C I / C D &nbsp; &amp; &nbsp; Q A</sub><br/><br/>
      <img src="https://img.shields.io/badge/OpenTelemetry-1E1B4B?style=flat-square&logo=opentelemetry&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Git%20%26%20GitHub-1E1B4B?style=flat-square&logo=git&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/GitHub%20Actions-1E1B4B?style=flat-square&logo=githubactions&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Playwright%20(E2E)-1E1B4B?style=flat-square&logo=playwright&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Vitest-1E1B4B?style=flat-square&logo=vitest&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Postman-1E1B4B?style=flat-square&logo=postman&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/k6%20(Performance)-1E1B4B?style=flat-square&logo=k6&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/pnpm%20%2F%20Turborepo-1E1B4B?style=flat-square&logo=turborepo&logoColor=38BDF8"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <sub>◇ &nbsp; J V M &nbsp; &amp; &nbsp; M O D D I N G &nbsp; E C O S Y S T E M</sub><br/><br/>
      <img src="https://img.shields.io/badge/Kotlin-1E1B4B?style=flat-square&logo=kotlin&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Java-1E1B4B?style=flat-square&logo=openjdk&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Gradle-1E1B4B?style=flat-square&logo=gradle&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/Fabric-1E1B4B?style=flat-square&logoColor=38BDF8"/>
      <img src="https://img.shields.io/badge/NeoForge-1E1B4B?style=flat-square&logoColor=38BDF8"/>
    </td>
  </tr>
</table>

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,40:1E1B4B,100:05050A&height=90&section=footer" width="100%" alt="MJ Abstract Footer"/>
</div>
