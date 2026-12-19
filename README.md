## Hi, I'm Shaurya

Engineering student at RVCE, Bengaluru. I build systems for **payments risk**: fraud detection, money-mule
networks and API security, with results I can reproduce and limits I state up front.

### Fintech and risk projects

| Project | What it does | Headline result |
|---|---|---|
| [**SentinelPay**](https://github.com/BahalShaurya/SentinelPay) · [live API](https://sentinelpay-api-yjr8.onrender.com/docs) | Scores payment transfers with XGBoost plus rules and decides approve / review / block. SHAP explanations, FastAPI service, analyst dashboard, hash-chained audit log | Stops 57% of fraud cases and 91% of fraud value at 4.6 reviews per 1,000 transactions (held-out PaySim days) |
| [**RingGuard**](https://github.com/BahalShaurya/RingGuard) | Finds money-mule rings in UPI-style payment graphs and gives analysts a case queue, "why flagged" view and maker-checker STR drafts | Test PR-AUC 0.935 vs 0.794 for logistic regression; all 16 held-out rings at least partly recovered |
| [**FinShield**](https://github.com/BahalShaurya/FinShield) | Defensive lab on OWASP crAPI: attack-surface map, tested findings, Wazuh detections, gateway hardening, risk register and compliance mapping | 8 findings with evidence, 8 detection rules firing, before/after re-test of the fixes |

All three run on synthetic or training data only; each README has a Limitations section.
The SentinelPay API runs on a free instance that sleeps when idle, so the first request can take about a minute.

### Other work

- [**LeakTrace**](https://github.com/BahalShaurya/Leaktrace): traces leaked mock-exam copies from photos using keyed word-spacing marks, OCR and sub-pixel measurement (English and Hindi)
- [**SnapAttend**](https://github.com/BahalShaurya/snapattend): attendance from one class photo with face detection, ArcFace embeddings and teacher review, all offline

### Tools

Python · pandas · scikit-learn · XGBoost · SHAP · NetworkX · FastAPI · Streamlit · PostgreSQL · SQL · Docker · GitHub Actions · Postman · Wazuh

### Interested in

Fintech engineering, fraud and risk analytics, and risk consulting.
