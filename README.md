[English](README.md) | [简体中文](README.zh-CN.md)

# SafeTrace Asset Security Decision Support Prototype

[Read the English business plan on GitHub](reports/READ-ONLINE.md) · [English PDF](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-business-plan-en.pdf) · [Chinese original](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-business-plan-zh-public.pdf)

SafeTrace is an interactive prototype for protecting electric bicycles, cross-border luggage, and other high-value assets. It extends a basic GPS and BeiDou tracking concept into a decision workflow for device status, route review, geofence events, tiered alerts, and user response.

SafeTrace was completed as a Beijing municipal-level entrepreneurship training project, received an **Outstanding** completion rating, and received an **RMB 15,000 university entrepreneurship grant**.

![SafeTrace multi-scenario asset protection console with web and mobile interfaces](docs/system-showcase.png)

*English-localized overview rendered from the original SafeTrace project showcase. It connects the web control center, mobile tracking interface, device status, geofence monitoring, route replay, and response actions in one view. All displayed routes and statuses are simulated.*

## Prototype capabilities

- Switch between electric-bicycle, luggage, and high-value-asset scenarios.
- Display simulated device status, route movement, and event logs.
- Represent geofence, abnormal-movement, low-battery, and SOS events.
- Combine asset type, movement context, device condition, and time context in an explainable rule-based risk view.
- Present response recommendations and privacy reminders alongside the risk level.

## Project materials

The team submitted the plan and completion report in Chinese for a university entrepreneurship program. The English editions are provided for international review.

- [Completion report excerpt — English translation (PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-completion-report-en-public-excerpt.pdf).
- [Completion report — Chinese original, public excerpt](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-completion-report-zh-public-excerpt.pdf) (pages 1–7). Blank institutional review pages were omitted.
- [Official completion certificate — Chinese original](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-outstanding-completion-certificate.pdf). The certificate identifies the project as municipal-level and records an Outstanding completion rating.

## Try it locally

After cloning or downloading the repository, open `prototype/index.html` in a modern browser. The prototype is a static HTML/CSS/JavaScript application and requires no build step.

```text
prototype/
|-- index.html
`-- assets/
    |-- app.js
    `-- styles.css
```

## My contribution

I led the technical work in a five-person team and contributed across product planning, prototype architecture, scenario design, rule logic, feasibility analysis, validation, and final materials. I developed and maintained the interactive JavaScript prototype, including route replay, geofence and SOS events, device-status views, structured logs, and explainable response prompts. Project scheduling and financial coordination were handled collaboratively within the team.

## Scenario evaluation and conclusion

Three simulated scenarios were used to verify the complete sense-assess-respond flow. The prototype combines route, geofence, battery, time, and SOS context to produce a risk level, the reasons behind it, and a corresponding response recommendation. The result is a working decision-support demonstration rather than a location-only mock-up. Because all events are simulated, the project does not claim detection accuracy, real-world loss reduction, hardware reliability, or commercial adoption.

## Evidence and limits

All routes, device readings, event logs, and dashboard values are simulated demonstration data. The project reached the product-concept and interactive-prototype stage; it does not claim mass-produced hardware, commercial sales, or large-scale user validation. The repository provides the working prototype, project documents, and official recognition evidence.

