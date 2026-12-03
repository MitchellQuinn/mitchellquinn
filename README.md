# Mitchell Quinn

**Software Engineer · Systems Integration · Verification · Applied Machine Learning**

Software engineer with 15+ years of experience building production systems, asynchronous services, TCP/IP integrations, validation tooling, and SLA-sensitive client platforms.

A recurring characteristic of my engineering career has been the ability to enter unfamiliar technical domains, acquire the knowledge necessary to work effectively within them, and apply and extend my existing engineering capabilities.

The projects presented here span mathematics, signal processing, machine learning, computer vision and industrial control systems. Although their subject matter varies considerably, each provides evidence of my capacity to develop competence in new areas, tackle unfamiliar problems and critically evaluate the results of my work.

---

## Background

Across my 15+ years of professional software engineering, my work has included high-volume asynchronous processing systems, TCP/IP services, invoicing and payment platforms, data workflows, database and migration tooling, automated UI testing, custom client software, systems integration and operational support. I have also undertaken cross-disciplinary R&D work involving imaging, chemistry and mechanical-engineering environments.

After a career break, I returned to sustained technical work through independent engineering and R&D projects.

---

## Selected engineering projects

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

The integration and validation work addresses system ownership boundaries, fault handling and recovery as well as nominal machine behaviour.

Current validation includes **217 managed tests**, Unity Edit/Play Mode test suites, Windows player validation and an offline CODESYS compile with zero errors and warnings.

A 16-case FAT records **12 operator-observed passes**, with the remaining blocked, partial or pending cases retained explicitly rather than treated as completed acceptance.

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

The evaluation follows the system from synthetic validation into composed live inference, using diagnostic tooling to investigate what degrades when camera alignment, localisation, foreground extraction and representation construction become part of the runtime.

---

### Industrial Sound Anomaly Detection

[github.com/MitchellQuinn/industrial-sound-anomaly-detection](https://github.com/MitchellQuinn/industrial-sound-anomaly-detection)

An end-to-end machine-pump anomaly-detection project using custom spectral representations and a compact 2D CNN.

The best tracked random clip-split run reached **94.79% clip accuracy (ROC AUC 0.9926)**. The two unseen-unit runs reached **61.86% and 64.71% clip accuracy**.

The investigation distinguishes the demonstrated in-distribution performance from the unresolved challenge of generalising to unseen hardware.

---

## Further engineering and R&D work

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

The work resulted in a formal treatment, reference implementation and case studies. I concluded that the results did not demonstrate sufficient practical advantage over existing engineering methods to warrant further development and closed the investigation on that basis.

---

## Engineering through-line

Across these domains, my work emphasises:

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

This includes distinguishing what a system is intended to do from what has actually been demonstrated.

> Build the system. Define the contract. Automate the checks. Preserve the evidence. Inspect the failure. Improve the next run.

---

## Current engineering interests

I am particularly drawn to systems where software does not merely manipulate information but **causes, measures or constrains behaviour in the physical world**. This interest includes robotics, automation, controls software, perception, industrial integration, verification and remote-handling environments. I am extending my recent work in this area into **ROS 2, robot manipulation and commissioning-style acceptance testing**.

The goal is not simply to make a robot complete a nominal task. I am interested in what happens when sensors disagree, communications go stale, execution is interrupted, state becomes uncertain, or the system has to demonstrate that it is safe and ready to continue.

---

## Technical areas

**Software engineering**  
C# · .NET · Python · SQL · JavaScript · asynchronous and multithreaded services · TCP/IP · ASP.NET/MVC · SQL Server · automated testing · CLI tooling · Git · Linux · Windows · technical documentation

**Perception and applied ML**  
PyTorch · OpenCV · NumPy · pandas · CNNs · monocular geometry · camera calibration · synthetic-data generation · signal processing · evaluation design · generalisation testing

**Simulation and physical-system integration**  
Unity · deterministic plant simulation · sensor/actuator modelling · synthetic data · runtime diagnostics · structured traces · reproducible engineering environments

**Automation and controls**  
CODESYS · IEC 61131-3 Structured Text · Modbus TCP · machine sequencing · modes · permissives · interlocks · fault/reset/rearm behaviour · cyclic I/O · process images · HMI contracts · virtual commissioning · fault injection · FAT-style testing

---

## Contact

**Email:** [mitchell.quinn@starcroft.net](mailto:mitchell.quinn@starcroft.net)  
**GitHub:** [github.com/MitchellQuinn](https://github.com/MitchellQuinn)
