# Zahra Farrokhi, M.Sc.

**Engineering & Project Management · Oil & Gas / EPC · Industrial AI & Digital Transformation · Technical Product Development**

I’m a mechanical engineer with **20 years of experience**, including **10 years in engineering and project management teams**. My background is in the delivery of major refinery, gas-processing, petrochemical, offshore oil and gas, and power projects. I’ve served as a Project Engineering Superintendent, Senior Project Engineer, Project Change Manager, and Project Manager. My work has covered multidisciplinary engineering, client approvals, vendor packages, procurement interfaces, and construction support.

I’ve also worked on the **equipment manufacturer’s side**, where a project specification becomes an RFQ, an engineering decision, a quotation, and a production and delivery commitment. That experience helps me see where a requirement is unclear, what a vendor needs to substantiate, and where a late technical decision will affect procurement or construction. Industrial AI is an extension of that work. My recent responsibilities include technical product ownership, requirements engineering, AI-assisted workflow development, and bringing engineering and quotation tools into controlled daily use. I focus on how engineering decisions are made, checked, documented, and approved, rather than treating automation as a substitute for engineering judgment.

[LinkedIn](https://www.linkedin.com/in/zahra-farrokhi-24148955/) · [EPC delivery](#the-epc-side) · [Projects](#selected-engineering-projects) · [BatuQ](#batuq) · [Portfolio examples](#portfolio-examples) · [Writing](#technical-writing-and-speaking) · [Training](#professional-training)

---

## Selected engineering projects

| Project | My role and contribution |
| :-- | :-- |
| **Abadan Refinery Upgrading Project** · ODCC, in cooperation with SINOPEC | As Project Engineering Superintendent / Senior Project Engineer, coordinated engineering disciplines, vendor kickoffs, and client approvals. Worked across engineering, procurement, manufacturers, and construction teams to resolve technical issues and keep deliverables moving. |
| **Tabriz and Shiraz refinery projects** · ODCC | As Project Change Manager, assessed the schedule and cost effects of design, procurement, and construction changes. Prepared variation requests and change-order documentation, and checked invoices against technical and contractual requirements. |
| **Amur Gas Chemical Complex** · FDAN / Daxner Shanghai | Coordinated technical work, schedules, purchasing plans, model reviews, and client approvals for petrochemical equipment packages, working with suppliers and engineering teams across countries. |
| **Bid Boland II Gas Refinery** · Sazeh Consultants | Coordinated piping and process deliverables and their interfaces with other disciplines, supported procurement and construction, and taught PDMS to project engineering staff. |
| **South Pars offshore developments** | Developed piping models, layouts, isometrics, and plant specifications. On Phases 13/14, built PDMS catalogues and specifications and checked the model against vendor documents, datasheets, and jacket and topside interfaces. |
| **Ramin Power Plant expansion** · Hirbod Niroo | As Deputy Engineering Manager, coordinated the balance-of-plant engineering disciplines, reviewed equipment requisitions and vendor documents, and checked design progress with the project team. |
| **Abadan pump stations and product terminals** | Project-engineering coordination on the pump-station and terminal scope at ODCC. |
| **Maleic Anhydride Petrochemical Plant, Bandar-e Mahshahr** | As Deputy Engineering Manager, set up multidisciplinary design reviews and coordinated the management-contractor interface; reviewed mechanical design criteria and static-equipment datasheets. |
| **Tabriz, Kangan and Alaye Mahestan petrochemical projects** | Coordinated powder and pellet handling package work across vendors, client approvals, technical documentation and purchasing plans. |
| **Dehloran Petrochemical** | Coordinated the feeder measuring package scope and its technical and procurement interfaces. |
| **South Pars Phase 12** | Worked on mechanical static-equipment engineering for the offshore development. |
| **South Pars Phases 6/7/8, 9/10 and 17/18** | Modelled offshore jackets and topsides and contributed to structural and installation drawings at IOEC. |
| **Bahregansar, Salman and Reshadat** | Worked on pump-station manifold and offshore pipeline drawing packages. |
| **Early industrial and infrastructure design** | Mechanical and structural drafting and modelling for industrial equipment, steelwork and infrastructure, including airport and metro project work. |

## The EPC side

At **ODCC**, my refinery work brought together engineering disciplines, the client, equipment manufacturers, procurement, and construction contractors. On the Abadan upgrade, I coordinated design and 3D model reviews, vendor kickoffs, and document approvals with the client and the SINOPEC consortium interface. On the Tabriz and Shiraz refinery work, I assessed what changes in design, purchasing, and construction meant for the contract, schedule, and cost.

- **Engineering:** Plan multidisciplinary deliverables, resolve discipline interfaces, review specifications and models, and bring decisions to the client.
- **Procurement:** Support requisitions and bid evaluations, coordinate vendor meetings, review supplier documents, and follow approvals that affect purchasing and delivery.
- **Construction interface:** Resolve design questions affecting installation, track engineering actions, and assess the consequences of changes against scope, schedule, and cost.
- **Project controls:** Set milestones and reporting priorities, follow risks and corrective actions, and substantiate variations with technical and contractual records.

## The manufacturer’s side

At **Batu Valve Türkiye**, my project work has included reviewing ball-valve RFQs, specifications and datasheets; coordinating clarifications for quotations; and working with customers, engineering, manufacturing, procurement, and suppliers. That perspective matters on EPC projects: the wording of a requirement affects which options can be offered and what evidence the project will receive. My role connects customer requirements with design, manufacturing and supplier capabilities, clarifies deviations, and tracks technical and commercial actions that affect delivery. More recently, I have also defined and reviewed the workflow from RFQ interpretation and specification checks through quotation preparation and CRM reconciliation. I translate engineering and commercial discrepancies into requirements, acceptance criteria and repeatable tests, prioritise corrective actions, and coordinate AI-assisted development with the needs of daily operations.

## BatuQ

**An evidence-grounded engineering and quotation workflow for industrial ball valves.** I led its product design and transition from internal development toward controlled daily use. My responsibilities include defining engineering and commercial requirements, designing review and acceptance criteria, directing AI-assisted implementation, prioritising defects, and evaluating the resulting workflow against real engineering needs.

### Architecture and workflow

**RFQ intake → engineering review → evidence retrieval → pricing → human decision**

The workflow combines AI-assisted reading of RFQ documents and images with deterministic validation and calculation. It produces a **four-sheet review workbook** for the draft quotation, engineering findings, historical evidence, and pricing methods. Each view answers a different question; the sheets are not four separate agents.

- **Orchestration:** The working direction is a native Python workflow with defined stages and review gates. The AI helps interpret documents and investigate ambiguity; domain tools retrieve records, validate inputs, and calculate prices.
- **Contracts:** Structured decision and workflow contracts carry the request, proposed configuration, evidence and review status. They distinguish an unknown value from a confirmed one, an alternative from a base item, and an internal estimate from an approved offer.
- **Skills, hooks and agents:** We evaluated reusable playbooks, event-triggered checks and specialist agents as design options. AI coding and independent review were part of development. The portfolio does not claim those assistants run the quotation pipeline, or that a third-party agent orchestrator powers it.

### What we verify

| Check | What it prevents |
| :-- | :-- |
| **Source and line-item traceability** | Missing or conflicting requirements getting silently filled in, or a quantity being attached to the wrong line after a revision. |
| **Technical and commercial comparability** | Using the wrong quotation as a price anchor. Configuration, quantity, currency, scope and price basis matter. If a reference covers five lines and the draft covers four, no difference is shown between the full totals. |
| **Pricing and release controls** | Independent methods are compared rather than blindly averaged. Where evidence supports it, the workflow can show a draft estimate; if it does not, the gap stays visible for engineering review. An estimate is not permission to send an offer. |
| **Independent evaluation** | Freeze the draft before opening a reference answer, then compare on a like-for-like basis. Synthetic and regression tests exercise the controls; reviewed findings can support future changes without rewriting the original decision. |

**Status (December 2026):** In controlled daily internal use for preparing draft quotations, with engineering and commercial review. The previous workflow remains a temporary comparison reference. Validation and error correction are ongoing; independent production accuracy, time or cost savings, autonomous approval, and autonomous learning are not claimed. This public portfolio describes my role and general methods using illustrative examples. Company source code, customer documents, quotation records and internal pricing data are not shared.

## Portfolio examples

These simplified scenarios illustrate the type of engineering and commercial reasoning I work on. They are synthetic, not customer cases or demonstrations of independently certified product performance.

| Example | Decision and review |
| :-- | :-- |
| **Specification completeness** | A missing end connection is resolved only from a relevant project document; conflicting requirements remain on hold for engineering review. |
| **Comparable commercial evidence** | A historical quotation is considered only when its product configuration, scope, currency, and commercial basis are relevant. Ineligible evidence is excluded. |
| **Quotation quality and regression** | Preserve the initial draft, compare equivalent line items against an independent reference, classify differences, and turn recurring defects into acceptance tests. |
| **Operational handover** | Keep draft preparation, exception handling, human review and release authority distinct; check line identity and commercial records during reconciliation. |

Related published work: [Bridging Mechanical Design and Industrial AI](https://viewer.joomag.com/valve-world-magazine-november-2026/0005516001792748109/p40). The selected articles below show the broader engineering and research context.

## Technical focus

**EPC & project delivery.** Multidisciplinary engineering coordination; FEED and detailed-design interfaces; model and vendor-document reviews; technical bid evaluation; procurement and construction support; client approvals; planning, reporting, and risk; contract changes, variations, and claims.

**Mechanical, piping & equipment.** Industrial ball valves and isolation applications; static equipment including vessels, exchangers and tanks; piping specifications, materials, supports and isometrics; layout and maintenance access; pump and packaged-equipment evaluation; offshore jackets, topsides and pipeline interfaces.

**Industrial AI & engineering data.** Technical product ownership; business-process automation; requirements and rules that can be tested; document-to-field traceability; source comparison and conflict handling; quotation comparability; audit trails; quantitative evaluation, regression testing and defect prioritisation; controlled adoption and human review.

## Engineering software

| Area | Tools and application |
| :-- | :-- |
| **Plant design and 3D coordination** | **AVEVA PDMS**: Design, Draft, Isodraft, Admin, and catalogue/specification development in Paragon and Specon. Model maintenance, piping layouts and isometrics; **Navisworks** and **BoCad** for model review and offshore coordination. Also Plant Wave, AutoCAD 2D/3D and Xsteel/Tekla Structures. |
| **Piping, equipment and process tools** | **CAESAR II** and **PIPENET** for piping stress and hydraulic work and review; **PVElite** for static equipment. Aspen BJAC and HTRI (heat-exchanger design training), TANK, Fisher valve sizing, PHA-Pro and IN-Tools. |
| **Mechanical CAD and FEA** | SolidWorks, CATIA, ANSYS/Workbench, Abaqus, LS-DYNA, HyperMesh and Moldflow. Project or academic use varies by tool. |
| **Engineering computation** | **MATLAB** M-files and GUI development for engineering modelling; C, VMD, LAMMPS and introductory PLC work. |
| **Industrial AI and software prototyping** | Python, SQL/PostgreSQL, JSON, REST APIs, Git/GitHub, VS Code and LLM-assisted document extraction. |
| **Project planning and communication** | **Microsoft Project** and **advanced Excel** for scheduling, progress tracking, and technical or commercial analysis. COMFAR, Visio, PowerPoint, Word and Microsoft 365. |
| **Historical visual tools** | 3ds Max, CorelDRAW and Adobe Photoshop. |

## Technical writing and speaking

| Year | Publication or event | Work |
| :-- | :-- | :-- |
| Scheduled for July 2027 | LNG Industry · planned issue | *Before the Algorithm: Engineering AI-Ready Equipment for LNG* |
| Planned for May 2027 | Hydrocarbon Processing · editorial schedule | *Ball-Valve Isolation for Critical Refinery and Petrochemical Services* |
| Planned for April 2027 | LNG Industry · editorial review | *Engineering Cryogenic Ball Valves Beyond Temperature Ratings: Sealing, Thermal Cycling and Reliable Isolation* |
| Scheduled for February 2027 | Hydrocarbon Engineering · print proof | *From seat integrity to fugitive emission control* |
| Scheduled for January 2027 | Chemical Processing · online | *9 Ways to Keep Valves Working in Slurry and Crystallizing Service* |
| Accepted · date not announced | Offshore Magazine · online | *Pigging Aging Offshore Pipelines* |
| 2026 | World Pipelines · December issue | [Reading between the pressure boundaries](https://www.worldpipelines.com/magazine/world-pipelines/december-2026/) |
| 2026 | Valve World · November print issue | [Bridging Mechanical Design and Industrial AI](https://viewer.joomag.com/valve-world-magazine-november-2026/0005516001792748109/p40) |
| 2026 | World Pipelines · online | [How compact ball-valve architecture changes layout, access, and maintenance](https://www.worldpipelines.com/special-reports/22102026/how-compact-ball-valve-architecture-changes-layout-access-and-maintenance-/) |
| 2026 | World Pipelines · January issue | [A compact alternative to traditional pigging systems](https://www.worldpipelines.com/magazine/world-pipelines/january-2026/) |
| 2025 | Valve World · November print issue | [Engineering the cold: Advances in cryogenic ball valve technology and reliability](https://valve-world.net/engineering-the-cold-advances-in-cryogenic-ball-valve-technology-and-reliability/), with Atilla Güven |
| 2025 | Valve World · October print issue | [Modernising pigging systems: A new era of maintenance with wafer pig ball valves](https://valve-world.net/modernising-pigging-systems-a-new-era-of-maintenance-with-wafer-pig-ball-valves/), with Atilla Güven |
| 2025 | Valve World · March print issue | *From Weight to Space: Why Offshore Platforms Need Pig Ball and Wafer Monoblock Ball Valves* ([issue contents, article starts on p. 28](https://viewer.joomag.com/valve-world-magazine-march-2025/0853348001740405717/p4)) |
| 2025 | Valve World · February print issue | [Advancing Gas Infrastructure: The Critical Role of Ball Valves in RMS and MRS Applications](https://viewer.joomag.com/valve-world-magazine-february-2025/0735637001737729010/p28) |
| 2024 | Valve World · December print issue | *Innovative Approaches in Hydrogen Valve Design: The Role of Additive Manufacturing in Overcoming Material Challenges* ([Batusan publication announcement](https://batusan.com/blog/30163/advancing-hydrogen-valve-technology/)) |
| 2024 | Valve World Expo & Conference · Düsseldorf | Presented *Next-gen pipeline maintenance: The move to pig ball valve technology* ([official programme, p. 9](https://valve-world-conference.com/wp-content/uploads/sites/20/2025/01/VW_conf_book2024.pdf#page=9)) |
| 2024 | Valve World · November print issue | [Maximizing Efficiency in LNG and CNG Stations: The Evolution of Ball Valve Technology](https://viewer.joomag.com/valve-world-magazine-november-2024/0039771001729695613/p14) |
| 2024 | Valve World · October print issue | [Wafer Monoblock Valves Advance Industrial Fluid Control](https://valve-world.net/wafer-monoblock-valves-advance-industrial-fluid-control/) |
| 2024 | Valve World · June print issue | [Shifting from Traditional Pigging Systems to Pig Ball Valve Technology](https://valve-world.net/traditional-pig-ball-valve/) |
| 2019 | 21st International Conference on Desalination and Renewable Energy · France | Presented [Renewable Energies in Iran before Economic Sanctions](https://doi.org/10.2139/ssrn.3344244) (SSRN) |
| 2012 | Quantum · academic publication | *Results of Finite Element Analysis of High Speed Forming Processes Using LS-DYNA*, with M. Jafarian |
| 2011 | Quantum · academic publication | *Micro robots in the internal inspection of pipes*, with M. Jafarian |

[Google Scholar](https://scholar.google.com/citations?user=9RX25OcAAAAJ&hl=en) · [Chemical Processing author profile](https://www.chemicalprocessing.com/home/contact/55418093/zahra-farrokhi)

## Professional training

| Area | Training provider | Courses and workshops |
| --- | --- | --- |
| Project delivery & feasibility | Aryana Business School / Aryana PM Institute | PRINCE2 Foundation (course); Project Management Based on the PMBOK Standard; Project Feasibility Analysis Using Excel and COMFAR; Practical Claims Management and Project Delay Analysis Workshop. |
| Risk & negotiation | Oil Design & Construction Company (ODCC) | Risk Management; Principles and Techniques of Negotiation. |
| International trade | Tehran Chamber of Commerce, Business Training Center | Comprehensive International Trade and Commercial Course. |
| Project planning, process safety & instrumentation | Novin Parsian Higher Education Center | Project Management Principles and Scheduling; Instrument Design; PLC 1; PFD and P&ID Design and HAZOP Study. |
| Equipment design, hydraulics & HVAC | Novin Parsian Higher Education Center | Process Equipment Design (Datasheets); Hydraulic Calculation and Sizing with PIPENET; HVAC Design; Pump Design, Calculations and Selection; Pressure Vessel Design with PVElite and ASME Section VIII, Division 1; Heat Exchanger Design with Aspen BJAC and HTRI; Storage Tank Design (TANK). |
| Piping design, construction & engineering software | Novin Parsian Higher Education Center | Piping Construction; Piping Design Workshop; Piping Material Selection; ASME B31.3 Process Piping Design; Piping Design; Fundamental Rules of Piping and Industrial Units; Equipment and Piping 3D Modelling with PDMS; Plant Wave and PDMS Draft; Piping Stress Analysis with CAESAR II; Advanced CAESAR II; XSTEEL (Tekla Structures). |
| Welding & inspection | Aria Azmoon Sanat | WPS/PQR to ASME Section IX and AWS D1.1; Painting and Coating Inspection. |
| Engineering modelling & simulation | Jahad Daneshgahi, University of Tehran (IASTJD) | PDMS Software; ANSYS Software. |
| Offshore structural modelling | PIRECO | BoCad Software. |
| 3D visualisation | Tehran Institute of Technology | 3ds Max Software. |

PRINCE2 Foundation is listed as coursework, not as a certification. PMP is not listed as a credential.

## Education & knowledge transfer

**M.Sc. in Mechanical Engineering, University of Tehran** · Ranked first in my cohort. My thesis developed a MATLAB computational model and graphical interface for planning geometric adjustments to a Taylor Spatial Frame. I also hold a **B.Sc. in Mechanical Engineering**, with a manufacturing focus. My earlier training includes an associate degree in Machine Tools.

I’ve also taught PDMS to oil-and-gas project teams at Sazeh Consultants and delivered mechanical engineering lectures on high-speed forming simulation and pressure-vessel design at the University of Tehran.

---

For professional enquiries, [connect with me on LinkedIn](https://www.linkedin.com/in/zahra-farrokhi-24148955/).
