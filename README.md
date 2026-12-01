<img src="./assets/header.svg" width="100%" alt="Tae-yun Kim — Backend, media infrastructure and open source" />

<p align="center">
  <a href="https://taeyun.blog/">Blog</a>
  &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/tae-yun-kim-851a02304/">LinkedIn</a>
  &nbsp; / &nbsp;
  <a href="https://github.com/3K-PokeClip/PokeClip-mono">PokeClip</a>
  &nbsp; / &nbsp;
  <a href="https://github.com/bluenviron/mediamtx/pulls?q=is%3Apr+author%3Axodbs1021+is%3Amerged">Open-source contributions</a>
</p>

### Hello, I'm Tae-yun.

I work on **backend systems and media infrastructure**, with a focus on authentication, streaming workflows, and failure recovery.

I'm the team lead for **PokeClip**, a three-person project in the AI·SW Maestro program. I make design decisions for the media and infrastructure components, coordinate service contracts, and define how we verify the results. I also contribute fixes to **MediaMTX**, the open-source media server we use.

### Selected work

| Project | What I work on |
| :--- | :--- |
| **[PokeClip](https://github.com/3K-PokeClip/PokeClip-mono)** | A live-stream highlight and clip service. Media ingestion, recording and playback workflows, AWS infrastructure, and access control. **Team project · integration in progress.** |
| **[Spring Boot Board](https://github.com/xodbs1021/kty-board-project)** | A personal Java backend project with session authentication, posts and comments, JPA, and EC2/RDS deployment. Explored request routing and view-count behavior. |

### Awards

**SoftBank Hackathon 2026 · Grand Prize (최우수상, 1st place)** in the finals (Seoul, November 7–8, 2026), with a platform for migrating a running service to another cloud. I worked on the AWS–GCP cross-cloud cutover path.

### Open source · MediaMTX

**7 authored PRs merged** as of December 1, 2026. Contributions:

| Pull request | Change |
| :--- | :--- |
| [#6259](https://github.com/bluenviron/mediamtx/pull/6259) | Logged the failure of every hook command. |
| [#6379](https://github.com/bluenviron/mediamtx/pull/6379) | Limited HTTP request-body logging to the content types already logged in responses. |
| [#6427](https://github.com/bluenviron/mediamtx/pull/6427) | Fixed a shutdown hang after certificate persistence fails. |
| [#6205](https://github.com/bluenviron/mediamtx/pull/6205) | Fixed comparison and sharing of default authentication configuration. |
| [#6154](https://github.com/bluenviron/mediamtx/pull/6154) | Validated HLS segment counts against the selected HLS variant. |
| [#6155](https://github.com/bluenviron/mediamtx/pull/6155) | Corrected external command exit-code reporting on non-Windows platforms. |
| [#6182](https://github.com/bluenviron/mediamtx/pull/6182) | Continued an existing contributor's patch for disabling offline-source recording, and addressed source/configuration reapplication. |

### Engineering notes

I write about design choices, failure cases, and verification limits in my [engineering notes](https://taeyun.blog/posts/0-to-1/portfolio-engineering-notes/) (in Korean).

- [Choosing MediaMTX over building a media server](https://taeyun.blog/posts/0-to-1/pokeclip-mediamtx-build-or-adopt/)
- [Recovering file registration when events are lost](https://taeyun.blog/posts/0-to-1/pokeclip-indexer-recovery-without-events/)
- [CDN caching and access-control measurements](https://taeyun.blog/posts/0-to-1/pokeclip-cdn-cache-auth-measurement/)

### Tools & interests

**Languages** &nbsp; Go · Java · Bash  
**Backend & data** &nbsp; Spring Boot · PostgreSQL · MySQL  
**Infrastructure** &nbsp; AWS · Docker · Linux · GitHub Actions  
**Media** &nbsp; MediaMTX · SRT · LL-HLS · fMP4

I'm particularly interested in turning operational requirements into **shared code, explicit contracts, and reproducible checks**.

<details>
<summary>How I work</summary>

I use AI tools for research, implementation, test execution, and review. My role is to select and confirm requirements, design alternatives, and verification criteria, and to coordinate contracts across services. In PokeClip, the core Spring services, render worker, web client, and OBS integration are primarily implemented by teammates.

</details>
