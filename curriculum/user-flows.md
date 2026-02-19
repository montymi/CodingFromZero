# User Flow Diagrams

Visual guides for navigating the Blitzy Executive Training Curriculum.

---

## 1. Curriculum Entry Flow

How a new learner selects their path and begins the curriculum.

```mermaid
flowchart TD
    START([New Learner]) --> PREREQ{Have active\nBlitzy account?}
    PREREQ -->|No| SETUP[Set up Blitzy account\nand platform access]
    SETUP --> PREREQ
    PREREQ -->|Yes| ROLE{What is your\nprimary role?}

    ROLE -->|Strategy, budgeting,\npeople management| A[Path A:\nBusiness Executive\n~8 hours]
    ROLE -->|Architecture, PRs,\nCI/CD, engineering| B[Path B:\nTechnical Executive\n~14 hours]
    ROLE -->|Both business\nand technical| C[Path C:\nHybrid Executive\n~11 hours]
    ROLE -->|Not sure| C

    A --> FOUNDATION[Foundation Modules\n1 → 2 → 3]
    B --> FOUNDATION
    C --> FOUNDATION

    FOUNDATION --> DIVERGE{Path\ndiverges here}

    DIVERGE -->|Path A| A_CORE[Business Core\n4 → 6○ → 7 → 10○\n→ 14 → 15 → 16 → 19]
    DIVERGE -->|Path B| B_CORE[Technical Core\n4 → 5 → 6 → 7 → 8 → 9\n→ 10 → 11 → 12 → 13\n→ 16 → 17 → 18 → 19 → 20]
    DIVERGE -->|Path C| C_CORE[Hybrid Core\n4 → 5○ → 6 → 7 → 8○\n→ 10 → 12○ → 14\n→ 16 → 17○ → 18○ → 19]

    A_CORE --> A_OPT{Want to go\ndeeper?}
    B_CORE --> B_OPT{Want to go\ndeeper?}
    C_CORE --> C_OPT{Want to go\ndeeper?}

    A_OPT -->|Yes| A_EXTRA[Module 22:\nOptimization & Scaling]
    A_OPT -->|No| DONE([Curriculum\nComplete])
    B_OPT -->|Yes| B_EXTRA[Module 21: Multi-Repo\nModule 22: Optimization]
    B_OPT -->|No| DONE
    C_OPT -->|Yes| UPGRADE[Upgrade into\nPath B modules]
    C_OPT -->|No| DONE

    A_EXTRA --> DONE
    B_EXTRA --> DONE
    UPGRADE --> DONE

    click FOUNDATION "foundation/01-platform-overview.md" "Start with Foundation modules"

    style A fill:#e8f4f8,stroke:#2196F3
    style B fill:#fce4ec,stroke:#E91E63
    style C fill:#f3e5f5,stroke:#9C27B0
    style DONE fill:#e8f5e9,stroke:#4CAF50
```

> ○ = overview depth (read concepts, skim exercises)

---

## 2. Single Module Completion Flow

How to work through any individual module.

```mermaid
flowchart TD
    OPEN([Open Module]) --> CHECK_PREREQ{Prerequisites\ncompleted?}
    CHECK_PREREQ -->|No| GO_BACK[Complete prerequisite\nmodules first]
    GO_BACK --> CHECK_PREREQ
    CHECK_PREREQ -->|Yes| HEADER[Read header:\nAudience, Duration]

    HEADER --> DEPTH{Full depth or\noverview?}

    DEPTH -->|Full depth| LO[Read Learning Objectives]
    LO --> KC[Work through\nKey Concepts]
    KC --> EXERCISE[Complete\nHands-on Exercise\nin Blitzy]
    EXERCISE --> CHECKPOINT[Answer\nCheckpoint Questions]

    DEPTH -->|Overview| LO_SKIM[Read Learning Objectives]
    LO_SKIM --> KC_SKIM[Read Key Concepts\nfor understanding]
    KC_SKIM --> CHECKPOINT_SKIM[Review Checkpoint\nQuestions mentally]

    CHECKPOINT --> ASSESS{Can you answer\nall questions?}
    CHECKPOINT_SKIM --> ASSESS_SKIM{Comfortable with\nthe concepts?}

    ASSESS -->|Yes| READING[Review\nFurther Reading links]
    ASSESS -->|No| REVIEW[Re-read relevant\nKey Concepts section]
    REVIEW --> CHECKPOINT

    ASSESS_SKIM -->|Yes| READING
    ASSESS_SKIM -->|No| KC_SKIM

    READING --> NEXT([Proceed to\nnext module])

    style EXERCISE fill:#fff3e0,stroke:#FF9800
    style CHECKPOINT fill:#e8f5e9,stroke:#4CAF50
    style NEXT fill:#e8f5e9,stroke:#4CAF50
```

