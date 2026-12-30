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

I trained for the merchant navy and ended up teaching myself to code. I still spend a surprising amount of time figuring out why a port is closed.

I'm Mammen, a **software engineer from Kerala, India**. Curiosity got me into software. My favourite part is still that moment when I go from “I have no idea how this works” to “Wait, I could build this.”

- 🔭 I like digging into distributed systems, identity, and what happens to a request after it leaves your browser.
- 🏢 I built **[Octaview](https://octaview.tech)** so candidates and interviewers could talk, write code together, and run it in the same place. [Explore the repos →](https://github.com/Octaview-b2b)
- 📝 I write about the things that broke, and occasionally broke me, on **[Medium](https://medium.com/@mammen999)**.
- ❓ Ask me about Keycloak, OIDC, Cerbos, or why your JWT is 4 KB of regret.

---

## 🏗️ What I built at Singularis Ventures

As a **Software Engineer** on **Singularis WoW**, I worked on the platform, identity, and infrastructure behind the product. A lot of that work came down to three questions. Who’s making this request? What can they access? And which region holds the data?

- **Identity** — Centralized sign-in and role management for five tenants across three regional Keycloak clusters.
- **Authorization** — Used Cerbos over gRPC to check roles and attributes without stuffing the entire permission tree into a JWT.
- **API gateway** — Built a gateway for 18+ microservices with JWT validation, rate limiting, IP allowlisting, custom headers, and audit logs.
- **Regional access** — Restricted the credentials for accessing protected regional data to the security interface and proxy. They obtained tokens from the appropriate Keycloak realm.
- **Streaming** — Built a proxy that forwarded HTTP requests and responses across regions without loading entire files into memory.
- **Federated API** — Brought data from multiple regional services together behind one schema-driven endpoint.
- **Portfolios** — Redesigned the APIs and migrated every user to a new PostgreSQL schema without losing data. Users could create multiple portfolios and choose what to share in each.
- **Data quality** — Used embeddings to flag likely duplicates in master data and confidence scores to decide which updates to automate.
- **Résumé parsing** — Built an event-driven service that used IBM Granite to extract structured data from résumés.
- **File storage** — Supported streaming transfers and presigned URLs, with AWS EventBridge tracking uploads and webhooks notifying downstream services.

---

## 🛠️ Tech Stack

![Keycloak](https://img.shields.io/badge/keycloak-%23000000.svg?style=for-the-badge&logo=keycloak&logoColor=white) ![OAuth](https://img.shields.io/badge/OAuth2.0-000000?style=for-the-badge&logo=oauth&logoColor=white) ![OIDC](https://img.shields.io/badge/OpenID_Connect-F78C40?style=for-the-badge&logo=openid&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens) ![Cerbos](https://img.shields.io/badge/Cerbos-6E56CF?style=for-the-badge&logoColor=white)

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=google&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101) ![Nodemon](https://img.shields.io/badge/NODEMON-%23323330.svg?style=for-the-badge&logo=nodemon&logoColor=%23BBDEAD)

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)


![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/kafka-%23231F20.svg?style=for-the-badge&logo=apachekafka&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34) ![Firestore](https://img.shields.io/badge/firestore-FFA000?style=for-the-badge&logo=firebase&logoColor=white)


![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white) ![Jenkins](https://img.shields.io/badge/jenkins-%232C5263.svg?style=for-the-badge&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=%2300C7B7)

![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/prometheus-%23E6522C.svg?style=for-the-badge&logo=prometheus&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white) ![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)


![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white) ![React Query](https://img.shields.io/badge/-React%20Query-FF4154?style=for-the-badge&logo=react%20query&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) ![MUI](https://img.shields.io/badge/MUI-%230081CB.svg?style=for-the-badge&logo=mui&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![SASS](https://img.shields.io/badge/SASS-hotpink.svg?style=for-the-badge&logo=SASS&logoColor=white) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white) ![Webpack](https://img.shields.io/badge/webpack-%238DD6F9.svg?style=for-the-badge&logo=webpack&logoColor=black)


![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white) ![NPM](https://img.shields.io/badge/NPM-%23CB3837.svg?style=for-the-badge&logo=npm&logoColor=white) ![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=Twilio&logoColor=white)

---

## 📌 Featured Projects

| Project | What it is |
|---|---|
| **[WireFlow](https://github.com/mammenmathewz/WireFlow)** | Non-blocking `epoll`-based TCP proxy in C |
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


