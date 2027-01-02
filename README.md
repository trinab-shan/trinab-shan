<div align="center">

<h1>Trinab Shan S.</h1>

<p><b>Backend-Focused Software Developer &nbsp;|&nbsp; AI/ML &nbsp;|&nbsp; Application Security</b></p>

<p>Building software that holds up: understanding how systems work, then making them more reliable and secure.</p>

<p>Intern at <a href="https://dataparts.ai/">dataparts.ai</a> &nbsp;·&nbsp; Chennai, India</p>

<p>
  <a href="https://trinabshan.com">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/trinab-shan-s/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:trinabshan06@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://github.com/trinab-shan?tab=repositories">Repositories</a>
</p>

</div>

---

I work mainly on backend services: API design, persistence, testing and debugging. Alongside that, I explore application security and apply machine learning to practical problems. I would rather understand why a system behaves the way it does than settle for code that only appears to work.

## Technical Stack

| Discipline | Technologies |
| :--- | :--- |
| **Languages** | [Python](https://docs.python.org/3/) · [TypeScript](https://www.typescriptlang.org/docs/) · [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) · [SQL](https://www.postgresql.org/docs/current/sql.html) · [HTML](https://html.spec.whatwg.org/) · [CSS](https://www.w3.org/Style/CSS/) |
| **Backend** | [Node.js](https://nodejs.org/en/docs) · [Express](https://expressjs.com/) · [FastAPI](https://fastapi.tiangolo.com/) · [Pydantic](https://docs.pydantic.dev/) · [Zod](https://zod.dev/) · [OpenAPI](https://spec.openapis.org/oas/latest.html) |
| **Frontend and desktop** | [React](https://react.dev/) · [Next.js](https://nextjs.org/docs) · [Vite](https://vite.dev/guide/) · [Material UI](https://mui.com/material-ui/getting-started/) · [Electron](https://www.electronjs.org/docs/latest/) |
| **AI/ML** | [PyTorch](https://pytorch.org/docs/stable/index.html) · [ResNet50](https://pytorch.org/vision/stable/models/generated/torchvision.models.resnet50.html) · [scikit-learn](https://scikit-learn.org/stable/) · [XGBoost](https://xgboost.readthedocs.io/) · [Streamlit](https://docs.streamlit.io/) |
| **Data** | [SQLite](https://www.sqlite.org/docs.html) · [PostgreSQL](https://www.postgresql.org/docs/) · [Supabase](https://supabase.com/docs) |
| **Security** | [OpenBao](https://openbao.org/docs/) · [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/) · [Ed25519](https://datatracker.ietf.org/doc/html/rfc8032) · [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/) |
| **Testing** | [Jest](https://jestjs.io/docs/getting-started) · [Supertest](https://github.com/forwardemail/supertest) · [Vitest](https://vitest.dev/guide/) · [pytest](https://docs.pytest.org/) |
| **Tooling** | [Git](https://git-scm.com/doc) · [Docker](https://docs.docker.com/) |

---

## Selected Work

- [Open Locker](https://github.com/trinab-shan/Open_Locker)
- [NEXERA.ai](https://github.com/trinab-shan/NEXERA.ai)
- [Cineatelier](https://github.com/trinab-shan/Cineatelier)
- [Oil Field Digital Twin](https://github.com/trinab-shan/10_Baghewala_Digital_Twin)
- [Open Plate](https://github.com/trinab-shan/dapa_open_plate)
- [CertiWipe](https://github.com/trinab-shan/6__CertiWipe)

### [Open Locker](https://github.com/trinab-shan/Open_Locker)

<sub><b>BACKEND ENGINEERING &nbsp;/&nbsp; SECURITY</b></sub>

Every secret store has its own SDK, authentication model and response shape, which ties application code to one vendor. Open Locker is a secrets management platform that puts a single typed TypeScript interface in front of them, currently **OpenBao** and **AWS Secrets Manager**.

```mermaid
flowchart LR
    A[Application] --> B[OpenLockerClient]
    B --> C{SecretProvider}
    C --> D[OpenBao<br/>KV v1 and v2]
    C --> E[AWS Secrets Manager]
```

```ts
const client = new OpenLockerClient({
  provider: "openbao", // or "aws", with AWS region and credentials
  endpoint: process.env.OPENBAO_URL!,
  token: process.env.OPENBAO_TOKEN!,
});

const secret = await client.getSecret("app/database");
```

- **Provider abstraction:** one contract for retrieval, listing, health checks and authentication verification, selected through a factory
- **OpenBao support:** KV v1 and v2, versioned reads on v2, configurable mount, namespace and timeout
- **Predictable failures:** typed errors for authentication, configuration, validation and missing secrets
- **Testing and setup:** Vitest tests for the client, configuration and OpenBao layers, with a Docker Compose environment for OpenBao
- **My contribution:** built the SDK and its provider layer
- **In progress:** the Express API and the React and Material UI dashboard

`TypeScript` `Node.js` `OpenBao` `AWS SDK` `Vitest` `Docker`

<br>

### [NEXERA.ai](https://github.com/trinab-shan/NEXERA.ai)

<sub><b>ARTIFICIAL INTELLIGENCE &nbsp;/&nbsp; HEALTHCARE TECHNOLOGY</b></sub>

Brain MRI studies take careful, expert review. NEXERA.ai is a collaboratively built decision-support prototype that explores how deep learning can assist that review through tumour classification and medical image analysis.

- **Focus:** MRI classification with ResNet50, served through a FastAPI backend to a React interface
- **Scope:** a research prototype, not a clinically validated diagnostic system

`Python` `PyTorch` `ResNet50` `FastAPI` `React` `TypeScript`

<br>

### [Cineatelier](https://github.com/trinab-shan/Cineatelier)

<sub><b>FULL-STACK DEVELOPMENT &nbsp;/&nbsp; APPLICATION SECURITY</b></sub>

A full-stack website and admissions platform for a film technology institute, bringing institutional information, applications and enquiries into one place.

- **Workflows:** application and contact APIs with server-side database access
- **Protection:** input validation, rate limiting and Turnstile bot protection on public forms
- **Operations:** email notifications and automated tests

`Next.js` `TypeScript` `Supabase` `PostgreSQL` `Zod` `Turnstile` `Upstash Redis` `Resend` `Vitest`

<br>

### [Oil Field Digital Twin](https://github.com/trinab-shan/10_Baghewala_Digital_Twin)

<sub><b>APPLIED AI/ML &nbsp;/&nbsp; ENERGY SYSTEMS</b></sub>

Steam injection and rod pumping in heavy-oil wells affect each other, so tuning them separately can miss better operating settings. This prototype models a well from reservoir to surface and searches both sets of parameters together.

- **Model pipeline:** thermal behaviour, production forecast, pump performance and a CNN for failure risk
- **Hybrid approach:** simplified physics models refined by machine learning
- **Optimisation:** constrained search over steam volume, soak time and pump settings
- **Dashboard:** field overview, what-if simulator and schematic 3D well view in Streamlit
- **Data:** synthetic throughout, so results are illustrative and not field-validated

`Python` `PyTorch` `XGBoost` `scikit-learn` `Streamlit` `Plotly`

<br>

### [Open Plate](https://github.com/trinab-shan/dapa_open_plate)

<sub><b>BACKEND ENGINEERING &nbsp;/&nbsp; DEVELOPER TOOLS</b></sub>

Inconsistent filenames are hard to search and automate. Open Plate is a REST API and web application that converts raw filenames into structured, machine-readable names.

```text
google chrome passwords.csv  ->  gogl_chrm_pswd_usen_291226.csv
```

- Rule-based parser with stop-word removal, brand overrides and four-letter codes
- SQLite persistence with UUID-based retrieval, documented through Swagger UI
- **My contribution:** implemented the API, then added the React interface and Jest/Supertest coverage

`TypeScript` `Node.js` `Express` `SQLite` `React` `Vite`

<br>

### [CertiWipe](https://github.com/trinab-shan/6__CertiWipe)

<sub><b>DESKTOP SYSTEMS &nbsp;/&nbsp; SECURITY</b></sub>

Ordinary deletion leaves data on disk and no record of what was done. CertiWipe is a Windows desktop utility that overwrites files, folders or drive free space and produces a signed PDF report of each operation.

- **Architecture:** Electron interface driving a Python engine built around Microsoft SDelete, with three overwrite passes
- **Feedback:** live progress messages passed from the engine to the interface
- **Signing and reports:** Ed25519-signed report data, with PDF generation through ReportLab
- **Limitation:** overwrite-based erasure cannot be guaranteed on all hardware, particularly SSDs

`Electron` `JavaScript` `Python` `Ed25519` `ReportLab`

---

## Engineering Focus

- **Backend and APIs:** clear contracts, input validation and predictable error handling
- **Data and architecture:** relational modelling, persistence and well-defined boundaries
- **Reliability:** automated testing and methodical debugging
- **Security and AI/ML:** secrets management, secure defaults and applied deep learning

## Recognition

- **1x Global Hackathon Finalist**, Junction 2026 (Finland)
- **2x National Hackathon Winner**
- **Winner**, Wadhwani Young Technocrats 3.0
- **Winner**, CTL Ideathon
- **Top 100 Startup Recognition**, StartupTN

---

<div align="center">

<p>Open to conversations about backend engineering, security and applied AI.</p>

<p>
  <a href="https://www.linkedin.com/in/trinab-shan-s/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:trinabshan06@gmail.com">trinabshan06@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://github.com/trinab-shan">GitHub</a> &nbsp;·&nbsp;
  <a href="https://trinabshan.com">trinabshan.com</a>
</p>

</div>