---

## 3. Path A — Business Executive Flow

```mermaid
flowchart LR
    subgraph Foundation ["Foundation (1h 45m)"]
        direction LR
        M1[1: Platform\nOverview] --> M2[2: Navigation\nEssentials]
        M2 --> M3[3: Blitzy\nWorkflow]
    end

    subgraph Prompts ["Prompt Engineering (2h 30m)"]
        direction LR
        M4[4: Prompt\nFundamentals] --> M6[6: Generation\nPrompts ○]
        M6 --> M7[7: Template\nLibrary]
    end

    subgraph Review ["Review & Oversight (1h)"]
        M10[10: AAP\nReview ○]
    end

    subgraph Admin ["Administration (1h)"]
        direction LR
        M14[14: Teams &\nPermissions] --> M15[15: Usage\nMetering]
    end

    subgraph SDLC ["Workflow & Handoff (1h 30m)"]
        direction LR
        M16[16: Dev\nWorkflow] --> M19[19: Project\nGuides]
    end

    subgraph Optional ["Optional"]
        M22[22: Optimization\n& Scaling]
    end

    Foundation --> Prompts
    Prompts --> Review
    Review --> Admin
    Admin --> SDLC
    SDLC -.-> Optional

    click M1 "foundation/01-platform-overview.md" "Module 1"
    click M2 "foundation/02-navigation-essentials.md" "Module 2"
    click M3 "foundation/03-blitzy-workflow.md" "Module 3"
    click M4 "prompt-engineering/04-prompt-fundamentals.md" "Module 4"
    click M6 "prompt-engineering/06-generation-prompts.md" "Module 6"
    click M7 "prompt-engineering/07-template-library.md" "Module 7"
    click M10 "agent-action-plans/10-aap-review.md" "Module 10"
    click M14 "administration/14-teams-roles-permissions.md" "Module 14"
    click M15 "administration/15-usage-metering.md" "Module 15"
    click M16 "sdlc-integration/16-development-workflow.md" "Module 16"
    click M19 "sdlc-integration/19-project-guides.md" "Module 19"
    click M22 "advanced/22-optimization-scaling.md" "Module 22"

    style M6 fill:#fff3e0,stroke:#FF9800
    style M10 fill:#fff3e0,stroke:#FF9800
    style M22 fill:#f5f5f5,stroke:#9E9E9E,stroke-dasharray: 5 5
```

> ○ = overview depth | Dashed = optional

---

## 4. Path B — Technical Executive Flow

