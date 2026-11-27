# PhishShield

**DCGC Hack Sprint · Team PowerRangers · Phishing and scam detection**

**India's private, explainable scam detector.**
PhishShield checks SMS, emails, links, screenshots and UPI QR codes on your own
computer, and shows exactly why. Every result has a 0–100 score, a verdict, the
words and links that raised it, a numbered reason for each point, and what to do next.

![Checking an SBI KYC scam: phishing, 100/100, with proven reasons, highlighted phrases and a plain-words explanation](doc/screenshots/check-phishing.png)

| In Gmail (extension) | A genuine bank email | Risky links on any website |
|---|---|---|
| ![Red PhishShield banner above a fake SBI email](doc/screenshots/gmail-banner.png) | ![Green banner above a real HDFC statement email](doc/screenshots/gmail-safe.png) | ![Risky links outlined in red on a web page](doc/screenshots/link-outlines.png) |

*The Gmail screenshots are from the extension running on a Gmail test page (`--dev` mode); see [extension/README.md](extension/README.md).*

## The problem: scams don't look like spam anymore

1. **They arrive as images:** screenshots and QR codes that "pay you a refund".
2. **They speak our language:** "OTP bhejo", "खाता बंद हो जाएगा", fake KYC.
3. **They fake authority:** "digital arrest", banks, couriers, job offers.
4. **They hide from filters:** invisible characters, `v3rify`, `sbi-kyc[.]xyz`.

And today's protection is a cloud black box: it sends your private messages away and says "spam" without saying why.

## Our solution: one detection engine, three ways in

| | |
|---|---|
| **Web app** | Paste an SMS, email or link, or drop in a screenshot or QR code. Get a one-page report: score, numbered reasons, highlighted words, what to do. |
| **Chrome extension** | A banner in Gmail, risky links outlined on any site (WhatsApp Web too), and a stop page before a risky site opens. |
| **On your computer** | Rules, two small models and OCR run on your machine. Messages are checked in memory, never stored. |

**Shows its evidence · Private by design · Built for India · Stops you before you click**

## Features

| # | Feature | What it does |
|---|---|---|
| 01 | **Messages, emails, links** | Requests, not mentions: "share the OTP" is flagged, "never share it" isn't |
| 02 | **Screenshots & QR codes** | Local OCR reads the text; every QR code is decoded to show what it does |
| 03 | **UPI scam checks** | "Scan to receive" QR codes, fake payees, IDs like `sbi.kyc.support@okaxis` |
| 04 | **Who really owns a link** | Checked against 37 brands, so it catches look-alikes like `paypa1.com` |
| 05 | **Sender vs claim** | "HDFC Bank" from Gmail, replies going elsewhere, link text that lies |
| 06 | **India's scam playbook** | Digital arrest, task jobs, parcel holds, power cuts, loans, in English, Hinglish and Hindi |
| 07 | **Undoes disguises** | Invisible characters, look-alike letters, styled text, `v3rify`, `hxxp://…[.]xyz` |
| 08 | **Stops risky sites** | Gmail banner, outlined links, a stop page before a click or pasted address opens |
| 09 | **Plain-words explanation** | An AI rewrites the findings; answers that add anything are rejected |

## How it works: from message to verdict, with evidence

```text
 01 INPUT            02 READ & CLEAN        03 SIX INDEPENDENT CHECKS    04 SCORE 0–100            05 EXPLAIN & ACT
 SMS or text         Local OCR              Rules + India playbook       Proof counts in full      Report + highlights
 Email (.eml)   ──►  QR and UPI decoding ──► Link owner (37 brands)  ──► Patterns capped      ──►  AI summary
 Link                Undo disguises         Sender vs claim              Models: max 45 each       Gmail banner
 Screenshot          Unwrap redirects       UPI and QR checks            "Phishing" needs proof    Stop page
 QR code                                    URL model
 Any web page                               Text model
```

Checks run on this computer in **2–13 ms per message**, and nothing is stored.

The score is evidence-gated: proven technical facts count in full, patterns are capped, each model can add at most 45 of 100 points, and a "phishing" verdict needs proof, never a model alone.

## How we built it

**Six-phase relay build**

| Phase | What was built |
|---|---|
| P1 | Foundation and API contract |
| P2 | Rules, link ownership, evidence-gated scoring |
| P3 | URL and text models, calibrated |
| P4 | Chrome extension: Gmail banner, link outlines |
| P5 | Web app, AI explanations, file uploads |
| P6 | Demo, docs, tests |
| Then | Screenshots, UPI, India rules (Hinglish and Hindi), disguises, stop page |

Every handover is in [doc/HANDOFF.md](doc/HANDOFF.md).

**How we trained the models**

- **Data:** 129k links and 15k messages from public phishing datasets, plus 1.3k Indian SMS we generated (training only).
- **Fair split:** 70/15/15 by website and near-duplicate group, so 0 overlap between splits.
- **Train:** URL model = gradient-boosted trees (400 rounds); text model = TF-IDF + logistic regression.
- **Calibrate** the scores and tune the scoring on validation.
- **Test once** on unseen data. Both models train in under 2 minutes on a laptop.

## Results on data it never saw

