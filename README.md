<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF6B6B,50:FF8E53,100:FFD166&height=200&section=header&text=hoarder-crab&fontSize=60&fontColor=ffffff&animation=fadeIn" alt="hoarder-crab banner" />

### 🦀 You forget. The crab doesn't.

One home for every client, project, link and payment.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge&logo=htmx&logoColor=white)
![Postgres](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-just%20hatched-FF6B6B?style=for-the-badge)

</div>

---

## 🤔 Why?

Client work leaves details everywhere: which database, which hosting account, who still owes the balance, when the domain expires. **hoarder-crab** keeps them in one place.

## ✨ Planned features

| | Feature | What it does |
|---|---|---|
| 👥 | **Clients** | Names, contacts and notes |
| 📁 | **Projects** | Own and client work, status, live site, repo, hosting |
| 💰 | **Payments** | Agreed price, advances and balance due |
| 🧾 | **Payment slips** | Numbered PDF receipts |
| ⏰ | **Renewals** | Domain and hosting expiry dates |
| 🔑 | **Secret pointers** | Which Bitwarden entry holds each password |

## 🔒 The one rule

> [!IMPORTANT]
> The crab hoards **details, not secrets**. Passwords and database URLs stay in Bitwarden. This app stores only the name of the entry.

## 🧩 How it fits together

```mermaid
flowchart LR
    A[🧑‍💻 Browser + HTMX] --> B[🦀 Go server]
    B --> C[(🐘 PostgreSQL)]
    B --> D[🧾 PDF slips]
    A -. passwords live here .-> E[🔑 Bitwarden]
```

## 🗺️ Roadmap

- [ ] Project skeleton and database
- [ ] Single-user login
- [ ] Clients and projects
- [ ] Payments and PDF slips
- [ ] Renewal dates
- [ ] Docker and GitHub Actions
- [ ] Deploy to AWS

---

<div align="center">

Made with 🦀 and a bad memory by **Damith**

</div>
