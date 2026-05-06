# CF-DEMO — CertForge End-to-End Demo — Visual Study Guide

> Concept-only study aid. No exam questions reproduced. Source PDF (if any) stays local + gitignored.

**Skills outline:** 

## Domain map

```mermaid
flowchart LR
    Master["CF-DEMO Master Index"]
    D01["Identity"]
    Master --> D01
    D02["Networking"]
    Master --> D02
    D03["Compute"]
    Master --> D03
    D04["Security"]
    Master --> D04
```

## Domain weights

```mermaid
pie showData
    title CF-DEMO domain weights
    "Identity" : 30
    "Networking" : 25
    "Compute" : 25
    "Security" : 20
```

> Click a slice / legend label to jump to that chapter.

## Recommended study order

```mermaid
gantt
    title Suggested study plan
    dateFormat X
    axisFormat Day %d
    section Plan
    Identity :t1, 0, 5d
    Networking :t2, after t1, 4d
    Compute :t3, after t2, 4d
    Security :t4, after t3, 3d
```

---

**Next:** open [01-identity.md](01-identity.md)

<!-- TODO: fill remaining sections via Copilot chat. Target structure mirrors c:\az305\study-guide\00-MASTER-INDEX.md. -->
