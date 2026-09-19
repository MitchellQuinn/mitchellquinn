# Mitchell Quinn

**Software Engineer · Automation, Controls & Verification · Virtual Commissioning**

Software engineer with 10+ years of experience building production systems, asynchronous services, TCP/IP integrations, validation tooling, and SLA-sensitive client platforms.

**I’m increasingly interested in where digital systems interact with the physical world** — controls software, robotics, virtual commissioning, industrial integration, perception, and the engineering needed to verify that real systems behave as intended.

My current work applies a production-software background to automation and physical-system engineering: explicit interfaces, deterministic behaviour, fault handling, reproducible builds, commissioning-style testing, traceable evidence, and careful distinction between what a system is intended to do and what has actually been demonstrated.

> Build the system. Define the contract. Automate the checks. Preserve the evidence. Inspect the failure. Improve the next run.

---

## Start here

### Virtual Commissioning — PLC-Controlled Weight Sorting Cell

[github.com/MitchellQuinn/vc-weight-sorter-cell](https://github.com/MitchellQuinn/vc-weight-sorter-cell)

A virtual commissioning project coupling a **CODESYS PLC** to a deterministic **Unity plant** over **Modbus TCP**.

The PLC owns machine sequencing, operating modes, routing, interlocks, fault/reset policy and production state. Unity owns the simulated physical equipment, parcel behaviour, sensor feedback, fault injection and operator interface.

The project includes:

* IEC 61131-3 Structured Text control logic
* versioned Modbus process-image contracts
* heartbeat and communications-freshness monitoring
* HMI ownership and synchronisation
* controlled sensor, actuator and communications fault injection
* deterministic plant simulation
* reproducible build and validation tooling
* commissioning-style FAT execution and evidence capture

Current validation includes **217 managed tests**, Unity Edit/Play Mode test suites, Windows player validation and an offline CODESYS compile with zero errors and warnings.

A 16-case FAT records **12 operator-observed passes**, with the remaining blocked, partial or pending cases retained explicitly rather than treated as completed acceptance.

**Evidence of:** controls-software thinking, PLC/plant integration, virtual commissioning, industrial communications, system ownership boundaries, failure recovery, acceptance testing and engineering evidence discipline.

---

### Bounded Monocular Perception

[github.com/MitchellQuinn/bounded-monocular-perception](https://github.com/MitchellQuinn/bounded-monocular-perception)

A fixed-camera perception system for estimating the distance and yaw of a known vehicle in a constrained scene.

The project spans:

* Unity synthetic-data generation
* OpenCV preprocessing
* PyTorch model training and evaluation
* ChArUco camera calibration
* live-local inference
* PySide6 runtime tooling
* compatibility checks and trace capture
* incident-style failure analysis

The interesting part is not simply the model result. The project follows the system from synthetic validation into composed live inference and investigates what degrades when camera alignment, localisation, foreground extraction and representation construction become part of the runtime.

**Evidence of:** perception engineering, simulation-to-runtime integration, calibration, experimental design, diagnostic tooling and bounded evaluation.

---

### Industrial Sound Anomaly Detection

[github.com/MitchellQuinn/industrial-sound-anomaly-detection](https://github.com/MitchellQuinn/industrial-sound-anomaly-detection)

An end-to-end machine-pump anomaly-detection project using custom spectral representations and a compact 2D CNN.

The initial validation result reached **94.79% accuracy / 0.9926 ROC AUC**, while a stricter unseen-machine holdout exposed a significant cross-unit generalisation gap.

That gap is part of the project rather than something hidden by the headline metric.

**Evidence of:** signal processing, applied ML, evaluation design and investigation of generalisation failure.

---

## Other engineering and R&D work

### ClaimLint

[github.com/MitchellQuinn/claimlint](https://github.com/MitchellQuinn/claimlint)

Repository-claim auditing tooling that separates claims from supporting evidence and produces structured, validation-controlled outputs.

### Agent Working Ledger

[github.com/MitchellQuinn/agent-working-ledger](https://github.com/MitchellQuinn/agent-working-ledger)

A durable execution-state format and supporting tooling for long-running engineering-agent tasks, designed around interruption, resumption, handoff and inspectable validation state.

### WorkOverCV

[github.com/MitchellQuinn/workovercv](https://github.com/MitchellQuinn/workovercv)

An evidence-bounded repository-analysis workflow for producing reviewable technical work profiles without turning repository activity into an automated competence score.

### Zero–Infinity Algebra

[github.com/Zero-Infinity-Algebra/ZIA](https://github.com/Zero-Infinity-Algebra/ZIA) · [DOI 10.5281/zenodo.18280702](https://doi.org/10.5281/zenodo.18280702)

Independent numerical-representation research investigating how information can be preserved when clipping, saturation, floors and singularities collapse distinguishable computational states.

The work resulted in a formal treatment, reference implementation and case studies. I ultimately concluded that the approach did not demonstrate sufficient practical advantage over existing engineering methods and closed the investigation on that basis.

---

## Engineering through-line

The domains vary, but the recurring engineering concerns are remarkably consistent:

* clear ownership and system boundaries
* explicit communications and data contracts
* deterministic and inspectable behaviour
* automated validation
* fault injection and failure analysis
* reproducible builds and run artefacts
* separation of commanded, reported and observed state
* traceable evidence for technical claims
* recovery after partial failure or uncertain execution
* honest recording of unresolved limitations

I am particularly drawn to systems where software does not merely manipulate information but **causes, measures or constrains behaviour in the physical world**.

---

## Current focus

I am extending this work into **ROS 2, robot manipulation and commissioning-style acceptance testing**, with particular interest in robotics, automation, controls software, system integration, verification and remote-handling environments.

The goal is not simply to make a robot complete a nominal task. I am interested in what happens when sensors disagree, communications go stale, execution is interrupted, state becomes uncertain, or the system has to demonstrate that it is safe and ready to continue.

---

## Technical areas

**Automation and controls**
CODESYS · IEC 61131-3 Structured Text · Modbus TCP · machine sequencing · modes · permissives · interlocks · fault/reset/rearm behaviour · cyclic I/O · process images · HMI contracts · virtual commissioning · fault injection · FAT-style testing

**Software engineering**
C# · .NET · Python · SQL · JavaScript · asynchronous and multithreaded services · TCP/IP · ASP.NET/MVC · SQL Server · automated testing · CLI tooling · Git · Linux · Windows · technical documentation

**Simulation and physical-system integration**
Unity · deterministic plant simulation · sensor/actuator modelling · synthetic data · runtime diagnostics · structured traces · reproducible engineering environments

**Perception and applied ML**
PyTorch · OpenCV · NumPy · pandas · CNNs · monocular geometry · camera calibration · synthetic-data generation · signal processing · evaluation design · generalisation testing

---

## Background

I have more than a decade of professional software-engineering experience across production systems, services, data workflows, client-facing platforms, systems integration and operational support.

Earlier work includes high-volume asynchronous processing systems, TCP/IP services, invoicing and payment platforms, database and migration tooling, automated UI testing, custom client software, and cross-disciplinary R&D work involving imaging, chemistry and mechanical-engineering environments.

After a career break, I returned to sustained technical work through independent engineering and R&D projects. The current portfolio is the result of that return and increasingly reflects the direction I want to continue in: **software engineering applied to automation and physical systems**.

---

## Contact

**Email:** [mitchell.quinn@starcroft.net](mailto:mitchell.quinn@starcroft.net)
**GitHub:** [github.com/MitchellQuinn](https://github.com/MitchellQuinn)
