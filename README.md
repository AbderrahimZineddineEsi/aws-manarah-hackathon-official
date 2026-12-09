# Dar Al-Oud, Always Open — AWS Cloud Migration

**Team SAM** (Zineddine, Mazen, Shady, Yaseen) · **Manara Cloud Computing Hackathon (Al-Madinah)**

Migrating **Dar Al-Oud** (`دار العود`) — a Madinah family oud, perfume, and dates shop serving pilgrims worldwide — from a single back-office PC to a resilient, secure, auto-scaling AWS architecture **without changing a single line of the starter store's application code**.

| Live Link | Purpose |
| :--- | :--- |
| **Live Migrated Store (HTTPS)** | **<https://d3tpjv12mjgmtd.cloudfront.net>** |
| **Live 8-Language GenAI Product Page** | **<https://d3tpjv12mjgmtd.cloudfront.net/product/16>** |
| **AWS Pricing Calculator (UAE + Frankfurt DR)** | **<https://calculator.aws/#/estimate?id=c08faf90976b8645a6999c510fe9a1a96d0c1f35>** |
| **Google PageSpeed Report (Mobile Slow 4G)** | **[100/100 Performance · 1.0 s LCP](https://pagespeed.web.dev/analysis/https-d3tpjv12mjgmtd-cloudfront-net/wy4fof14q8fvw2n3o9h6v5?form_factor=mobile)** |

---

## Official Phase 2 Deliverables (6/6 Complete + Live Verification Dossier)

Everything required by the judging rubric is organized below for 1-click review:

| # | Official Deliverable | Recommended File(s) for Juries | Highlights |
| :---: | :--- | :--- | :--- |
| **1** | **Live Migrated Store** | **[https://d3tpjv12mjgmtd.cloudfront.net](https://d3tpjv12mjgmtd.cloudfront.net)** | All 30 products + existing orders live over CloudFront HTTPS; **0 lines changed** in `dar-al-oud-store/` |
| **2** | **5-Slide Presentation Deck (for Abu Khalid)** | **[Dar-Al-Oud_Always-Open_Phase2_deck.pdf](deliverables/phase-2/Dar-Al-Oud_Always-Open_Phase2_deck.pdf)** | Business-first owner pitch with red-annotated live proofs (`100/100`, `0` lost orders, `53,137 req`), Start-Then-Commit savings, 4-Region scorecard, GenAI & PDPL |
| **3** | **Architecture Diagram** | **[architecture.drawio](docs/architecture.drawio)** · **[architecture.png](deliverables/phase-2/architecture.png)** · **[architecture.pdf](deliverables/phase-2/architecture.pdf)** | Production UAE (`me-central-1`) + Frankfurt DR (`eu-central-1`) + sandbox-verified architecture |
| **4** | **Architecture Decision Record (+ 16 Live Evidences)** | **[decision-record.pdf](deliverables/phase-2/decision-record.pdf)** *(8-page PDF)* · **[decision-record.md](docs/decision-record.md)** | All **22 AWS decisions** (chosen vs. rejected + exact costs) reinforced with **16 tightly cropped, red-annotated live AWS screenshots (`E1–E16`)** |
| **5** | **Business Case & Pricing Analysis** | **[business-case.pdf](deliverables/phase-2/business-case.pdf)** *(4-page PDF)* · **[UAE Calculator ↗](https://calculator.aws/#/estimate?id=c08faf90976b8645a6999c510fe9a1a96d0c1f35)** · **[My Estimate(2).csv](pricing/My%20Estimate%282%29.csv)** | Today (`7,980 SAR/yr`) vs. AWS On-Demand (`4,763–5,363`) & 1-Yr Plan (`4,296–4,896`), **4-Region comparison**, **Start-Then-Commit** 1–12 mo sensitivity model, worst-case cap & live RAM/budget proofs |
| **6** | **Deployment Scripts & Configuration** | **[deploy/](deploy/)** · **[dar-al-oud-store/](dar-al-oud-store/)** | Elastic Beanstalk `Procfile` (`web`, `notifier`, `adviser`), `.ebextensions/`, pinned `requirements.txt`, `init_db.py`, `translate_products.py`, `load_test.py`, S3→Lambda `photo_refresh.py` — **zero secrets in code** |
| **+** | **Live Verification & Scenarios Dossier** *(Bonus Proof)* | **[live-verification-and-scenarios.pdf](deliverables/phase-2/live-verification-and-scenarios.pdf)** *(6-page PDF)* · **[live-verification-and-scenarios.md](deliverables/phase-2/live-verification-and-scenarios.md)** | Clickable **10-scenario overview (`S1–S10`)** documenting every live failover, load test, security audit, PDPL block, and GenAI/Guardrail run with annotated screenshots |

> **Planned Production vs. Live Hackathon Sandbox:** Our architecture diagram and business case target the recommended production deployment in **Middle East (UAE, `me-central-1`)** with **Frankfurt (`eu-central-1`)** cross-Region DR (`t4g.micro`, `db.t4g.micro`, **Claude Opus 5.5** with Nova Pro Plan B). The live hackathon build runs the exact same architecture in the organizer-assigned Region **US East (N. Virginia, `us-east-1`)** using documented sandbox fallbacks (`t3.micro`, `db.t3.micro`, **Amazon Nova Pro** + Bedrock Guardrail `v3`).

---

## Verified Live Benchmarks (Captured Dec 7–9, 2026)

| Verification Area | Proven Live Result | Proof |
| :--- | :--- | :--- |
| **Global Mobile Performance** | **100/100 Performance & Best Practices** · **1.0 s Mobile Slow-4G LCP** (`0.3 s` Desktop) · `0 ms` TBT · `0` CLS (`< 2.5 s` target proven) | [Live PageSpeed ↗](https://pagespeed.web.dev/analysis/https-d3tpjv12mjgmtd-cloudfront-net/wy4fof14q8fvw2n3o9h6v5?form_factor=mobile) · `S3` |
| **Live Stop-a-Server Failover** | `~22 s` ALB drain (`19 s` Run 2) · **83/83 consecutive HTTP 200** on surviving AZ · **Order `#69` (`SAR 450`) placed mid-outage** · **0 lost orders** · `2 min 27 s` full 2-server recovery | [Verification Dossier](deliverables/phase-2/live-verification-and-scenarios.md#s1-stop-a-server-failover--self-healing-playback) · `S1` |
| **Ramadan Peak Auto Scaling** | **`53,137` HTTP 200 requests in `285.5 s` · `0` errors (`0.00%`)** · `186.1 req/s` · CPU `93.41% → 0.81%` · auto-scaled **`2 → 3 → 2`** across 3 AZs in **`7 min 33 s`** | [Verification Dossier](deliverables/phase-2/live-verification-and-scenarios.md#s2-ramadan-peak-auto-scaling-load-test-2--3--2) · `S2` |
| **Zero-SSH & Origin Lock** | Direct ALB HTTP times out (CloudFront prefix list `pl-3b927c52` + `X-Origin-Verify` `403` rule); strict 3-tier SG chain (`alb-sg → app-sg → db-sg`); **zero `0.0.0.0/0`**, **zero port 22**, **6 SSM `SecureString`s**, least-privilege IAM | `S4`, `S8`, `S9` |
| **Right-Sizing & Saudi PDPL** | Live `free -m`: **`465 / 916 MiB`** used (`303 MiB` available, `0` swap → rules out `t4g.nano`). MySQL `adviser` reads `70`-row de-identified view and hits **MySQL Error `1142`** on raw `orders` | `S7` |
| **GenAI & Responsible AI** | **210 descriptions** live across **8 languages** on `/product/16` (`0` placeholders, `0` edits to `app.py`) + real 5-action Arabic weekly adviser email (`15%` cap) + Bedrock Guardrail `v3` (**3/3 adversarial probes blocked**) | `S5`, `S6` |
| **Cost & Budget Guardrails** | **`33–40%` cheaper** On-Demand (`4,763–5,363 SAR/yr`), **`39–46%` cheaper** on 1-Yr Plan (`4,296–4,896 SAR/yr`) vs. `7,980 SAR/yr` today; **`$128.12/mo`** worst-case cap (`68%` under `$400/mo`); live `$30` sandbox budget at **`$0.00`** | [Business Case PDF](deliverables/phase-2/business-case.pdf) · `S10` |

---

## Supporting Documentation & Repository Map

| Path | Contents |
| :--- | :--- |
| **[deliverables/phase-2/](deliverables/phase-2/)** | Final PDFs & HTML deliverables: 5-slide deck, 4-page Business Case, 8-page Decision Record + Evidences, 6-page Live Verification Dossier, Architecture diagram (`PNG`/`PDF`), and 16 annotated `evidence-assets/` |
| **[deploy/](deploy/)** | Production-ready deployment configuration (`Procfile`, `.ebextensions/`, pinned `requirements.txt`, `build_bundle.sh`, `init_db.py`, `notifier.py`, `adviser.py`, `translate_products.py`, `load_test.py`, `lambda/photo_refresh.py`) |
| **[dar-al-oud-store/](dar-al-oud-store/)** | Untouched starter Flask + MySQL application, SQL schema, loader, and 30 product photos |
| **[docs/](docs/)** | Deep-dive engineering docs: [decision-record.md](docs/decision-record.md), [decisions.md](docs/decisions.md), [dr-runbook.md](docs/dr-runbook.md) (15-min cutover + 4-hr Frankfurt DR), [deployment-guide.md](docs/deployment-guide.md), [architecture.drawio](docs/architecture.drawio), [genai-adviser.md](docs/genai-adviser.md) |
| **[pricing/](pricing/)** | AWS Pricing Calculator exports (`My Estimate(2).csv`, regional comparisons, and [stage1-artifact-notes.md](pricing/stage1-artifact-notes.md)) |
| **[genai/](genai/)** | Weekly Arabic AI sales adviser system prompt, strict JSON output schema, and sample input builder |
| **[deliverables/phase-1/](deliverables/phase-1/)** | Submitted Phase 1 design deck, video script, and calculations archive |