```mermaid
flowchart LR
    subgraph Foundation ["Foundation (1h 45m)"]
        direction LR
        M1[1: Platform\nOverview] --> M2[2: Navigation\nEssentials]
        M2 --> M3[3: Blitzy\nWorkflow]
    end

    subgraph Prompts ["Prompt Engineering (3h 15m)"]
        direction LR
        M4[4: Prompt\nFundamentals] --> M5[5: Ingestion\nPrompts]
        M5 --> M6[6: Generation\nPrompts]
        M6 --> M7[7: Template\nLibrary]
    end

    subgraph Specs ["Tech Specs & AAPs (3h 15m)"]
        direction LR
        M8[8: Understanding\nTech Specs] --> M9[9: Reviewing\nSpecs]
        M9 --> M10[10: AAP\nReview]
        M10 --> M11[11: AAP\nRefinement]
    end

    subgraph Admin ["Administration (1h 15m)"]
        direction LR
        M12[12: Integration\nSetup] --> M13[13: Environment\nConfig]
    end

    subgraph SDLC ["SDLC Integration (3h)"]
        direction LR
        M16[16: Dev\nWorkflow] --> M17[17: Epic\nto PR]
        M17 --> M18[18: Code Review\n& Iteration]
        M18 --> M19[19: Project\nGuides]
    end

    subgraph Advanced ["Advanced (1h)"]
        M20[20: Advanced\nPrompt Patterns]
    end

    subgraph Optional ["Optional"]
        direction LR
        M21[21: Multi-Repo\nProjects] ~~~ M22[22: Optimization\n& Scaling]
    end

    Foundation --> Prompts
    Prompts --> Specs
    Specs --> Admin
    Admin --> SDLC
    SDLC --> Advanced
    Advanced -.-> Optional

    click M1 "foundation/01-platform-overview.md" "Module 1"
    click M2 "foundation/02-navigation-essentials.md" "Module 2"
    click M3 "foundation/03-blitzy-workflow.md" "Module 3"
    click M4 "prompt-engineering/04-prompt-fundamentals.md" "Module 4"
    click M5 "prompt-engineering/05-ingestion-prompts.md" "Module 5"
    click M6 "prompt-engineering/06-generation-prompts.md" "Module 6"
    click M7 "prompt-engineering/07-template-library.md" "Module 7"
    click M8 "technical-specifications/08-understanding-tech-specs.md" "Module 8"
    click M9 "technical-specifications/09-reviewing-refining-specs.md" "Module 9"
    click M10 "agent-action-plans/10-aap-review.md" "Module 10"
    click M11 "agent-action-plans/11-aap-refinement.md" "Module 11"
    click M12 "administration/12-integration-setup.md" "Module 12"
    click M13 "administration/13-environment-configuration.md" "Module 13"
    click M16 "sdlc-integration/16-development-workflow.md" "Module 16"
    click M17 "sdlc-integration/17-epic-to-pr.md" "Module 17"
    click M18 "sdlc-integration/18-code-review-iteration.md" "Module 18"
    click M19 "sdlc-integration/19-project-guides.md" "Module 19"
    click M20 "advanced/20-advanced-prompt-patterns.md" "Module 20"
    click M21 "advanced/21-multi-repo-projects.md" "Module 21"
    click M22 "advanced/22-optimization-scaling.md" "Module 22"

    style M21 fill:#f5f5f5,stroke:#9E9E9E,stroke-dasharray: 5 5
    style M22 fill:#f5f5f5,stroke:#9E9E9E,stroke-dasharray: 5 5
```

---

## 5. Path C — Hybrid Executive Flow

```mermaid
flowchart LR
    subgraph Foundation ["Foundation (1h 45m)"]
        direction LR
        M1[1: Platform\nOverview] --> M2[2: Navigation\nEssentials]
        M2 --> M3[3: Blitzy\nWorkflow]
    end

    subgraph Prompts ["Prompt Engineering (3h 15m)"]
        direction LR
        M4[4: Prompt\nFundamentals] --> M5[5: Ingestion\nPrompts ○]
        M5 --> M6[6: Generation\nPrompts]
        M6 --> M7[7: Template\nLibrary]
    end

    subgraph SpecsAAP ["Specs & AAP Review (1h 45m)"]
        direction LR
        M8[8: Understanding\nTech Specs ○] --> M10[10: AAP\nReview]
    end

    subgraph Admin ["Administration (1h)"]
        direction LR
        M12[12: Integration\nSetup ○] --> M14[14: Teams &\nPermissions]
    end

    subgraph SDLC ["SDLC Integration (3h)"]
        direction LR
        M16[16: Dev\nWorkflow] --> M17[17: Epic\nto PR ○]
        M17 --> M18[18: Code Review\n& Iteration ○]
        M18 --> M19[19: Project\nGuides]
    end

    Foundation --> Prompts
    Prompts --> SpecsAAP
    SpecsAAP --> Admin
    Admin --> SDLC

    click M1 "foundation/01-platform-overview.md" "Module 1"
    click M2 "foundation/02-navigation-essentials.md" "Module 2"
    click M3 "foundation/03-blitzy-workflow.md" "Module 3"
    click M4 "prompt-engineering/04-prompt-fundamentals.md" "Module 4"
    click M5 "prompt-engineering/05-ingestion-prompts.md" "Module 5"
    click M6 "prompt-engineering/06-generation-prompts.md" "Module 6"
    click M7 "prompt-engineering/07-template-library.md" "Module 7"
    click M8 "technical-specifications/08-understanding-tech-specs.md" "Module 8"
    click M10 "agent-action-plans/10-aap-review.md" "Module 10"
    click M12 "administration/12-integration-setup.md" "Module 12"
    click M14 "administration/14-teams-roles-permissions.md" "Module 14"
    click M16 "sdlc-integration/16-development-workflow.md" "Module 16"
    click M17 "sdlc-integration/17-epic-to-pr.md" "Module 17"
    click M18 "sdlc-integration/18-code-review-iteration.md" "Module 18"
    click M19 "sdlc-integration/19-project-guides.md" "Module 19"

    style M5 fill:#fff3e0,stroke:#FF9800
    style M8 fill:#fff3e0,stroke:#FF9800
    style M12 fill:#fff3e0,stroke:#FF9800
    style M17 fill:#fff3e0,stroke:#FF9800
    style M18 fill:#fff3e0,stroke:#FF9800
```

