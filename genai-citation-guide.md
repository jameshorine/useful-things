# Student Guide to Citing Generative AI

**Citation Standards & Documentation Best Practices**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Citation Formats by Style Guide](#2-citation-formats-by-style-guide)
3. [The Artificial Intelligence Disclosure (AID) Framework](#3-the-artificial-intelligence-disclosure-aid-framework)
4. [Creating Documentation Artifacts](#4-creating-documentation-artifacts)
5. [Writing Disclosure Statements](#5-writing-disclosure-statements)
6. [Quick Reference Checklist](#6-quick-reference-checklist)
7. [References](#7-references)

---

## 1. Introduction

When you use generative AI tools in academic work, transparency and proper attribution are essential. This guide provides current citation formats from major style guides and best practices for creating documentation artifacts that demonstrate responsible AI use.

### Core Principles

- **AI cannot be listed as an author** (per ACM, APA, IEEE, and most publishers)
- **All AI use must be disclosed**, even for editing and grammar assistance
- **You remain accountable** for accuracy, ethics, and originality of all content
- **Document your process**, not just your output

---

## 2. Citation Formats by Style Guide

### IEEE Style

IEEE requires disclosure in the acknowledgments section. The IEEE Editorial Style Manual (March 2025) states that the AI system must be identified and specific sections using AI-generated content must be accompanied by an explanation of how the AI was used.

**Acknowledgments Statement Format:**

> "Portions of Section III were developed with assistance from [Tool Name] ([Provider], [Version]). The AI was used to [specific use, e.g., generate initial code structure, refine technical explanations]. All outputs were reviewed, verified, and modified by the authors."

**In-Text Citation (following Chicago, per IEEE guidance):**

```
(ChatGPT [OpenAI], response to question from author, 15 January 2026)
```

---

### APA Style (7th Edition)

APA updated guidance in September 2025. Cite specific AI chats when helpful for readers; describe usage in your Method section or Introduction.

**Reference Entry for Specific Chat:**

```
OpenAI. (2026, January 15). Vulnerability analysis methodology [Generative AI chat]. 
    ChatGPT. https://chatgpt.com/share/[unique-id]
```

**Reference Entry for General Tool:**

```
OpenAI. (2025). ChatGPT (GPT-4) [Large language model]. https://chatgpt.com
```

**In-Text Citation:**

> When prompted about secure coding practices, ChatGPT indicated that input validation is "the first line of defense" (OpenAI, 2026).

---

### ACM Style

ACM policy states that AI tools may not be listed as authors, but use must be fully disclosed. Place disclosure in the appropriate section of your paper.

**Disclosure Format:**

> "This work utilized [Tool Name] ([Provider]) for [specific purpose]. The tool was accessed on [date] and used to [description]. The authors reviewed and validated all AI-generated content."

---

### MLA Style

MLA does not treat AI as an author. Cite when you paraphrase, quote, or incorporate AI-generated content. Acknowledge functional uses (editing, translation) in a note or your text.

**Works Cited Entry:**

```
"Explain common SQL injection attack vectors" prompt. ChatGPT, GPT-4 version, 
    OpenAI, 15 Jan. 2026, chat.openai.com.
```

**In-Text Citation:**

```
("Explain common SQL")
```

---

### Chicago Style

Chicago Manual of Style 18th edition (Section 14.112) provides guidance for citing AI-generated content. Cite under the name of the publisher/developer.

**Bibliography Entry:**

```
OpenAI. Response to "Describe buffer overflow mitigation techniques." ChatGPT-4, 
    January 15, 2026. https://chat.openai.com/share/[id]
```

**Footnote:**

```
OpenAI, response to "Describe buffer overflow mitigation techniques," ChatGPT-4, 
    January 15, 2026.
```

---

## 3. The Artificial Intelligence Disclosure (AID) Framework

The AID Framework, developed by Dr. Kari D. Weaver at the University of Waterloo (2024), provides a structured, standardized approach to disclosing AI use across all stages of research and writing. It is designed to be both human- and machine-readable, making it particularly valuable for academic and technical work.

### Why Use the AID Framework?

- Provides consistent structure across different types of AI use
- Maps to specific stages of the research/writing process
- Peer-reviewed and published in *C&RL News*
- Licensed CC-BY-SA 4.0 for adaptation
- Complements (rather than replaces) formal citations

### AID Statement Structure

An AID Statement is appended to your paper (similar to an Acknowledgements section) using this format:

```
AID Statement: Artificial Intelligence Tool: [tools used]; [Heading]: [description]; 
[Heading]: [description].
```

Each `heading: statement` pair ends with a semicolon, except the last one which ends with a period. Only include headings for stages where AI was actually used.

### AID Framework Categories

The framework defines 14 categories. Use only those relevant to your work:

| # | Category | Description |
|---|----------|-------------|
| 1 | **Artificial Intelligence Tool(s)** | Tool names, versions, dates of use, known limitations |
| 2 | **Conceptualization** | Development of research idea, hypothesis, or framing |
| 3 | **Methodology** | Planning and study design contributions |
| 4 | **Information Collection** | Surfacing patterns in literature, identifying relevant sources |
| 5 | **Data Collection Method** | Development of software or instruments for the study |
| 6 | **Execution** | Direct conduct of research (e.g., web scraping, synthetic surveys) |
| 7 | **Data Curation** | Management and organization of data |
| 8 | **Data Analysis** | Statistical analysis, regressions, text analysis |
| 9 | **Privacy and Security** | How data privacy/security were maintained |
| 10 | **Interpretation** | Categorizing, summarizing data, suggesting conclusions |
| 11 | **Visualization** | Creating graphs, charts, visual representations |
| 12 | **Writing – Review & Editing** | Revision and editing of manuscript text |
| 13 | **Writing – Translation** | Translation across languages at any drafting stage |
| 14 | **Project Administration** | Managing budgets, timelines, communications |

### Example AID Statements

**For a Cybersecurity Capstone Project:**

> AID Statement: *Artificial Intelligence Tool*: Claude Opus 4.5 (Anthropic), accessed January 2026, and GitHub Copilot (Microsoft), used throughout development; *Conceptualization*: AI assisted in brainstorming threat vectors for IoT device security assessment; *Methodology*: AI suggested STRIDE framework application for threat modeling; *Data Collection Method*: AI generated initial Python scripts for vulnerability scanning, all code was reviewed and modified; *Writing – Review & Editing*: AI provided feedback on technical clarity of documentation sections.

**For a Research Paper:**

> AID Statement: *Artificial Intelligence Tool*: ChatGPT-4 (OpenAI), accessed December 2025–January 2026; *Information Collection*: AI assisted in identifying relevant literature on zero-trust architectures; *Writing – Review & Editing*: AI suggested improvements to technical explanations in Sections 3 and 4, all suggestions were evaluated and selectively incorporated.

### Citing the AID Framework

If you use the AID Framework, cite the original publication:

```
Weaver, K. D. (2024). The artificial intelligence disclosure (AID) framework: 
    An introduction. C&RL News, 85(10), 407-411. 
    https://crln.acrl.org/index.php/crlnews/article/view/26548
```

---

## 4. Creating Documentation Artifacts

Beyond formal citations and AID Statements, maintaining artifacts of your AI interactions demonstrates academic integrity and enables reproducibility. These artifacts should be preserved alongside your work.

### Essential Artifact Components

| Component | What to Capture |
|-----------|-----------------|
| **Tool Identification** | Model name, version, provider, access date/time (ISO 8601 format) |
| **Prompts** | Full text of all prompts used, including iterative refinements |
| **Outputs** | Complete AI responses (not just excerpts you used) |
| **Modifications** | What you changed, added, or removed from AI output |
| **Verification** | How you validated accuracy, tested code, or fact-checked claims |
| **Purpose** | Why you used AI for this task and how it contributed to your work |

### Recommended Artifact Formats

#### Option 1: AI Interaction Log (Structured)

Create a structured log file (JSON, YAML, or Markdown) for each significant AI interaction:

```yaml
interaction_id: capstone-2026-001
tool:
  name: Claude
  version: "Opus 4.5"
  provider: Anthropic
  access_date: "2026-01-15T14:30:00Z"
  
purpose: "Generate initial threat model structure for IoT device"
aid_category: "Data Collection Method"

prompts:
  - sequence: 1
    text: "Create a STRIDE threat model template for a smart thermostat..."
    timestamp: "2026-01-15T14:30:00Z"
    
outputs:
  - sequence: 1
    summary: "Generated Python class structure with threat categories"
    full_response_file: "artifacts/response_001.txt"
    
human_modifications:
  - Added company-specific asset categories
  - Corrected threat scoring methodology
  - Integrated with existing codebase patterns
  
verification:
  - Tested threat enumeration against OWASP IoT Top 10
  - Validated scoring formula with advisor
  - Code review by team member
```

#### Option 2: Appendix with Chat Exports

- Export full conversation transcripts from the AI tool
- Include shareable URLs when available (ChatGPT, Claude provide these)
- Add annotations explaining what portions were used and how
- Reference the appendix in your main document

#### Option 3: Inline Documentation (for code)

For code-heavy projects, document AI assistance directly in your source files:

```python
# AI-ASSISTED: Initial function structure generated by Claude (Opus 4.5)
# Date: 2026-01-15
# AID Category: Data Collection Method
# Prompt: "Write a Python function to validate JWT tokens..."
# Modifications: Added custom claim validation, error handling, 
#                logging, and integration with our auth module
# Verification: Unit tests in test_jwt_validator.py

def validate_jwt_token(token: str, expected_claims: dict) -> bool:
    """Validate JWT token against expected claims."""
    # [implementation code...]
```

---

## 5. Writing Disclosure Statements

In addition to AID Statements, you may need prose-format disclosure statements for Methods sections or Acknowledgments. These complement the structured AID format with narrative explanation.

### Template Structure

1. **Identify the tool(s):** Name, version, provider
2. **Specify the scope:** Which sections or tasks involved AI
3. **Describe the purpose:** Why AI was used (efficiency, ideation, drafting, etc.)
4. **Explain your process:** How you reviewed, modified, and verified outputs
5. **Assert accountability:** Confirm you take responsibility for final content

### Example Disclosure Statements

**For a Capstone Project:**

> "This project utilized Claude (Opus 4.5, Anthropic) and GitHub Copilot for development assistance. Claude was used during the design phase to brainstorm threat vectors and generate initial documentation structure. GitHub Copilot assisted with code completion during implementation. All AI-generated content was reviewed for accuracy, modified to fit project requirements, and tested thoroughly. Security-critical code sections were manually written without AI assistance and subjected to additional peer review. The authors take full responsibility for all content and have verified that AI suggestions do not introduce vulnerabilities. Complete interaction logs are provided in Appendix C."

**For Code Assignments:**

> "I used Claude to help debug my authentication module after encountering a JWT validation error I could not resolve independently. I provided the error message and relevant code context. The AI identified a timing issue in my token expiration check and suggested a fix using time-safe comparison. I implemented the suggested approach, wrote additional test cases to verify the fix, and documented my understanding of the vulnerability in code comments. The interaction transcript is saved in /docs/ai-logs/."

---

## 6. Quick Reference Checklist

Use this checklist before submitting work that involved AI assistance:

### Citation Checklist

- [ ] Identified AI tool by name, version, and provider
- [ ] Included access date for all AI interactions
- [ ] Provided shareable URL or transcript where available
- [ ] Used correct citation format for my required style guide
- [ ] Included AID Statement with appropriate category headings
- [ ] Placed disclosure in appropriate section (Methods, Acknowledgments, or as specified)

### Documentation Checklist

- [ ] Saved complete prompts used (not just summaries)
- [ ] Preserved full AI responses (in appendix or separate files)
- [ ] Documented what modifications I made to AI output
- [ ] Explained my verification/validation process
- [ ] Organized artifacts in a reproducible, findable location

### Integrity Checklist

- [ ] Verified all factual claims independently
- [ ] Tested all code for correctness and security
- [ ] Confirmed AI use aligns with assignment/course policy
- [ ] Can explain and defend all content in my submission
- [ ] Would be comfortable if my AI interaction logs were reviewed

---

## 7. References

### AID Framework (Featured Resource)

Weaver, K. D. (2024). The artificial intelligence disclosure (AID) framework: An introduction. *C&RL News, 85*(10), 407-411. https://crln.acrl.org/index.php/crlnews/article/view/26548

Weaver, K. D. (2024). *The artificial intelligence disclosure (AID) framework* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2408.01904

University of Waterloo Library. (2024, November 20). Attribution and the AID framework. *ChatGPT and Generative Artificial Intelligence (AI) Research Guide*. https://subjectguides.uwaterloo.ca/AIDFramework

### Publisher Policies & Official Style Guides

American Psychological Association. (2023, April 7). How to cite ChatGPT. *APA Style Blog*. https://apastyle.apa.org/blog/how-to-cite-chatgpt

American Psychological Association. (2024, February 23). APA Journals publishing policies on generative AI. *APA Publishing Policies*. https://www.apa.org/pubs/journals/resources/publishing-policies

American Psychological Association. (2025, September 9). Citing generative AI in APA Style: Part 1—Reference formats. *APA Style Blog*. https://apastyle.apa.org/blog/cite-generative-ai-references

Association for Computing Machinery. (2025, September 16). ACM policy on authorship. *ACM Publications*. https://www.acm.org/publications/policies/new-acm-policy-on-authorship

IEEE. (2025, March 25). IEEE editorial style manual for authors. *IEEE Author Center*. https://journals.ieeeauthorcenter.ieee.org/your-role-in-article-production/ieee-editorial-style-manual/

IEEE. (2025). IEEE publication services and products board operations manual (Section 8.2.1.B10). https://pspb.ieee.org/images/files/files/opsmanual.pdf

Modern Language Association. (2023). How do I cite generative AI in MLA style? *MLA Style Center*. https://style.mla.org/citing-generative-ai/

University of Chicago Press. (2024). Citing AI-generated content (Section 14.112). *The Chicago manual of style* (18th ed.). https://www.chicagomanualofstyle.org/

### Library Guides & Educational Resources

Caulfield, J. (2024, November 6). ChatGPT citations: Formats & examples. *Scribbr*. https://www.scribbr.com/ai-tools/chatgpt-citations/

Central Michigan University Libraries. (2024). Publisher policies on AI. *Research Guides*. https://libguides.cmich.edu/c.php?g=1432223&p=10631384

Duke University Libraries. (2025). Citing artificial intelligence (AI). *Citing Sources LibGuide*. https://guides.library.duke.edu/citing/AI

Franklin University Library. (2024). ChatGPT—APA citation style 7th edition. *Research Guides*. https://guides.franklin.edu/APA/chatgpt

Intermountain Health Library Services. (2024). Publisher policies on AI. *Citing AI LibGuide*. https://ihlibrary.libguides.com/c.php?g=1483006&p=11056163

Johns Hopkins University Libraries. (2025, April). More styles (IEEE, ACM, AMA). *Citing Sources Guides*. https://guides.library.jhu.edu/citing/more-styles

Los Angeles Valley College Library. (2025). ChatGPT & generative AI—APA citation and paper formatting guide. *LibGuides*. https://lib.lavc.edu/c.php?g=1038294&p=9922908

McMaster University Library. (2025). How do I cite generative AI? *LibGuides*. https://libguides.mcmaster.ca/cite-gen-ai

Southern New Hampshire University Library. (2025). How do I cite AI (like ChatGPT) in APA style? *Library FAQ*. https://libanswers.snhu.edu/faq/386764

Texas A&M University Libraries. (2024). Cite ChatGPT in APA/MLA. *AI-Based Literature Review Tools Guide*. https://tamu.libguides.com/c.php?g=1289555&p=9679433

University of Guelph-Humber Library. (2024, February). ChatGPT & AI tools—APA style 7th edition. *Research Guides*. https://guelphhumber.libguides.com/c.php?g=716556&p=5279441

University of Maryland Global Campus Library. (2025). AI: ChatGPT, etc.—APA 7th edition citation examples. *LibGuides*. https://libguides.umgc.edu/c.php?g=1003870&p=10106598

University of Virginia Library. (2025, March 14). Publishing with AI. *Generative AI at UVA LibGuide*. https://guides.lib.virginia.edu/genai/publishing

University of Wisconsin-Madison Libraries. (2025, December). Citing generative AI. *Generative AI Research Guide*. https://researchguides.library.wisc.edu/GenerativeAI/Citing

### Academic Integrity Resources

Cornell University Center for Teaching Innovation. (2024). AI & academic integrity. https://teaching.cornell.edu/generative-artificial-intelligence/ai-academic-integrity

Florida State University. (2025). Academic integrity and generative AI. *FSU Artificial Intelligence*. https://ai.fsu.edu/academic-integrity

Grammarly. (2025, April 22). How to cite ChatGPT in APA, MLA, and Chicago styles. *Grammarly Blog*. https://www.grammarly.com/blog/citations/how-to-cite-chatgpt/

Regis University Library. (2024). Academic integrity and AI. *Ethical Use of Artificial Intelligence Guide*. https://libguides.regis.edu/artificial_intelligence

Turnitin. (2024). Academic integrity in the age of AI: Instructional resources. https://www.turnitin.com/instructional-resources/packs/academic-integrity-in-the-age-of-ai

University at Buffalo Office of Academic Integrity. (2024). Artificial intelligence guidance. https://www.buffalo.edu/academic-integrity/instructors/protect/ai-guidance.html

University of Kansas Center for Teaching Excellence. (2024). Maintaining academic integrity in the AI era. https://cte.ku.edu/maintaining-academic-integrity-ai-era

University of North America. (2025). AI policy: Student focus. https://uona.edu/ai/policy/student-focus

University of Pittsburgh Teaching Center. (2024). Generative AI: Encouraging academic integrity. https://teaching.pitt.edu/resources/encouraging-academic-integrity/

Vanderbilt University Center for Teaching. (2024). Academic integrity and generative AI. https://www.vanderbilt.edu/generative-ai/academic-integrity/

### Peer-Reviewed Literature

Alharbi, A., et al. (2025, January 23). Reassessing academic integrity in the age of AI: A systematic literature review on AI and academic integrity. *Computers and Education: Artificial Intelligence*. https://www.sciencedirect.com/science/article/pii/S2590291125000269

---

## Document Information

| Field | Value |
|-------|-------|
| **Version** | 1.1 |
| **Date Created** | January 20, 2026 |
| **Intended Audience** | Cybersecurity Engineering Masters Capstone Students |
| **Purpose** | Guidance on proper citation and documentation of generative AI tool usage in academic work |

### AI Disclosure for This Document

> **AID Statement:** *Artificial Intelligence Tool*: Claude Opus 4.5 (Anthropic), accessed January 20, 2026; *Information Collection*: AI assisted in searching and synthesizing current guidance from style manuals and academic institutions; *Writing – Review & Editing*: AI structured document content and generated formatting; all content was reviewed for accuracy against cited sources.
>
> The human author determined document scope, verified citations, and takes responsibility for final content.

---

## License

This guide may be adapted for educational use with attribution. The AID Framework content is used under [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) per Dr. Kari D. Weaver's licensing terms.

---

*Last updated: January 20, 2026*
