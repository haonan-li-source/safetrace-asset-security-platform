[English](README.md) | [简体中文](README.zh-CN.md)

# SafeTrace Asset Security Decision Support Prototype

SafeTrace is an interactive prototype for protecting electric bicycles, cross-border luggage, and other high-value assets. It extends a basic GPS and BeiDou tracking concept into a decision workflow for device status, route review, geofence events, tiered alerts, and user response.

![SafeTrace prototype interface](docs/prototype-screenshot.png)

## Prototype capabilities

- Switch between electric-bicycle, luggage, and high-value-asset scenarios.
- Display simulated device status, route movement, and event logs.
- Represent geofence, abnormal-movement, low-battery, and SOS events.
- Combine asset type, movement context, device condition, and time context in an explainable rule-based risk view.
- Present response recommendations and privacy reminders alongside the risk level.

## Try it locally

Open [`prototype/index.html`](prototype/index.html) in a modern browser. The prototype is a static HTML/CSS/JavaScript application and requires no build step.

```text
prototype/
|-- index.html
`-- assets/
    |-- app.js
    `-- styles.css
```

## My contribution

I served as technical lead within a five-person team. My documented responsibilities covered product-technology planning, prototype-logic maintenance, functional module design, and technical-feasibility analysis. Yang Feixi led overall project planning, schedule coordination, and financial management.

## Evidence and limits

All routes, device readings, event logs, and dashboard values are simulated demonstration data. The project reached the product-concept and interactive-prototype stage; it does not claim mass-produced hardware, commercial sales, or large-scale user validation. The public repository contains only the prototype and non-sensitive technical documentation.