> Orange modules (○) = overview depth

---

## 6. Path Upgrade Flow

How learners can expand from one path into another.

```mermaid
flowchart TD
    COMPLETE([Completed\nyour path]) --> WANT{Want deeper\ncoverage?}

    WANT -->|No| PRACTICE([Apply skills\non real projects])

    WANT -->|Yes| FROM{Which path\ndid you complete?}

    FROM -->|Path A\nBusiness| A_UP{Upgrade\ndirection?}
    FROM -->|Path C\nHybrid| C_UP{Upgrade\ndirection?}
    FROM -->|Path B\nTechnical| B_UP[Add business modules]

    A_UP -->|Add technical depth| A_TECH[Add Modules:\n5, 8, 9, 11, 12,\n13, 17, 18, 20]
    A_UP -->|Go hybrid first| A_HYBRID[Add Modules:\n5○, 8○, 12○,\n17○, 18○]

    C_UP -->|Full technical depth| C_TECH[Add Modules:\n9, 11, 13, 20\nat full depth.\nRedo 5, 8, 12,\n17, 18 at full depth.]

    B_UP --> B_BIZ[Add Modules:\n14, 15, 22]

    A_TECH --> PRACTICE
    A_HYBRID --> PRACTICE
    C_TECH --> PRACTICE
    B_BIZ --> PRACTICE

    style PRACTICE fill:#e8f5e9,stroke:#4CAF50
```

---

## 7. Blitzy Workflow in Context

How curriculum modules map to the real Blitzy development workflow.

```mermaid
flowchart TD
    subgraph SETUP ["Setup Phase"]
        S1[Connect Integration\nModule 12]
        S2[Configure Environment\nModule 13]
        S3[Set Up Teams\nModule 14]
        S1 --> S2
        S2 --> S3
    end

    subgraph INGEST ["Ingestion Phase"]
        I1[Write Ingestion Prompt\nModule 5]
        I2[Review Tech Spec\nModule 8]
        I3[Refine Tech Spec\nModule 9]
        I1 --> I2
        I2 --> I3
    end

    subgraph GENERATE ["Generation Phase"]
        G1[Write Generation Prompt\nModules 4, 6, 7]
        G2[Review AAP\nModule 10]
        G3[Refine AAP\nModule 11]
        G4{AAP\nApproved?}
        G1 --> G2
        G2 --> G4
        G4 -->|Needs work| G3
        G3 --> G2
        G4 -->|Yes| G5[Code Generation\nModule 3]
    end

    subgraph REVIEW ["Review Phase"]
        R1[Review PR\nModule 18]
        R2{Decision}
        R3[Merge\nModule 18]
        R4[Refine\nModule 18]
        R5[Close\nModule 18]
        R1 --> R2
        R2 -->|Looks good| R3
        R2 -->|Needs changes| R4
        R2 -->|Start over| R5
        R4 --> R1
    end

    subgraph HANDOFF ["Handoff Phase"]
        H1[Review Project Guide\nModule 19]
        H2[Knowledge Transfer\nModule 19]
    end

    SETUP --> INGEST
    INGEST --> GENERATE
    G5 --> REVIEW
    R3 --> HANDOFF
    R5 --> G1

    HANDOFF -->|Next feature| G1

    style S1 fill:#e3f2fd,stroke:#1565C0
    style S2 fill:#e3f2fd,stroke:#1565C0
    style S3 fill:#e3f2fd,stroke:#1565C0
    click S1 "administration/12-integration-setup.md" "Module 12"
    click S2 "administration/13-environment-configuration.md" "Module 13"
    click S3 "administration/14-teams-roles-permissions.md" "Module 14"
    click I1 "prompt-engineering/05-ingestion-prompts.md" "Module 5"
    click I2 "technical-specifications/08-understanding-tech-specs.md" "Module 8"
    click I3 "technical-specifications/09-reviewing-refining-specs.md" "Module 9"
    click G1 "prompt-engineering/04-prompt-fundamentals.md" "Modules 4, 6, 7"
    click G2 "agent-action-plans/10-aap-review.md" "Module 10"
    click G3 "agent-action-plans/11-aap-refinement.md" "Module 11"
    click G5 "foundation/03-blitzy-workflow.md" "Module 3"
    click R1 "sdlc-integration/18-code-review-iteration.md" "Module 18"
    click H1 "sdlc-integration/19-project-guides.md" "Module 19"

    style G4 fill:#fff9c4,stroke:#F9A825
    style R2 fill:#fff9c4,stroke:#F9A825
    style R3 fill:#e8f5e9,stroke:#4CAF50
    style R5 fill:#ffebee,stroke:#c62828
```

