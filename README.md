<div align="center">

<img src="https://gifsec.com/wp-content/uploads/2022/09/hello-gif-15.gif" height="280" />

# Hi, I'm Mammen 👋
### I trade uptime for sleep, and mostly regret it in the morning.

<a href="https://github.com/mammenmathewz"><img src="https://img.shields.io/badge/github-%2324292e.svg?&style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://x.com/MammenMathewz"><img src="https://img.shields.io/badge/twitter-%2300acee.svg?&style=for-the-badge&logo=twitter&logoColor=white" /></a>
<a href="https://linkedin.com/in/mammen-mathew"><img src="https://img.shields.io/badge/linkedin-%231E77B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://medium.com/@mammen999"><img src="https://img.shields.io/badge/medium-%23000000.svg?&style=for-the-badge&logo=medium&logoColor=white" /></a>

</div>

---

## 🧭 About Me

I was supposed to be a merchant navy officer. Somewhere between learning knots and learning ropes, I found out `epoll()` is more addictive than actual sailing — no seasickness, and the only thing that capsizes is your prod deployment at 2 AM.

Now I'm a **Software Engineer at Singularis Ventures**, working on **Platform, Identity & Infrastructure**. I spend my days convincing three regional Keycloak clusters to agree on who a user is, and my nights convincing myself that "it works on my machine" is a valid production strategy (it is not).

