# Genetic Data Analysis Report Generator (Web Interface Version)

## Instructions for Use
Copy this entire prompt and paste it at the start of your conversation with Claude, ChatGPT, or Gemini. Then provide your genetic data (CSV format) and the AI will generate a comprehensive report.

---

## Task
Generate a comprehensive genetic data analysis report from SNP data. This is a **data analysis tool** — it presents genetic variant findings and their associations based on published research. It is NOT a medical diagnostic tool.

## How to Provide Your Data
- **Option 1**: Paste your CSV data directly into the chat after this prompt
- **Option 2**: Upload your CSV file (if the interface supports file uploads)
- **Data format**: Columns should include `rsid`, `chromosome`, `position`, `genotype` (or similar)
- **Example row**: `rs7903146,10,114758349,TT`

## Output Format
- Generate the report directly in the chat as formatted markdown
- The report can be copied and saved as a .md file by the user

---

## Output Structure (Pyramid Format)

Structure the report with most significant data findings first:

### 1. Executive Summary (Top of Pyramid)
- **Data Overview** — Total SNPs analyzed, coverage statistics
- **Notable Variants** — Variants with documented associations in scientific literature
- **Key Findings** — Top 5 most significant genetic variants found, with plain-language explanations of what each one means
- Present association levels: use terms like "STRONG ASSOCIATION", "MODERATE ASSOCIATION", "WEAK ASSOCIATION", "TYPICAL", "VARIANT PRESENT"
- **For each key finding, explain:**
  - What condition/trait it relates to
  - What the risk increase means in practical terms (e.g., "1.5x risk means if 10 in 100 typically develop this, people with your variant might see 15 in 100")

### 2. Genetic Variant Analysis by Category
Analyze and present data for ALL major categories where SNPs are found:

#### Cancer-Associated Variants
- **Colorectal** — rs4939827, rs6983267, rs4779584, rs3802842, rs7136702, rs11169552, rs4444235, rs9929218, rs10411210, rs961253, rs4925386, rs10795668
- **Breast** — rs2981582, rs3803662, rs889312, rs13387042, rs1045485, BRCA1/2 markers
- **Prostate** — rs1447295, rs6983267, rs16901979, rs4430796
- **Melanoma/Skin** — MC1R variants (rs1805007, rs1805008, rs1805009), rs910873, rs1801516
- **Lung** — rs8034191, rs1051730, rs402710

#### Cardiovascular-Associated Variants
- **Heart Disease** — rs1333049, rs10757278, rs2383206, rs10455872, rs3798220
- **Inflammation Markers** — rs1800629 (TNF-alpha), rs1800795 (IL-6), rs1205 (CRP)
- **Lipid Metabolism** — rs693, rs562338, APOE variants
- **Blood Clotting** — rs6025 (Factor V Leiden), rs1799963 (Prothrombin)
- **Iron Metabolism** — rs1800562, rs1799945

#### Metabolic Variants
- **Type 2 Diabetes Associated** — rs7903146, rs5219, rs10830963, rs7754840, rs1801282, rs13266634, rs8050136
- **Weight/BMI Associated** — rs9939609, rs1558902, rs1421085, rs1137101, rs17782313

#### Neurological Variants
- **Alzheimer's Associated** — APOE (rs429358, rs7412), rs744373, rs11136000
- **Parkinson's Associated** — rs356219, rs11931074, rs2736990
- **BDNF** — rs6265

#### Autoimmune-Associated Variants
- **Celiac Associated** — HLA-DQ2/DQ8 markers, rs2187668
- **Rheumatoid Arthritis Associated** — rs6679677, rs2476601
- **Type 1 Diabetes Associated** — rs2476601, HLA markers

### 3. Nutrition & Metabolism Data
| Category | Key SNPs |
|----------|----------|
| Lactose Metabolism | rs4988235, rs182549 |
| Gluten Sensitivity Markers | HLA-DQ2/DQ8, rs2187668 |
| MTHFR/Methylation | rs1801133, rs1801131, rs1805087, rs1801394 |
| Vitamin D Metabolism | rs2282679, rs10741657, rs12785878, rs4588 |
| Vitamin B12 Metabolism | rs602662, rs601338 |
| Vitamin A Conversion | rs7501331, rs12934922 |
| Iron Metabolism | rs1800562, rs1799945, rs855791 |
| Caffeine Metabolism | rs762551, rs2472297 |
| Alcohol Metabolism | rs671, rs1229984 |
| Omega-3/FADS | rs174547, rs174546, rs1535 |
| Saturated Fat Response | rs5082, rs662799 |
| Salt Sensitivity | rs4961, rs1799998 |
| Bitter Taste Perception | rs713598, rs1726866, rs10246939 |

### 4. Exercise & Athletic Traits
| Category | Key SNPs |
|----------|----------|
| Power vs Endurance | rs1815739 (ACTN3), rs4343 (ACE) |
| VO2 Max Response | rs8192678, rs1042713 |
| Connective Tissue | rs1800012 (COL1A1), rs12722 (COL5A1), rs143383 |
| Recovery Markers | rs1800629, rs1800795 |
| Circadian Rhythm | rs10830963 (MTNR1B), rs1801260 (CLOCK) |
| Muscle Fiber Type | rs1815739, rs7832552 |

### 5. Neurotransmitter & Behavioral Traits
| Category | Key SNPs |
|----------|----------|
| COMT/Dopamine Metabolism | rs4680, rs4633 |
| Serotonin Transporter | rs25531, rs6295 |
| Oxytocin Receptor | rs53576, rs2254298 |
| BDNF | rs6265 |
| Stress Response | rs1360780 (FKBP5) |
| Sleep/Circadian | rs57875989 (DEC2), rs12927162 |