---

## 8. Scheduling Guide

Recommended pacing for each path.

```mermaid
gantt
    title Path A — Business Executive (8 hours over 2 weeks)
    dateFormat X
    axisFormat %s

    section Week 1
    Module 1 - Platform Overview        :a1, 0, 45
    Module 2 - Navigation Essentials    :a2, after a1, 30
    Module 3 - Blitzy Workflow          :a3, after a2, 45
    Module 4 - Prompt Fundamentals      :a4, after a3, 60
    Module 6 - Generation Prompts (o)   :a5, after a4, 60

    section Week 2
    Module 7 - Template Library         :a6, after a5, 30
    Module 10 - AAP Review (o)          :a7, after a6, 60
    Module 14 - Teams & Permissions     :a8, after a7, 30
    Module 15 - Usage Metering          :a9, after a8, 30
    Module 16 - Dev Workflow            :a10, after a9, 60
    Module 19 - Project Guides          :a11, after a10, 30
```

```mermaid
gantt
    title Path B — Technical Executive (14 hours over 3-4 weeks)
    dateFormat X
    axisFormat %s

    section Week 1
    Module 1 - Platform Overview        :b1, 0, 45
    Module 2 - Navigation Essentials    :b2, after b1, 30
    Module 3 - Blitzy Workflow          :b3, after b2, 45
    Module 4 - Prompt Fundamentals      :b4, after b3, 60
    Module 5 - Ingestion Prompts        :b5, after b4, 45

    section Week 2
    Module 6 - Generation Prompts       :b6, after b5, 60
    Module 7 - Template Library         :b7, after b6, 30
    Module 8 - Understanding Tech Specs :b8, after b7, 45
    Module 9 - Reviewing Specs          :b9, after b8, 45
    Module 10 - AAP Review              :b10, after b9, 60

    section Week 3
    Module 11 - AAP Refinement          :b11, after b10, 45
    Module 12 - Integration Setup       :b12, after b11, 30
    Module 13 - Environment Config      :b13, after b12, 45
    Module 16 - Dev Workflow            :b14, after b13, 60

    section Week 4
    Module 17 - Epic to Merged PR       :b15, after b14, 45
    Module 18 - Code Review             :b16, after b15, 45
    Module 19 - Project Guides          :b17, after b16, 30
    Module 20 - Advanced Patterns       :b18, after b17, 60
```

---

## Legend

| Symbol | Meaning |
|--------|---------|
| ○ | Overview depth — read concepts, skim exercises |
| Dashed border | Optional module |
| Orange fill | Overview-depth module |
| Green fill | Completion / success state |
| Yellow fill | Decision point |
| Blue fill | Setup / configuration step |
