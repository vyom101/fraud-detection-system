# Fraud Detection System

Dashboard and API that score card transactions and show a small set of fraud metrics. Personal project by [Vyom Desai](https://github.com/vyom101).

## Run it

Docker Desktop has to be running.

```bash
git clone https://github.com/vyom101/fraud-detection-system.git
cd fraud-detection-system
docker compose up -d
```

| What | URL |
|---|---|
| Dashboard | http://localhost:8501 |
| API docs | http://localhost:8080/docs |

`http://localhost:8080/` itself has no page. Use `/docs` or `/api/health`.

The database starts with a small sample (users `user_001`–`user_005`, merchants `merchant_001`–`merchant_010`). Several screens stay sparse until more transactions are loaded.

## What you actually see

**Dashboard.** Transaction count, fraud count, fraud rate, average fraud amount, a risk-level pie, an hourly bar, and the three newest transactions.

**Transaction Analysis.** Enter a user or merchant and an amount. The API returns a fraud score, a risk level (`LOW` to `CRITICAL`), and a decision (`APPROVED`, `REVIEW`, or `DECLINED`), plus a short list of reasons.

**ML Ensemble Status.** Four models trained when the API starts: random forest, logistic regression, isolation forest, and SVM.

These screens open, but the sample data does not fill them. You will mostly see empty states or a few placeholder numbers:

- Advanced Analytics
- Fraud Ring Detection
- Geospatial Analytics
- Transaction Search
- System Metrics (CPU and memory of the machine running the dashboard; database counts stay near zero)
- 3D Network Visualization and Feature Engineering (generated example charts, not live scores)
- Security Monitoring and Real-time Streaming
- Configuration (the save button does not write settings anywhere)

CSV upload previews the file. Scores on that page are random placeholders, not the model.

## Fork

1. Open https://github.com/vyom101/fraud-detection-system and click **Fork**.
2. Clone your copy:

```bash
git clone https://github.com/YOUR_USERNAME/fraud-detection-system.git
cd fraud-detection-system
```

3. Run `docker compose up -d` and use the dashboard at http://localhost:8501.

## Contribute

1. Fork the repo, then create a branch from `main`:

```bash
git checkout -b your-change
```

2. Keep the change small. Check the dashboard page you touched, including the empty state.
3. Commit and push to your fork:

```bash
git push -u origin your-change
```

4. Open a pull request against `vyom101/fraud-detection-system` `main`. Say what screen you changed and what it shows with the sample data.

## License

MIT.
