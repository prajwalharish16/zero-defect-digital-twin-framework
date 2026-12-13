# Zero-Defect Digital Twin Framework: adaptive quality control in automotive manufacturing

![Type](https://img.shields.io/badge/type-Concept%20study-2563C9) ![Method](https://img.shields.io/badge/method-Literature%20review%20%2B%20thematic%20analysis-0F7B6C) ![Year](https://img.shields.io/badge/year-2026-7A4FC2)

A literature-based framework for how digital twins can support zero-defect manufacturing through adaptive quality control, and which barriers get in the way. Based on my M.Sc. thesis (Industry 4.0 & Management, FOM, 2026).

## Problem
Modern vehicles combine mechanical parts, electronics, software, batteries and supplier components, so defects can start in many places. Traditional quality control (final inspection, sampling, statistical process control) often finds a defect only after the part is made. That means scrap, rework, warranty claims and safety risk. Digital twins are discussed as a way to act earlier, but research treats them, Quality 4.0 and zero-defect manufacturing separately, and factories struggle to put them into use.

## Approach
```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#2563C9','primaryTextColor':'#FFFFFF','primaryBorderColor':'#2563C9','secondaryColor':'#0F7B6C','tertiaryColor':'#7A4FC2','lineColor':'#8A929B','fontFamily':'Helvetica Neue, Arial, sans-serif'}}}%%
flowchart LR
    A["Research gap<br/>2 research questions"] --> B["Structured search<br/>6 platforms, 2024 to 2026"]
    B --> C["Screening<br/>title, abstract, full text"]
    C --> D["Extraction and coding<br/>extract, code, category, theme"]
    D --> E["Thematic analysis<br/>6 phases, 6 themes"]
    E --> F["Framework<br/>and barriers"]
    F --> G["Advice for practice<br/>and future research"]
    style A fill:#2563C9,color:#FFFFFF,stroke:#2563C9
    style B fill:#0F7B6C,color:#FFFFFF,stroke:#0F7B6C
    style C fill:#0F7B6C,color:#FFFFFF,stroke:#0F7B6C
    style D fill:#0F7B6C,color:#FFFFFF,stroke:#0F7B6C
    style E fill:#7A4FC2,color:#FFFFFF,stroke:#7A4FC2
    style F fill:#9A5B00,color:#FFFFFF,stroke:#9A5B00
    style G fill:#9A5B00,color:#FFFFFF,stroke:#9A5B00
```
Research workflow: from the research gap to a conceptual framework. Sources are recent academic papers and selected industry reports, read and coded by hand.

## Key findings
![Framework: digital twin capabilities lead to adaptive quality control processes, which lead to zero-defect outcomes. Implementation barriers can weaken the links.](docs/figures/framework.svg)

- **Capabilities are the base, not the result.** Digital twins provide real-time data integration, virtual representation, simulation, predictive analytics, traceability and decision support. They help only when these are used in real quality decisions.
- **Adaptive quality control is the link.** Monitoring, defect prediction, deviation detection, feedback and preventive decisions turn twin capabilities into outcomes such as earlier defect detection, less rework and scrap, and more stable processes.
- **Barriers decide the outcome.** Data integration, legacy systems, data quality, cybersecurity, cost, unclear business case, skills and organisational readiness can weaken the chain. Technology alone does not give zero defects.

![Traditional quality control is reactive and finds defects after production. Adaptive quality control is preventive. It extends inspection, SPC and root cause analysis and does not replace them.](docs/figures/reactive-vs-adaptive.svg)

The six themes behind these findings are listed in [docs/themes.md](docs/themes.md).

## What this is / is not
- **Is:** a qualitative concept study. A structured literature review with thematic analysis of academic papers and selected industry sources from 2024 to 2026, ending in a conceptual framework and practical recommendations (start with a focused pilot, check data readiness, build a business case, train people, plan cybersecurity).
- **Is not:** a built or implemented digital twin. There are no interviews, surveys, experiments or factory observation. It does not measure any effect on defect rates, scrap or cost, and the framework is not validated in a real plant. Another researcher might group the same literature into different themes.
- **Earlier stage:** Applied Project II (a presentation, June 2026) covers the same topic with five themes and a three-part mediator model. The thesis continues the same topic.
- The full thesis text is not published here. This repo holds a summary and redrawn figures only.

## Tools and methods
- Structured literature search: ScienceDirect, SpringerLink, MDPI, Taylor and Francis Online, IEEE Xplore, Google Scholar
- Inclusion: English, 2024 to 2026, full text, linked to the framework; peer-reviewed papers first, industry sources as support only
- Manual screening, coding and six-phase thematic analysis
- Diagrams: Mermaid and hand-written SVG

## My role
Sole author of the thesis: source selection, manual screening and coding, thematic analysis, the conceptual framework and the written argument. The figures in this repo are redrawn for this summary, not copied from the thesis.

## Repo map
```
.
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── themes.md
    └── figures/
        ├── framework.svg
        └── reactive-vs-adaptive.svg
```

## Sources
Key papers cited in the thesis:
1. Alkhatib, F., et al. (2025). Implementing and evaluating the Quality 4.0 PMQ framework for process monitoring in automotive manufacturing. *Scientific Reports*, 15, 24742. https://doi.org/10.1038/s41598-025-10226-4
2. Amer, Y., Soufali, A., & Zaghwan, A. (2026). A digital twin based framework for predictive quality assurance and supply chain resilience in the automotive industry. *Advanced Engineering Informatics*, 69, 103969. https://doi.org/10.1016/j.aei.2025.103969
3. Bean, T., Monfared, R., Segura Velandia, D. M., & Fuller, L. (2026). To twin or not to twin, that is the question: Evaluating the business justification for digital twins in legacy systems. *Journal of Intelligent Manufacturing*. https://doi.org/10.1007/s10845-025-02727-w
4. Luo, R., Zhou, S., Nie, L., & Dong, B. (2025). Quality prediction method for automotive body resistance spot welding based on digital twin technology. *Scientific Reports*, 15, 24391. https://doi.org/10.1038/s41598-025-09959-z
5. Villegas, L. F., Macchi, M., & Polenghi, A. (2025). Digital twins in manufacturing: A unified conceptual framework. *Annual Reviews in Control*, 60, 101031. https://doi.org/10.1016/j.arcontrol.2025.101031

Thesis: *Engineering Zero-Defect Manufacturing: A Digital Twin Approach to Adaptive Quality Control in Automotive Systems*. M.Sc. thesis, FOM Hochschule, Essen, 2026.

## Licence
Code: MIT. Documents and figures: CC BY 4.0. See [LICENSE](LICENSE).