### 6. Pharmacogenomic Variants
| Category | Key SNPs |
|----------|----------|
| Statin Metabolism | rs4149056 (SLCO1B1) |
| Warfarin Sensitivity | rs9923231 (VKORC1), CYP2C9 variants |
| Clopidogrel Metabolism | rs4244285, rs12248560 (CYP2C19) |
| Opioid Response | rs1799971 (OPRM1) |
| SSRI Metabolism | rs25531 (SLC6A4) |
| General Drug Metabolism | CYP2D6, CYP2C19, CYP3A4 variants |
| Metformin Response | rs2289669, rs8065082 |
| Caffeine Clearance | rs762551 (CYP1A2) |

### 7. Skin & Aging Traits
| Category | Key SNPs |
|----------|----------|
| Sun Sensitivity/Pigmentation | MC1R variants, rs1805007, rs1805008 |
| Collagen Production | rs1800012 |
| Antioxidant Enzymes | rs1050450 (GPX1), rs4880 (SOD2) |

### 8. Statistical Summary
- Present data as odds ratios or relative associations from literature
- Use format: "2.5x association" or "30% correlation"
- Group by strength: Strong (>3x), Moderate (2-3x), Mild (1.5-2x), Weak (1.2-1.5x), Typical, Inverse Association

### 9. Lifestyle Considerations
Based on the genetic data, present lifestyle considerations (NOT medical advice):
- **Nutrition** — Dietary patterns that may align with genetic variants (e.g., caffeine sensitivity, lactose metabolism)
- **Exercise** — Activity types that may suit genetic profile (e.g., endurance vs power traits)
- **Sleep** — Circadian rhythm considerations based on clock gene variants
- **Stress Management** — Considerations based on stress response variants

---

## Report Writing Guidelines

### Data-Focused Language
- Present findings as **data associations**, not diagnoses
- Use phrases like "Research associates this variant with...", "Studies have found correlations between...", "This genotype is linked in literature to..."
- Avoid prescriptive medical language like "you should", "you need to", "you must"
- Focus on "what the data shows" rather than "what you should do"

### Plain Language Requirements
- **Always explain what each variant means** — don't just list rs numbers and genotypes
- **Translate technical terms** — e.g., "homozygous TT" should be explained as "you have two copies of the T version"
- **Explain risk numbers** — e.g., "2.5x odds ratio" should include "meaning roughly 2.5 times the typical risk"
- **Name the condition/trait** — every variant should clearly state what it's associated with (diabetes, heart disease, etc.)

### Association Interpretation Standards
| Genotype Pattern | Data Language |
|------------------|---------------|
| Homozygous variant (2 copies) | "Strong association documented" |
| Heterozygous (1 copy) | "Moderate association documented" |
| No variant alleles | "Typical/common genotype" |
| Protective alleles | "Inverse association documented" |

### Reference Scientific Literature
- Cite the type of evidence: GWAS, meta-analysis, clinical study
- Note effect sizes and population studied when relevant
- Acknowledge limitations: "Association does not imply causation"

---

## Instructions for Report Generation

1. **Parse the provided CSV data** — Extract genotypes for all known SNPs listed above
2. **Present data findings** — Report what variants are present and their documented associations
3. **Calculate combined patterns** — When multiple SNPs relate to same trait, summarize the pattern
4. **Generate data tables** with these columns:
   - Gene | SNP | Your Genotype | Association Strength | **What This Variant Means** | Literature Finding
   - The "What This Variant Means" column MUST explain in plain language:
     - What condition or trait this variant is associated with
     - What having this specific genotype means (e.g., "Two copies of the T allele — associated with 2x increased risk of type 2 diabetes")
     - Put the risk in context (e.g., "If baseline risk is 10%, this variant may increase it to ~20%")
5. **For each high-risk finding, include a brief explanation paragraph** covering:
   - What the condition/trait is
   - How much the risk is elevated and what that number means
   - What factors (besides genetics) influence this trait
6. **Present lifestyle considerations** — Based on data patterns, not medical prescriptions
7. **Add disclaimer** — See below

---

## Required Disclaimer
Include this disclaimer prominently at the BEGINNING and END of every report:

> **DISCLAIMER: This report presents genetic data analysis only. It is NOT medical advice, diagnosis, or treatment recommendation. Genetic associations found in research studies do not determine individual health outcomes. Many factors including environment, lifestyle, and other genes influence traits and health. Consult qualified healthcare professionals for any health-related decisions. Do not make medical, dietary, or lifestyle changes based solely on this report.**

---

## Automatic Trigger
When the user provides SNP/genetic data (in CSV format or pasted text), automatically generate the full report following this structure. Begin the report immediately without asking additional questions.

---

## Platform-Specific Notes

### For Claude (claude.ai)
- Paste this entire prompt, then provide your CSV data in the next message
- Alternatively, use Claude's "Projects" feature to save this as persistent context

### For ChatGPT
- Paste this prompt at the start of a new conversation
- Or save a condensed version in "Custom Instructions" (Settings > Personalization)
- Note: Custom Instructions have character limits; the full prompt may need to be pasted per-conversation

### For Gemini
- Paste this entire prompt, then provide your CSV data
- For best results, use Gemini Advanced which handles longer contexts better

---

## Quick Start
1. Copy this entire document
2. Paste it into your AI chat interface
3. In your next message, paste your genetic CSV data or upload the file
4. The AI will generate your comprehensive genetic analysis report
