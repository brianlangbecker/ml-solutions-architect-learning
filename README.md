# ML for Solutions Architects

A structured learning project for solutions architects to understand machine learning from an architectural and decision-making perspective.

---

## Quick Install

### Option 1: Download ZIP (Easiest)

```bash
# From GitHub (if published)
# Download ZIP from repository and extract

# Or create a ZIP from local folder
cd /Users/brianlangbecker/Documents/GitHub
zip -r ml-solutions-architect-learning.zip ml-solutions-architect-learning/
```

### Option 2: Clone Repository

```bash
git clone <repository-url>
cd ml-solutions-architect-learning
```

### Option 3: Copy to New Location

```bash
cp -r /Users/brianlangbecker/Documents/GitHub/ml-solutions-architect-learning ~/Desktop/
```

---

## Setup with Claude Projects

### Step 1: Create Project in Claude.ai

1. Go to [claude.ai](https://claude.ai)
2. Click **Projects** in the left sidebar
3. Click **Create Project**
4. Name it: `ML for Solutions Architects`

### Step 2: Add Custom Instructions

1. In your project, click the **gear icon** (Settings)
2. Find **Custom Instructions** or **System Prompt**
3. Copy the entire contents of `CLAUDE-PROJECT-INSTRUCTIONS.md`
4. Paste into the custom instructions field
5. Save

### Step 3: Upload Knowledge Base

1. In project settings, find **Project Knowledge** or **Files**
2. Upload ALL files from the `knowledge-base/` folder:
   - `CRASH-COURSE.md` (5-day accelerated curriculum)
   - `CURRICULUM.md` (12-week full curriculum)
   - `ML_Fundamentals_Pure.md`
   - `model-selection-guide.md`
   - `llm-genai-guide.md`
   - `cloud-ml-comparison.md`
   - `ml-architecture-patterns.md`
3. Wait for files to process

### Step 4: Start Learning

1. Go back to your project
2. Start a new chat
3. Ask Claude: "What's in the crash course?" or "Show me the Day 1 checklist"
4. Follow the curriculum, asking Claude questions as you go

---

## Folder Structure

```
ml-solutions-architect-learning/
├── README.md                           ← You are here
├── CLAUDE-PROJECT-INSTRUCTIONS.md      ← System prompt for Claude Project
│
├── knowledge-base/                     ← Upload ALL of these to Claude Project
│   ├── CRASH-COURSE.md                 ← 5-day accelerated curriculum
│   ├── CURRICULUM.md                   ← Full 12-week learning path
│   ├── ML_Fundamentals_Pure.md         ← Core ML concepts & algorithms
│   ├── model-selection-guide.md        ← When to use what model
│   ├── llm-genai-guide.md              ← LLMs, RAG, fine-tuning
│   ├── cloud-ml-comparison.md          ← AWS vs GCP vs Azure
│   └── ml-architecture-patterns.md     ← Production deployment patterns
│
└── resources/                          ← Add your own materials here
```

---

## What's Included

### Knowledge Base (upload all to Claude Project)

| File                          | Type       | Description                              |
|:------------------------------|:-----------|:-----------------------------------------|
| `CRASH-COURSE.md`             | Curriculum | 5-day accelerated learning path          |
| `CURRICULUM.md`               | Curriculum | 12-week comprehensive learning path      |
| `ML_Fundamentals_Pure.md`     | Reference  | Core ML concepts, algorithms, metrics    |
| `model-selection-guide.md`    | Reference  | Decision flowcharts, build vs buy        |
| `llm-genai-guide.md`          | Reference  | LLMs, RAG, fine-tuning, token economics  |
| `cloud-ml-comparison.md`      | Reference  | AWS vs GCP vs Azure vs Databricks        |
| `ml-architecture-patterns.md` | Reference  | Production deployment patterns           |


### Coverage by Module

| Module | Topics                           | Reference Files                                     |
|:-------|:---------------------------------|:----------------------------------------------------|
| 1      | ML Fundamentals                  | `ML_Fundamentals_Pure.md`                           |
| 2      | Traditional ML                   | `ML_Fundamentals_Pure.md`, `model-selection-guide.md` |
| 3      | Deep Learning                    | `model-selection-guide.md`                          |
| 4      | LLMs & GenAI                     | `llm-genai-guide.md`, `ml-architecture-patterns.md` |
| 5      | MLOps & Production               | `cloud-ml-comparison.md`, `ml-architecture-patterns.md` |
| 6      | Specialized Topics               | All reference files                                 |

---

## How to Use

### Learning Mode

1. Ask Claude: "Show me the crash course overview" or "What's in Module 2?"
2. Follow the curriculum day-by-day or module-by-module
3. Ask Claude questions from the "Questions to Ask Claude" lists
4. Request checklists: "Give me the Day 3 checklist"
5. Ask Claude to quiz you or explain concepts as needed

### Reference Mode

When working on real projects, ask Claude:
- "Compare options for [specific use case]"
- "What's the architecture for [type of ML system]?"
- "Red flags to watch for when evaluating [vendor/approach]"
- "Estimate costs for [workload description]"

### Expanding the Knowledge Base

Add your own materials to `knowledge-base/`:
- Company ML infrastructure docs
- Vendor-specific pricing sheets
- Case studies from your projects
- Compliance requirements for your industry
- Additional curriculum modules

Then re-upload updated files to your Claude Project.

---

## Bundling for Distribution

### Create a ZIP file

```bash
cd /Users/brianlangbecker/Documents/GitHub
zip -r ml-sa-learning.zip ml-solutions-architect-learning/ \
    -x "*.DS_Store" \
    -x "*/.git/*" \
    -x "*.html"
```

### Create a tarball

```bash
cd /Users/brianlangbecker/Documents/GitHub
tar -czvf ml-sa-learning.tar.gz \
    --exclude='.DS_Store' \
    --exclude='.git' \
    --exclude='*.html' \
    ml-solutions-architect-learning/
```

### Share via Git

```bash
cd ml-solutions-architect-learning
git init
git add .
git commit -m "Initial commit: ML for Solutions Architects learning project"
# Then push to GitHub, GitLab, etc.
```

---

## Updating

When you add or modify files:

1. Add new files to `knowledge-base/`
2. Update `knowledge-base/CURRICULUM.md` to reference new content
3. Update `knowledge-base/CRASH-COURSE.md` if it affects crash course days
4. Re-upload all changed files to your Claude Project

---

## Customization

### For Your Organization

1. Fork/copy this project
2. Add company-specific content:
   - Internal ML platform documentation
   - Approved vendor list
   - Compliance requirements
   - Architecture standards
3. Modify custom instructions to reference your company context
4. Distribute to your team

### For Different Roles

Adjust the custom instructions in `CLAUDE-PROJECT-INSTRUCTIONS.md`:

- **Data Engineers:** Focus on data pipelines, feature stores
- **DevOps/Platform:** Focus on MLOps, infrastructure, monitoring
- **Product Managers:** Focus on capabilities, costs, timelines
- **Executives:** Focus on ROI, risk, strategic decisions

---

## Requirements

- Claude.ai account (free tier works, Pro recommended)
- Web browser
- Text editor (to view curriculum files locally)

No coding required. No local software installation needed.

---

## Support

This is a personal learning project. Customize as needed for your use case.

For questions about Claude Projects: [Claude Documentation](https://docs.anthropic.com)
