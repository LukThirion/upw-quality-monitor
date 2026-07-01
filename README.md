# Ultrapure Water (UPW) Quality Monitor
**[▶ Live demo](https://lukthirion.github.io/upw-quality-monitor/)** — runs in your browser, no install.

A browser based demonstration dashboard that simulates real-time quality monitoring of the ultrapure water used in semiconductor fabrication.

> **Note:** This is a learning project built with **simulated data**. It is not connected to real instrumentation, and the reference targets are representative values, not any company's internal specifications.

## Why I built this

My background is in biomedical engineering, with hands-on work in electrochemical sensing and signal thresholding. I became interested in how those same ideas — detecting trace quantities and reacting when a reading crosses a limit — apply in the semiconductor water and environmental space, especially with the large water-reclamation build-outs happening in Arizona.

Rather than just read about it, I built a small project to learn the domain properly: what parameters a fab actually watches, how tight the specifications are, and how monitoring and alarm logic are structured. This dashboard is the result.

## What it does

The dashboard tracks seven UPW quality parameters, updating once per second. Each parameter shows a live value, a trend line, and a status (in-spec / warning / alarm) evaluated against its target range. A rollup at the top summarizes overall loop health and active alarms, and an event log timestamps every status change.

A **fault-injection control** lets you drive any single parameter out of spec on demand, so you can watch the status logic, the summary rollup, and the event log respond in real time — the same alarm chain a fab relies on to catch contamination before it reaches the wafer.

## Parameters monitored

| Parameter | Representative target | Why it matters |
|---|---|---|
| Resistivity | ≥ 18.10 MΩ·cm (18.2 nominal) | Primary measure of ionic purity — **higher is cleaner**, so its logic is inverted relative to the others |
| Total Organic Carbon (TOC) | ≤ 1.0 ppb | Organic contamination that can leave residue on the wafer |
| Dissolved Oxygen | ≤ 1.0 ppb | Drives unwanted oxidation during processing |
| Particles > 0.05 µm | ≤ 200 /L | Physical particles cause defects at nanometer scale |
| Dissolved Silica | ≤ 0.5 ppb | Forms deposits and scaling |
| Boron | ≤ 0.05 ppb | Tracked separately because it passes conventional RO and ion exchange and needs dedicated removal |
| Loop Temperature | 23–25 °C | Kept in a tight band for process stability |

Targets reflect representative SEMI F63-class guidelines for advanced-node ultrapure water, where trace contaminants are controlled to parts-per-billion and lower.

## A few implementation details worth noting

- **Resistivity runs on inverted logic.** For every other parameter a rising number is bad; for resistivity a *falling* number signals contamination, so its threshold checks are reversed.
- **Boron is broken out on its own** rather than lumped with general ionic contamination, reflecting that it requires a dedicated removal step.
- **The event log records state transitions**, not steady state — it captures the moment a parameter crosses into warning or alarm, or recovers, which is what an operator actually needs to see.

## Running it

No build step or dependencies. Download `upw_quality_monitor.html` and open it in any modern browser.

## AI assistance

I built this project in collaboration with an AI assistant. I defined the scope, researched the domain, and made the decisions about which parameters to monitor, what the targets and status logic should be, and how the interface should behave; the assistant helped with code scaffolding and implementation. The intent throughout was to learn the subject matter, and I can walk through how any part of it works.

## What I'd add next

- A companion view of the treatment train feeding the loop (RO → ion exchange → UV/TOC reduction → polish)
- A water mass-balance model showing how a fab moves from ~65% toward 90%+ reclamation