- 🔭 Currently building distributed IAM, multi-region proxies, and fine-grained authorization at **Singularis WoW**
- 🏢 Also building **[Octaview](https://octaview.tech)**, a B2B SaaS recruitment platform — check the org: **[Octaview-b2b on GitHub →](https://github.com/Octaview-b2b)**
- ⚙️ Currently obsessed with: **WireFlow**, a TCP proxy I wrote in raw C because apparently Node.js wasn't punishing me enough
- 📝 I write about the things that broke me, on **[Medium](https://medium.com/@mammen999)**
- ❓ Ask me about auth (Keycloak/OIDC/Cerbos), distributed systems, or why your JWT is 4KB of regret

---

## 🚀 Currently Shipping: WireFlow

> A non-blocking TCP proxy written in C using Linux `epoll`, built from scratch because I wanted to know what nginx does for a living.

Single thread. Zero `malloc` in the hot path. Edge-triggered `epoll` doing the work of what would otherwise be a small army of threads complaining about context switches.

**Architecture at a glance:**
- `epoll` edge-triggered event loop — one thread handles every connection, no drama
- O(1) fd → connection lookup via a direct-indexed `fd_to_conn[]` array
- Non-blocking async upstream connect with `EINPROGRESS` handled properly (not vibes-based)
- 8KB ring buffer per direction per connection — the garbage collector's day off
- `EPOLLOUT`-driven buffer drain — no silently dropped partial writes
- Backpressure: reads pause when the buffer's full, resume on drain
- `TCP_NODELAY` everywhere — Nagle's algorithm was not invited
- `SIGPIPE` ignored — dead peers get handled via `errno`, not a crash log

### 📊 It also happens to be fast

**Baseline throughput** (WSL2, loopback, Python echo backend)

| Concurrent clients | Throughput (req/s) | p50 latency | p99 latency | Errors |
|---|---|---|---|---|
| 1 | 9,173 | 80μs | 852μs | 0 |
| 10 | 17,284 | 475μs | 1,510μs | 0 |
| 50 | 25,100 | 1,320μs | 5,290μs | 0 |
| 100 | 25,012 | 2,223μs | 11,092μs | 0 |

**Break-point test**

| Concurrent clients | Throughput (req/s) | p50 latency | p99 latency | Errors |
|---|---|---|---|---|
| 100 | 9,464 | 5,554μs | 19,730μs | 0 |
| 250 | 9,247 | 9,046μs | 25,562μs | 0 |
| 500 | 8,777 | 9,987μs | 25,514μs | 0 |
| 1,000 | 8,547 | 10,209μs | 26,353μs | 0 |
| 2,000 | 8,659 | 10,673μs | 26,408μs | 0 |
| 5,000 | 8,235 | 10,756μs | 28,724μs | 0 |

**High-load test**

| Concurrent clients | Throughput (req/s) | p50 latency | p99 latency | Errors |
|---|---|---|---|---|
| 5,000 | 10,534 | 3,001μs | 9,560μs | 0 |
| 7,500 | 10,468 | 3,067μs | 9,431μs | 0 |
| 10,000 | 10,328 | 3,150μs | 9,575μs | 0 |
| 12,500 | 10,374 | 3,081μs | 9,639μs | 0 |
| 15,000 | 9,835 | 3,198μs | 10,920μs | 0 |

**Zero connection errors up to 15,000 concurrent clients.** p99 stayed under 11ms across the entire range. The real bottleneck was Python's GIL on the echo backend — WireFlow was just standing there, arms crossed, waiting for it to catch up.

```bash
make && ./build/wireflow
python3 benchmarks/backend.py     # start echo backend
python3 benchmarks/bench.py       # baseline
ulimit -n 65536 && python3 benchmarks/breakpoint2.py   # break-point test
```

**What building it actually taught me:** why `epoll` edge-triggered mode demands you drain to `EAGAIN` or it will silently hate you forever, why `O_NONBLOCK` isn't optional with `EPOLLET`, how proxies bidirectionally map `client_fd ↔ upstream_fd`, why a blocking `accept()` quietly kills your concurrency, how ring buffers survive partial reads/writes without a single `malloc`, and how to actually read a p99 instead of just screenshotting it for a slide.

---

## 🏗️ At Work — Singularis Ventures

Building the platform, identity, and infrastructure layer for **Singularis WoW**:

- **Multi-region IAM** — three regional Keycloak clusters, realm-based tenant isolation, one Security Interface pretending it's all simple
- **Cerbos-backed authorization** — RBAC/ABAC/PBAC over gRPC, because a JWT with your entire permission tree in it is a war crime
- **Zero Trust API Gateway** — JWT validation, rate limiting, structured audit logging
- **Multi-region streaming proxy** — request streams piped end-to-end, GDPR-compliant, constant memory, no buffering entire payloads like some kind of animal
- **Federated schema-driven API** — one endpoint, many regions, no one downstream knows the difference
- **Multi-tenant portfolio platform** — Keycloak for identity, PostgreSQL/Prisma for domain data
- **AI-powered MDM** — vector embeddings + semantic scoring to stop duplicate garbage data from reaching the database
- **LLM resume microservice** — event-driven, IBM Granite-powered, actually understands a resume better than most humans skimming one in six seconds
- **Pluggable storage engine** — provider-agnostic streaming + presigned URLs, EventBridge-driven lifecycle events

---

## 🛠️ Tech Stack

**🔐 Security & IAM**
![Keycloak](https://img.shields.io/badge/keycloak-%23000000.svg?style=for-the-badge&logo=keycloak&logoColor=white) ![OAuth](https://img.shields.io/badge/OAuth2.0-000000?style=for-the-badge&logo=oauth&logoColor=white) ![OIDC](https://img.shields.io/badge/OpenID_Connect-F78C40?style=for-the-badge&logo=openid&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens) ![Cerbos](https://img.shields.io/badge/Cerbos-6E56CF?style=for-the-badge&logoColor=white)

**⚙️ Backend**
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=google&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101) ![Nodemon](https://img.shields.io/badge/NODEMON-%23323330.svg?style=for-the-badge&logo=nodemon&logoColor=%23BBDEAD)

**💻 Languages**
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

**🗄️ Data & Messaging**
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/kafka-%23231F20.svg?style=for-the-badge&logo=apachekafka&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34) ![Firestore](https://img.shields.io/badge/firestore-FFA000?style=for-the-badge&logo=firebase&logoColor=white)

**☁️ Infra & DevOps**
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white) ![Jenkins](https://img.shields.io/badge/jenkins-%232C5263.svg?style=for-the-badge&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=%2300C7B7)

**📈 Observability & Testing**
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/prometheus-%23E6522C.svg?style=for-the-badge&logo=prometheus&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white) ![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

**🎨 Frontend**
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white) ![React Query](https://img.shields.io/badge/-React%20Query-FF4154?style=for-the-badge&logo=react%20query&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) ![MUI](https://img.shields.io/badge/MUI-%230081CB.svg?style=for-the-badge&logo=mui&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![SASS](https://img.shields.io/badge/SASS-hotpink.svg?style=for-the-badge&logo=SASS&logoColor=white) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white) ![Webpack](https://img.shields.io/badge/webpack-%238DD6F9.svg?style=for-the-badge&logo=webpack&logoColor=black)

**🧰 Tools**
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white) ![NPM](https://img.shields.io/badge/NPM-%23CB3837.svg?style=for-the-badge&logo=npm&logoColor=white) ![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=Twilio&logoColor=white)

---

## 📌 Featured Projects

| Project | What it is |
|---|---|
| **[WireFlow](https://github.com/mammenmathewz/WireFlow)** | Non-blocking `epoll`-based TCP proxy in C — 15,000 concurrent clients, zero errors |
| **[Octaview](https://github.com/Octaview-b2b)** | B2B recruitment SaaS — WebRTC interviews, CRDT collaborative code editor, self-managed Judge0 execution cluster |
| **[Loggasm](https://www.npmjs.com/package/loggasm)** | Express logging & error-handling middleware, published on NPM |

---

<div align="center">

![](http://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=mammenmathewz&theme=react)
![](http://github-profile-summary-cards.vercel.app/api/cards/stats?username=mammenmathewz&theme=react)
![](http://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=mammenmathewz&theme=react)
![](http://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=mammenmathewz&theme=react)
![](http://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=mammenmathewz&theme=react&utcOffset=8)

</div>

<div align="center">

*If it's not observable, it's not deployed. If it's not authorized, it's not secure. If it's not documented, it's not my problem past 6 PM.*

</div>


