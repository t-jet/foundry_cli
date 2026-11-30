Subject: J11-J14 partial method leak regression
Created: 2026-11-30T14:51:42
Updated: 2026-11-30T14:51:42
---
## Follow-up
Commit 20731c4ffdbef117384d67c2780ddb297007960d adds Dataset.get leak regression for journey prompts; full and partial operation names now fail. 34 focused tests passed; compile, Ruff and diff check exit 0. Measured additional allocation 0.01 h; cumulative partial time_spent_hours 0.04. UNITTEST remains In Progress.
