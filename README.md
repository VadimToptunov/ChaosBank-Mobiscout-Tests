# ChaosBank — auto-generated UI tests (by Mobiscout)

These Appium/XCUITest tests were **auto-generated** by
[Mobiscout](https://github.com/VadimToptunov/Mobiscout) from a live autonomous
crawl of the [ChaosBank](https://github.com/VadimToptunov/ChaosBank-iOS) iOS app —
no test written by hand.

Mobiscout pointed at the running app, explored it, and emitted a per-screen
element inventory, the interaction graph, and runnable tests with ranked,
self-healing locators.

## What's here

- `tests/` — the generated pytest + Appium (XCUITest) suite.
- `artifacts/` — the crawl outputs: element `inventory.md`, and the interaction
  `graph` (Mermaid / JSON).

## Run

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
appium driver install xcuitest        # once
# boot an iOS simulator, install + launch ChaosBank, then:
appium &                              # start the Appium server
pytest
```

## Interaction graph

```mermaid
```mermaid
flowchart TD
    N1(["Screen 1<br/>native·ios · 13 el"])
    N2["Screen 2<br/>hybrid·ios · 28 el"]
    N1 -->|"tap Log in (button)"| N2
    N2 -->|"tap Cancel (button)"| N1
    classDef deadend stroke-dasharray: 5 5;
``````

_Regenerate any time with `mobiscout crawl --platform ios --package VadimToptunov.ChaosBank ...`._
