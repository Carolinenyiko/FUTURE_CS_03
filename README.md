# FUTURE_CS_03: API Security Risk Analysis Report

Task 3 of the Future Interns Cyber Security internship.

## What this project is
I tested a public practice API (DummyJSON, with fictional data) for common security weaknesses: what data it exposes, how it handles logins and tokens, whether it limits repeated attempts, how it reacts to bad input, and whether it protects actions such as deleting a user. I explain each risk in plain business language and give recommendations.

## Full report
[Read the full report (PDF)](API%20Security%20Risk%20Analysis%20Report.pdf)

## Evidence
The [evidence folder](evidence) holds the 14 screenshots from my tests. Their file names match the Evidence Index in the report.

## Findings at a glance

| ID | Finding | Risk |
|---|---|---|
| F1 | Sensitive data readable with no login | High |
| F2 | Other users' records readable by changing the ID | High |
| F3 | Logged-in profile route returns far too much data | High |
| F4 | Delete accepted with no login (simulated) | High |
| F5 | Refresh token stays valid for 30 days | Low |
| F6 | Token contents readable, and tokens also stored in cookies | Low |
| F7 | No blocking seen after about 10 failed logins | Low |

## What the API does well
- A protected route refuses requests without a token (401)
- Unknown IDs get a clean 404 error
- Wrong password and unknown username give the same message
- Empty or wrongly typed login data is rejected safely
- Good security headers (HSTS, nosniff, X-Frame-Options)

## Key lesson
The four High findings share one root cause: the API does not check who is asking and what that person is allowed to do.

## How I tested safely
I used only a public practice API with fictional data and the demo login published in its own documentation. I sent a small number of requests, never flooded the API, and only a simulated delete was sent.

## Tools
- Postman (to send requests and read responses)
- Google Chrome
