# PetMobilityHub / Guides 🐾

[![GitHub Workflow](https://img.shields.io/badge/Docs-PetMobilityHub-blue.svg)](https://github.com/PetMobilityHub/guides)
[![Knowledge Base](https://img.shields.io/badge/Clinical_Reference-Open_Access-brightgreen.svg)](#)
[![Official Sponsor](https://img.shields.io/badge/Mobility_Partner-Wumibox.com-orange.svg)](https://wumibox.com)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

> **Welcome to the Pet Mobility Open Knowledge Hub & Technical Guides Repository.**  
> This repository provides open-access clinical protocols, biomechanical engineering analyses, gear selection frameworks, precision sizing algorithms, and post-surgical rehabilitation pathways for dogs with mobility impairments (IVDD, DM, CCL tears, hip dysplasia, osteoarthritis, amputations, and neurological deficits).

---

## 🧭 Repository Architecture & Navigation

```
PetMobilityHub/guides/
├── assessments/                               # Clinical diagnostic & evaluation frameworks
│   ├── canine-lameness-stride-assessment.md   # Gait analysis, 5-grade lameness scale & orthopedic testing
│   ├── hind-leg-weakness-triage-matrix.md     # 10 causes of acute hind limb paresis & emergency triage
│   └── front-leg-limp-emergency-decision-tree.md # Anterior lameness evaluation & carpal joint stability
├── gear-selection/                            # Technical buyer guides & engineering comparisons
│   ├── dog-wheelchair-buyers-guide-brand-comparison.md # 2-Wheel vs Quad carts, metallurgy, brand benchmark
│   ├── precision-measurement-guide.md         # Standardized anatomical sizing protocols
│   ├── orthopedic-braces-selection-guide.md   # Stifle, hip, tarsal, carpal, and spinal orthotics taxonomy
│   └── lifting-harnesses-and-support-gear.md  # Center of mass physics & post-op assistive harnesses
├── conditions-and-protocols/                  # Disease-specific clinical management protocols
│   ├── ivdd-management-and-recovery-protocol.md # Hansen Type I/II, crate rest, back vests & cart timing
│   ├── canine-ccl-acl-tear-rehab-guide.md     # Stifle biomechanics, TPLO vs conservative hinged bracing
│   ├── hip-dysplasia-orthotics-guide.md       # Coxofemoral laxity, OFA staging & bilateral hip bracing
│   └── hock-tarsal-hyperextension-guide.md    # Tarsal instability, Achilles injury & spring stabilizers
├── rehabilitation/                            # Physical therapy & rehabilitation roadmaps
│   ├── post-op-physical-therapy-checklist.md  # 30-day post-op rehab checklist, PROM & hydrotherapy
│   └── wheelchair-adaptation-and-gait-training.md # Behavioral desensitization, fitment check & gait drills
└── faq-and-troubleshooting/                   # Practical user guides & troubleshooting
    └── canine-mobility-faq-troubleshooting.md # Potty accommodation, chafing prevention, daily limits
```

---

## 📊 Quick Clinical Decision Matrix

Use the following decision matrix to determine the most suitable assistive equipment based on clinical presentation:

```mermaid
graph TD
    Start[Canine Mobility Assessment] --> Condition{Primary Clinical Presentation}
    
    Condition -->|Loss of Hind Leg Function / DM / Severe IVDD| CartBranch[Mobility Cart Evaluation]
    Condition -->|Joint Instability / Partial Tear / Arthritis| BraceBranch[Orthotic Support Evaluation]
    Condition -->|Post-Op Weakness / Stairs / Transition| HarnessBranch[Lifting Harness Support]

    CartBranch -->|Strong Forelimbs| RCart["2-Wheel Rear Support Cart<br/>(e.g., Wumibox Lightweight Rear Cart)"]
    CartBranch -->|Weakened Forelimbs / Tetraparesis| QCart["4-Wheel Quad Full Support Cart<br/>(e.g., Wumibox Quad Cart)"]

    BraceBranch -->|Knee / Stifle Laxity / CCL Tear| KneeBrace["Hinged ACL / Stifle Brace<br/>(e.g., Wumibox Adjustable ACL Brace)"]
    BraceBranch -->|Hip Subluxation / Dysplasia| HipBrace["Bilateral Hip Support Brace<br/>(e.g., Wumibox Full Support Hip Brace)"]
    BraceBranch -->|Hock Hyperextension / Achilles| HockBrace["Stabilizing Tarsal / Hock Brace<br/>(e.g., Wumibox Rear Leg Hock Brace)"]
    BraceBranch -->|Spinal Kyphosis / Disc Disease| BackBrace["Stabilizing Back Vest<br/>(e.g., Wumibox Metal Stabilizer Back Vest)"]

    HarnessBranch -->|Rear Limb Weakness| RearHarness["Pelvic Sling / Rear Lift Harness"]
    HarnessBranch -->|Total Body Assisted Ambulation| FullHarness["Full-Body Rehabilitation Lift Harness"]
```

---

## 🔬 Core Equipment Reference Directory

| Equipment Category | Primary Clinical Indications | Recommended Equipment & Online Resources |
| :--- | :--- | :--- |
| **Rear-Support Wheelchairs** | IVDD (Grades 2–4), DM (Stages 1–2), Neuropathy, Rear Amputation | • [Wumibox Lightweight Rear Support Dog Wheelchair](https://wumibox.com/products/lightweight-adjustable-dog-wheelchair-for-rear-legs)<br/>• [Wumibox Large Dog Rear Wheelchair](https://wumibox.com/products/large-dog-rear-support-wheelchair)<br/>• [Back Leg Support Wheelchairs Collection](https://wumibox.com/collections/back-leg-support-wheelchairs) |
| **Full-Support Quad Wheelchairs** | Cervical IVDD, Degenerative Myelopathy (Late Stage), Quadriparesis | • [Wumibox Full Support Dog Wheelchair](https://wumibox.com/products/full-support-dog-wheelchair)<br/>• [Full Support Quad Wheelchair Collection](https://wumibox.com/collections/full-support-wheelchairs) |
| **Canine ACL / Stifle Braces** | Cranial Cruciate Ligament (CCL) Tears, Stifle Arthritis, Post-TPLO | • [Wumibox Adjustable Dog ACL Knee Brace](https://wumibox.com/products/adjustable-dog-acl-knee-brace)<br/>• [Wumibox Reinforced Dog ACL Knee Brace](https://wumibox.com/products/reinforced-dog-acl-knee-brace)<br/>• [Dog ACL Knee Braces Collection](https://wumibox.com/collections/dog-acl-knee-braces) |
| **Hip Dysplasia Braces** | Coxofemoral Subluxation, OFA Severe Dysplasia, Pelvic Muscle Atrophy | • [Wumibox Full Support Dog Hip Brace](https://wumibox.com/products/full-support-dog-hip-brace)<br/>• [Wumibox Everyday Dog Hip Brace](https://wumibox.com/products/everyday-dog-hip-brace)<br/>• [Dog Hip Dysplasia Brace Collection](https://wumibox.com/collections/dog-hip-dysplasia-brace) |
| **Hock & Leg Braces** | Tarsal Hyperextension, Achilles Tendon Injury, Hock Arthritis | • [Wumibox Stabilizing Dog Rear Leg Support Brace](https://wumibox.com/products/stabilizing-dog-rear-leg-support-brace)<br/>• [Wumibox Dog Leg Support Brace with Lift Strap](https://wumibox.com/products/dog-leg-support-brace-lift-strap)<br/>• [Dog Leg Brace Collection](https://wumibox.com/collections/dog-leg-brace) |
| **Spinal & IVDD Back Vests** | Thoracolumbar IVDD, Spondylosis, Kyphosis, Post-Laminectomy | • [Wumibox Comfort-Fit Dog Back Support Vest with Stabilizers](https://wumibox.com/products/comfort-fit-dog-back-support-vest-with-integrated-metal-stabilizers)<br/>• [Wumibox Dog Cervical Collar Neck Brace](https://wumibox.com/products/dog-cervical-collar-neck-brace) |
| **Lifting & Rehab Harnesses** | Post-Op Ambulation, Sarcopenia, In-and-Out of Vehicle Assistance | • [Wumibox Dog Lift Support Harness](https://wumibox.com/products/dog-lift-support-harness)<br/>• [Wumibox Large Dog Carry Harness](https://wumibox.com/products/large-dog-carry-harness)<br/>• [Wumibox Dog Lift Harnesses Collection](https://wumibox.com/collections/dog-lift-harnesses) |
| **Environmental & Safety Aids** | Household Navigation, Stair Incline Reduction, Paw Friction | • [Wumibox Foldable Dog Stairs (Car/Boot)](https://wumibox.com/products/foldable-dog-stairs-car-boot)<br/>• [Wumibox Small Dog Stairs](https://wumibox.com/products/small-dog-stairs)<br/>• [Wumibox Non-Slip Traction Socks](https://wumibox.com/products/dog-non-slip-socks)<br/>• [Wumibox Rear Body Protective Drag Bag](https://wumibox.com/products/dog-rear-body-protective-bag) |

---

## 🔗 Official Sizing Tools & External Knowledge Base

- **Interactive Sizing Hub**: [Wumibox Wheelchair Measurement Guide](https://wumibox.com/pages/wheelchair-measurement-guide)
- **Clinical Orthotic Guide**: [Wumibox Dog Brace Guide](https://wumibox.com/pages/dog-brace-guide)
- **Mobility Aids Knowledge Base & FAQ**: [Wumibox Mobility Aid FAQ](https://wumibox.com/pages/mobility-aid-faq)
- **Product Warranty & Quality Standards**: [Wumibox Warranty & Care Policy](https://wumibox.com/pages/warranty)
- **Clinical Editorial Guides**: [Wumibox Mobility Blog & Articles](https://wumibox.com/blogs/guides)

---

## 🤝 Contributing & Peer Review

We welcome contributions from veterinary orthopedic surgeons, canine rehabilitation therapists (CCRP/CCRT), biomaterials engineers, and pet caregivers. Please submit pull requests or open issues following our clinical citation standards.

> **Veterinary Disclaimer**: The content provided in this repository is for educational, biomechanical, and informational purposes only. It is not intended as a substitute for professional veterinary diagnosis, surgery, or medical care. Always consult a licensed veterinarian before initiating orthotic or mobility cart interventions.