| | |
|---|---|
| **Emails · F1** | **0.94** on 2,543 unseen emails, 4.5% false alarms |
| **Links · precision** | **98%** on 6,000 unseen links, 0.8% false alarms |
| **New phishing caught** | **68%** of OpenPhish links on never-seen domains |
| **Ordinary SMS flagged** | **1 of 3,630** (lower is better) |
| **Disguised scams caught** | **45% → 63%** once disguises are undone |
| **Speed** | **2–13 ms** per message, all checks, on a laptop |

Held-out test data, never used for training or tuning. Every number comes from `data/eval.json`, generated by `python -m src.eval.phish_bench`.

We chose fewer false alarms over catching every last scam: a plain weighted formula catches more SMS but flags 198 of the 3,630 ordinary messages. The full comparison, data sources, limitations and disclosures are in the **[model card](doc/MODEL_CARD.md)**.

## Why PhishShield stands out

- ✓ **It shows its evidence.** Every point of the score has a reason you can read; a model alone can never call something phishing.
- ✓ **It stays on your device.** OCR and models run locally: bank OTPs never leave your computer.
- ✓ **It speaks India's scams.** UPI QR tricks, digital arrest, Hinglish and Hindi, and the disguises used to dodge filters.

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate                 # Windows  (source .venv/bin/activate elsewhere)
pip install -r requirements-demo.txt
python -m src.pipeline.demo            # http://localhost:8000
```

- **Check a message:** paste a message, fill in an email, check a link, or upload a screenshot, QR code, saved email (`.eml`), PDF or text file. Sample emails are in [demo/samples](demo/samples). Samples also open directly, e.g. `/?sample=sbi-kyc-sms`.
- **Results:** every measured number, read from `data/eval.json`.
- **How it works:** the checks and the privacy facts for the current mode.
- **Plain-words AI explanations** (optional): get a free API key at [console.groq.com/keys](https://console.groq.com/keys) and put `GROQ_API_KEY=your-key` in a `.env` file in the repo root. The AI only sees a redacted copy. Without a key, a summary built from the findings is shown. Change the model with `PHISHSHIELD_LLM_MODEL`.
- **Chrome extension:** open **Get the extension** in the app (http://localhost:8000/extension). It downloads the extension, walks through the steps and confirms once it's installed. Details in [extension/README.md](extension/README.md).

The trained models are in the repo (about 4 MB), so nothing needs training. To rebuild everything from public data:

```bash
python -m src.model.fetch_data          # download datasets to data/raw/ (~180 MB)
python -m src.model.prepare             # clean, de-duplicate, split by website
python -m src.model.train_url           # ~35 s
python -m src.model.train_text          # ~90 s
python -m src.eval.phish_bench --tune   # tune scoring on validation -> data/calibration.json
python -m src.eval.phish_bench          # held-out results -> data/eval.json
```

Tests:

```bash
pip install pytest httpx
python -m pytest tests                  # API, detection, models, India rules, disguises, fallbacks, privacy
node --test extension/test/*.test.js    # extension result logic
```

## Privacy

| | Local (default) | Hosted demo (`PHISHSHIELD_MODE=hosted`) |
|---|---|---|
| Where messages are checked | This computer | The PhishShield server, and every page says so |
| OCR, QR decoding and models | This computer | The PhishShield server |
| AI explanation | Redacted copy only (if `GROQ_API_KEY` is set) | Redacted copy only (if `GROQ_API_KEY` is set) |
| Stored or logged | Nothing (tested) | Nothing (tested) |

Links are only read, never opened. Attachments are listed, never opened.

**Hosted deploy:** [render.yaml](render.yaml) deploys the hosted mode (Render: **New → Blueprint** → this repo). Set `GROQ_API_KEY` in the Render dashboard for AI explanations, and `PHISHSHIELD_EXTENSION_IDS` to lock the API to your published extension.

## Project layout

| Folder | What's there |
|---|---|
| `src/detection/` | rules and India playbook, disguise undoing (`normalize.py`), link ownership (`domains.py`, `brands.py`), UPI checks (`upi.py`), scoring (`fuse.py`) |
| `src/model/` | data download and preparation, URL and text model training, `predict.py` |
| `src/eval/` | `phish_bench.py`: every reported number comes from here |
| `src/pipeline/` | `demo.py` (server) · `analyze.py` · `images.py` (OCR, QR) · `files.py` (uploads) · `explain.py` (AI explanation) · `sanitize.py` |
| `demo/` | web app pages and samples |
| `extension/` | Chrome extension (Manifest V3): Gmail banner, link outlines, stop page |
| `doc/` | [API](doc/API.md) · [model card](doc/MODEL_CARD.md) · [demo script](doc/DEMO_SCRIPT.md) · [Q&A](doc/QA.md) · [video script](doc/VIDEO_SCRIPT.md) · [submission checklist](doc/SUBMISSION.md) · [handover log](doc/HANDOFF.md) |

## What's next

- **"I already clicked" recovery:** 1930 helpline steps and a ready-to-file evidence pack
- **Family guardian mode** for parents and grandparents
- **One-click install** from the Chrome Web Store
- **Warning banners in Outlook and Yahoo Mail**

## Team

Armaan Khan (team leader) · Shreya Sharma · Kaishika Chaudhary · Tushar · Falak

Built on our earlier PrivacyLens project (personal-data redaction), whose sanitizer and server skeleton are reused.
