# From OpenUSD to DSX: NVIDIA's Modular Physical-Simulation Infrastructure for Digital Twins, Robotics, and AI Factories

> **Status:** Working Draft v0.1 — [Call for Co-Authors](CALL_FOR_AUTHORS.md)
>
> **Lead Author:** Frank ([@tsubasakong](https://github.com/tsubasakong))
>
> **Co-Authors:** *Seeking contributors — see [CALL_FOR_AUTHORS.md](CALL_FOR_AUTHORS.md)*

---

## Abstract

This paper argues that NVIDIA's physical-simulation offering is best understood not as a monolithic Omniverse application, but as a layered infrastructure for digital twins, robotics, and AI factories. In this interpretation, OpenUSD is the interoperability and composition substrate; Omniverse libraries and the Kit SDK form the application-construction runtime; App Streaming provides cloud and browser delivery; Warp, PhysX, RTX, CUDA-X, and related components supply the acceleration layer; and NVIDIA Blueprints package these capabilities into deployable vertical workflows.

The analysis combines a documentation-grounded architecture review, a short timeline of platform evolution, and three case studies: DSX for AI factories, robotics workflows built around Isaac Sim and Newton, and CAE/CFD workflows built around Kit-CAE and Omniverse physics-digital twin blueprints. The central result is that NVIDIA's industrial significance lies in connecting interoperable scene data, GPU-native simulation, and blueprint-packaged deployment rather than in any single simulator considered in isolation.

---

## 1 Introduction

Physical AI, industrial digital twins, and AI-factory operations all place new pressure on simulation systems. The relevant challenge is no longer only how to run a physics kernel quickly. It is how to organize data exchange, scene composition, simulation services, delivery, and vertical deployment in a way that lets multiple teams work on a shared operational model. This is why the right unit of analysis is simulation infrastructure rather than a standalone application or engine.

NVIDIA's current portfolio is especially revealing in this respect. Official Omniverse overview materials now describe the platform as a development stack for building and operating 3D applications and services at scale, built on OpenUSD and packaged through modular APIs, SDKs, services, and blueprints. Read in that light, what was once commonly described as "Omniverse" appears more clearly as a layered system that combines OpenUSD-centered interoperability, application runtimes, GPU-native simulation libraries, deployment pathways, and blueprint-packaged industry workflows.

The paper advances a three-part argument: NVIDIA is moving from platform branding toward modular infrastructure; interoperability through OpenUSD, Exchange SDK tooling, and SimReady matters alongside raw GPU performance; and NVIDIA Blueprints industrialize the stack by turning those components into reusable, domain-oriented workflows. DSX is treated as the anchor case because it brings OpenUSD digital twins, SimReady assets, App Streaming, accelerated simulation, a web-facing front end, and role-specific operations into one reference workflow. Robotics and CAE then serve as comparison domains that test whether the same infrastructure logic extends beyond AI-factory scenarios.

---

## 2 Method and Main Argument

The method is a documentation-grounded architecture review combined with a short timeline analysis and three comparative case studies. The first analytical pass decomposes the stack into layers: data model, runtime, delivery, acceleration, and vertical workflow packaging. The second pass follows the workflow from data exchange and ETL through OpenUSD authoring and composition to application delivery. The third pass examines how the same infrastructure is expressed in AI-factory, robotics, and CAE settings.

**Main result.** NVIDIA's physical simulation infrastructure is best understood as an OpenUSD-centered, library-first, blueprint-packaged stack whose industrial significance lies in connecting interoperable scene data, GPU-native simulation, and deployable vertical workflows across AI factories, robotics, and CAE.

> **Contribution opportunity:** This section would benefit from additional methodological rigor, e.g., a formal framework for comparing simulation infrastructure stacks, or a systematic review of how other vendors (Unity, MuJoCo ecosystem, Gazebo/ROS) organize equivalent capabilities.

---

## 3 Architectural Map of the NVIDIA Stack

*[See architecture diagram in the main repo: `assets/architecture-layers.svg`]*

The stack becomes easier to understand when its layers are separated by function:

1. **Interoperability and semantics** — OpenUSD, Exchange SDK, SimReady
2. **Acceleration and simulation** — Warp, PhysX, RTX, CUDA-X, Newton, PhysicsNeMo
3. **Runtime and application construction** — Kit SDK, Omniverse libraries
4. **Delivery and orchestration** — App Streaming, containers, Helm, OSMO
5. **Vertical workflows** — DSX, Isaac Sim/Lab, Kit-CAE, NVIDIA Blueprints

The visual emphasis on an "interoperability spine" is deliberate. OpenUSD is not itself a physics engine. It is the shared scene and composition substrate that lets data and semantics move through the stack. SimReady extends that substrate toward simulation semantics rather than generic 3D exchange alone. This is also why the ratification of OpenUSD Core Specification 1.0 in December 2025 matters to the argument: the standards base beneath scene composition is getting more formal at the same time that NVIDIA's own stack is becoming more modular.

> **Contribution opportunity:** Detailed comparison of how the OpenUSD composition model (sublayers, references, payloads, variants) is actually used in production digital twin workflows. Are composition arcs used as intended? Where do they break down?

---

## 4 OpenUSD Workflows as the Backbone of the Stack

NVIDIA's infrastructure only makes sense if OpenUSD is treated as more than a file format. OpenUSD documentation emphasizes stages, layers, and composition arcs, while NVIDIA's developer guidance turns those concepts into an operational workflow for simulation-oriented asset exchange, authoring, services, and deployment.

The most important OpenUSD move is not "exporting to USD" once. It is authoring scenes so that geometry, metadata, engineering assumptions, and domain-specific simulations remain separable and recomposable across layers and teams. That is why composition arcs matter: they preserve modularity when scenes must be extended into scenario variants, linked simulations, or downstream services.

SimReady is important in this sequence because it pushes interoperability toward simulation semantics rather than generic 3D exchange alone. Official SimReady guidance frames these assets as OpenUSD-based building blocks that add metadata, semantics, non-visual sensor attributes, and physical properties so they can be reused across multiple simulation environments.

> **Contribution opportunity:** Real-world experiences with SimReady asset creation and reuse. How much effort does it take to make assets truly "SimReady"? What metadata is most/least useful in practice?

---

## 5 DSX as the Anchor Case Study

DSX is the strongest single case for the paper's argument because it brings the layers together in one reference workflow. Official documentation and the public repository present DSX as a developer blueprint that includes a 50-acre AI-factory geometry set, a front-end web application, simulation-ready assets, thermal hot-aisle data, sample GB200 and GB300 NVL72 configurations, electrical loading simulation, and container- and streaming-oriented deployment paths.

The DSX overview materials explicitly enumerate user roles for design engineers, network administrators, mechanical engineers, electrical engineers, reviewers, and AI engineers. This multi-role framing matters because it shows that the blueprint is not only a visualization demo. It is a coordination model for moving shared scene data between specialists, simulations, and operational review.

DSX also supports a balanced critique. Both the docs and repository make clear that the blueprint is a starting point for developers, not a turn-key product. That wording is not a weakness for this paper. It is evidence that NVIDIA's industrial strategy currently depends on demonstrating reusable architectural patterns while parts of the surrounding library ecosystem are still maturing.

> **Contribution opportunity:** Anyone who has deployed or evaluated DSX in a real data center planning context — your experience would make this section dramatically stronger.

---

## 6 Industry Applications

### AI Factories and Data Centers

AI-factory workflows provide the clearest full-stack story. In this domain, OpenUSD digital twins are used to represent facilities, systems dependencies, and scenario variants; streamed interfaces broaden access across specialist and non-specialist roles; and blueprint packaging makes the infrastructure legible as a deployable workflow rather than as a set of disconnected tools.

### Robotics

Robotics supplies the strongest comparative case because the official Isaac Sim positioning closely mirrors the layered reading advanced in this paper. Isaac Sim is described as an open-source reference framework built on Omniverse libraries for robotics simulation, testing, and synthetic data generation. It can ingest CAD, URDF, and captured data, convert these inputs into USD-based scenes, connect to Isaac Lab for robot learning, and extend into Newton. In other words, robotics repeats the same stack logic in a different vertical: shared scene data, accelerated physics, learning loops, and packaged development workflows.

OSMO further reinforces this reading by providing orchestration across the full Physical AI pipeline — from training to simulation to hardware testing — in a declarative YAML format.

> **Contribution opportunity:** Sim-to-real transfer results using Isaac Sim/Lab. Performance benchmarks comparing Newton vs. MuJoCo. OSMO deployment experiences at scale.

### CAE and CFD

CAE and CFD provide a third comparative case that helps move the paper beyond a factory-centric reading. Kit-CAE is explicitly documented as a sample that shows how to combine multiple NVIDIA technologies for CAE data. The November 2024 Omniverse physics-digital twin blueprint made the packaging logic even more visible: the CAE blueprint combined Omniverse APIs, PhysicsNeMo, app streaming, and reference deployment components so software vendors could build interactive engineering twins rather than separate solver and visualization silos.

> **Contribution opportunity:** PhysicsNeMo surrogate model accuracy compared to traditional solvers. Kit-CAE integration experiences. ISV adoption patterns.

---

## 7 Development Progress and Maturity Assessment

| Date | Milestone |
|------|-----------|
| May 2024 | Kit 106 pivots toward developer-facing infrastructure |
| Aug 2024 | NIM Agent Blueprints launch |
| Oct 2024 | "NVIDIA Blueprints" becomes the lasting umbrella term |
| Nov 2024 | CAE digital twin blueprint |
| Oct 2025 | DSX blueprint introduced |
| Dec 2025 | OpenUSD Core Specification 1.0 ratified |
| Mar 2026 | DSX GA; OSMO open-sourced |

The maturity picture is uneven by design. Some pieces already read as relatively mature infrastructure: OpenUSD-centered asset flows, Kit as a runtime, and streamed delivery models. Other elements are better read as emerging building blocks. DSX itself reinforces this interpretation because it is explicitly framed as a starting point and reference implementation, not as a sealed enterprise product.

What matters analytically is that the trajectory is coherent. The story is not just one of adding features. It is a move toward developer-centered runtimes, stronger standards alignment, modular libraries, and workflow packaging through Blueprints.

---

## 8 Future Perspective

1. **Standards deepening.** AOUSD working groups and follow-on core specifications can make the interoperability layer more stable and more credible across industrial ecosystems.
2. **Web and browser delivery.** App Streaming, WebRTC clients, and browser-facing OpenUSD workflows make simulation interfaces available to more roles and more devices.
3. **Capture-to-simulation convergence.** Neural reconstruction and Gaussian-splat-based scene capture are moving closer to the simulation workflow.
4. **Differentiable simulation.** Warp and Newton point toward tighter integration between physics simulation, optimization, and AI-driven control.
5. **Agentic operations.** Blueprint packaging and NIM-oriented orchestration suggest a future in which simulation services are tied more directly to AI agents, monitoring workflows, and decision support.

---

## 9 Conclusion

NVIDIA's physical-simulation strategy is most persuasive when read as a layered infrastructure rather than as a single platform. OpenUSD provides the interoperability and composition substrate. Kit and Omniverse libraries provide the developer-facing runtime. App Streaming extends the stack into collaborative delivery. Warp, PhysX, RTX, CUDA-X, and related components provide the acceleration layer. Blueprints package the result into sector workflows.

DSX is the strongest current example because it makes the whole pattern legible in one place. It shows how interoperable scene data, GPU-native simulation, and workflow packaging can be combined for AI-factory use cases while still exposing important questions about maturity, modularization, and productionization.

---

## References

1. NVIDIA Developer. "Omniverse Libraries." https://developer.nvidia.com/omniverse
2. NVIDIA Docs. "Introduction — Omniverse Developer Overview." https://docs.omniverse.nvidia.com/dev-overview/latest/introduction.html
3. NVIDIA Docs. "Platform Overview — Omniverse Developer Overview." https://docs.omniverse.nvidia.com/dev-overview/latest/platform-overview.html
4. NVIDIA Docs. "Developer Guide Overview — Omniverse Developer Guide." https://docs.omniverse.nvidia.com/dev-guide/latest/overview.html
5. OpenUSD. "USD Frequently Asked Questions." https://openusd.org/22.08/usdfaq.html
6. NVIDIA Technical Blog. "How to Use OpenUSD." https://developer.nvidia.com/blog/how-to-use-openusd/
7. NVIDIA Docs. "SimReady Overview." https://docs.omniverse.nvidia.com/simready/latest/index.html
8. NVIDIA Docs. "Overview — Omniverse DSX Blueprint." https://docs.omniverse.nvidia.com/dsx/latest/overview.html
9. NVIDIA-Omniverse-blueprints. "omniverse-dsx-blueprint-for-ai-factories." https://github.com/NVIDIA-Omniverse-blueprints/omniverse-dsx-blueprint-for-ai-factories
10. NVIDIA Docs. "Kit 106.0 Release Highlights." https://docs.omniverse.nvidia.com/dev-guide/latest/release-notes/106_0_highlights.html
11. NVIDIA Docs. "Application Streaming — kit-app-template." https://docs.omniverse.nvidia.com/kit/docs/kit-app-template/108.0/docs/streaming.html
12. NVIDIA Developer. "NVIDIA Isaac Sim." https://developer.nvidia.com/isaac/sim
13. NVIDIA Developer. "NVIDIA Warp." https://developer.nvidia.com/warp-python
14. NVIDIA Docs. "Computer Aided Engineering Guide for Kit Applications." https://docs.omniverse.nvidia.com/guide-kit-cae/latest/index.html
15. NVIDIA Technical Blog. "Rapidly Create Real-Time Physics Digital Twins with NVIDIA Omniverse Blueprints." https://developer.nvidia.com/blog/rapidly-create-real-time-physics-digital-twins-with-nvidia-omniverse-blueprints/
16. NVIDIA Newsroom. "NVIDIA Releases Vera Rubin DSX AI Factory Reference Design." https://nvidianews.nvidia.com/news/nvidia-releases-vera-rubin-dsx-ai-factory-reference-design-and-omniverse-dsx-digital-twin-blueprint-with-broad-industry-support
17. NVIDIA Blog. "NVIDIA Launches Omniverse DSX Blueprint." https://blogs.nvidia.com/blog/omniverse-dsx-blueprint/
18. NVIDIA Blog. "From Prototype to Prompt: NVIDIA Blueprints Fast-Forward Next Wave of Enterprise Generative AI." https://blogs.nvidia.com/blog/nim-agent-blueprints/
19. The Alliance for OpenUSD. "Alliance for OpenUSD Announces Core Specification 1.0." https://aousd.org/news/core-spec-announcement/
20. The Alliance for OpenUSD. "OpenUSD Core Spec 1.0 is Here: Now We Need You." https://aousd.org/blog/foundations-of-open-3d-development-introducing-aousd-core-specification-1-0/
21. NVIDIA. "OSMO — Developer-first platform for scaling Physical AI workloads." https://github.com/NVIDIA/OSMO
22. NVIDIA. "PhysicsNeMo — Open-source deep-learning framework for physics-ML." https://github.com/NVIDIA/physicsnemo
23. Newton Physics. "Newton — GPU-accelerated physics simulation engine." https://github.com/newton-physics/newton
