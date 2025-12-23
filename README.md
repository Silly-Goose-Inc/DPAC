# DPAC:
## The Dynamic Performance Adjustment Coefficient

DPAC is an experimental motorsports performance normalization framework designed to make results more comparable across fundamentally different vehicles, configurations, and environments.

Rather than replacing raw times, DPAC provides an adjusted reference layer that helps reveal *relative performance*, *driver execution*, and *platform tradeoffs* in autocross, hillclimb, and time trial formats.

This project is **analytical, exploratory, and non-regulatory** by design.

---

## What DPAC Does

DPAC applies structured adjustment factors to recorded times based on variables that materially affect performance but are often difficult to compare directly:

- Drivetrain layout (FWD, RWD, AWD)
- Tire category and compound
- Power-to-weight potential
- Elevation gain and course characteristics
- Platform constraints and known mechanical advantages

The result is a **normalized performance index** that can be used to:
- Compare drivers across different cars
- Analyze setup effectiveness
- Evaluate platform efficiency
- Identify over- and under-performing combinations

DPAC is not intended to determine winners, enforce parity, or replace classing systems.

---

## Design Philosophy

- **Transparency over authority**  
  All coefficients, assumptions, and math are explicit and inspectable.

- **Modularity over rigidity**  
  Factors can be tuned, swapped, or disabled depending on event, discipline, or dataset.

- **Insight over absolutes**  
  DPAC highlights trends and deltas — not definitive truth.

- **Experimental by intent**  
  This system is meant to evolve through critique, testing, and iteration.

---

## Scope & Use Cases

DPAC is particularly suited for:
- Autocross analysis
- Hillclimb events with elevation variance
- Time trials across mixed platforms
- Internal team benchmarking
- Data visualization and post-event analysis

It is **not** designed for:
- Official results or rule enforcement
- Class replacement
- Protest resolution
- Prize or championship determination

---

## Repository Contents

This repository may include:
- Core DPAC calculation logic
- Adjustment coefficient definitions
- Example datasets and test cases
- Analysis scripts and tooling
- Documentation and methodology notes

Structure and implementation may change as the model evolves.

---

## Status

**Active experimental development**

Expect:
- Breaking changes
- Revised coefficients
- Reworked assumptions
- Incomplete documentation in early stages

Stability is not guaranteed.

---

## Disclaimer

DPAC is an independent, experimental analytics system.  

All outputs are **informational only**.

No claim is made regarding accuracy, fairness, or suitability for competitive regulation.  
Use at your own risk.

---

## License

MIT License  
See `LICENSE` for full terms.

---

## Affiliation

Developed within the **Activism Motorsports** ecosystem as part of an ongoing effort to explore data-driven insight in grassroots and amateur motorsports.

---

## Contributing

Discussion, critique, and experimentation are encouraged.

If you:
- Disagree with a coefficient
- Have better data
- Want to test edge cases
- Want to extend the model

Open an issue or submit a pull request with context and reasoning - you can also contact me directly at ActivismMotorsports[at]GMail[dot]com

---

*DPAC does not claim truth - it invites better questions.*
