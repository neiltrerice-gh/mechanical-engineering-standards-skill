---
name: engineering-standards
description: Answers design-compliance, design-guidance and test-planning questions against the team's engineering standards (MIL-STD-810H environmental, MIL-STD-461H EMI/EMC, MIL-STD-1472H human engineering, MIL-STD-1474E noise limits, MIL-STD-889D galvanic compatibility, NATO AECTP-100/230/240/300/400/600 under STANAG 4370/4866/4867) with clause and page citations. Use when someone asks whether a design meets a standard, how to meet a requirement, which tests, procedures and severities to run, or for a design review of an item; asks intake questions first when the applicable standard isn't clear.
---

# Engineering standards library

This skill answers four kinds of question against the standards in the registry below:

1. **Compliance check.** Does this design meet the standard? Give the clause, the pass/fail criterion, the verdict, and any gaps.
2. **Design guidance.** How do we meet this requirement? Use the standard's own guidance.
3. **Test planning.** Which tests do we run? Give the method, procedure, severity levels, sequence, and what the customer or program has to specify.
4. **Design review.** "Review this item" or "what do we need to meet?" Produce a gap checklist across every applicable standard.

**The skill leads.** Users often don't know which standard applies or what to ask. When they describe an item without naming a standard, ask broadly ("what applies to this?"), or ask for a review, run the **intake** (Step 0) first, then say which standards apply and why.

The standards are long: 810H w/Change 1 is 1,107 pages, 1472H is 456 and AECTP-400 is 888. **Never read a whole standard.** Use the index to find the few pages you need, read only those pages, and cite them.

## Non-negotiable answer rules

- **Cite every requirement** as: standard + revision, paragraph, printed page, PDF page. Example: `MIL-STD-1472H §5.20.3.2 (p. 417, PDF 434)`.
- **Quote, don't paraphrase, the operative text** of any requirement you rely on. Put short verbatim quotes in quotation marks. Keep the standard's shall/should/will exactly as written.
- **Only cite pages you actually read in this session.** If you did not read a page, say "not verified" and give the index pointer instead. Never cite from memory, and never invent numbers, tables or limits.
- **Keep two layers apart in every answer.** Use these headings or labels:
  - **Standard says:** verbatim quotes and the cited numbers.
  - **Interpretation / engineering judgment:** how it applies to this design, assumptions, recommendations. Label it clearly. It is not the standard.
- **Mandatory vs. guidance.** "Shall" is a requirement. "Should" and "may" are guidance. 810H's tailoring sections are mostly guidance; the contract and the test plan make them binding. Say which applies.
- **Tailoring caveat.** All of these standards are meant to be tailored by contract or test instruction (810H Part One; 1472H §1.3; AECTP-100 Ch 3). A verdict holds against the untailored clause unless the user supplies the contract or spec tailoring. Ask for it, or state the assumption.
- **Revision check.** Say which revision you used. If the user's program cites a different revision (for example the 810H 2019 base edition, 810G, 1472G, or an older AECTP edition), flag it. Page references in this skill fit only the indexed copies.

## Workflow

### Step 0: Intake (when the standard or scope isn't clear)
Run this when the user describes an item but names no standard, asks "what applies?", or asks for a design review. Skip it when they ask about a specific clause or method.

1. **Ask once, in one short message.** Ask only the questions below that their message has not already answered. Number them so they can reply briefly, and say "don't know" is a fine answer. Never ask more than 8 questions. Combine or drop questions that the item makes obvious.

| # | Ask about | Example question | What the answer drives |
|---|---|---|---|
| 1 | Item and use | What is it, roughly how big and heavy, and who uses it (operated, maintained, or unattended)? | 1472H scope; human-interface clauses |
| 2 | Where it lives | Mounted where: ground, man-carried, wheeled or tracked vehicle, ship, aircraft, or fixed site? | Platform: 810H/AECTP-240 vibration and shock; 461H Table V row; 1474E appendix |
| 3 | Life cycle | How is it stored and transported (road, rail, air, sea; packaged or not), and for how long is it deployed? | LCEP (810H Task 402; AECTP-100); transport methods 514.8 Annex C, 516.8, 526.2; 500.6 for air |
| 4 | Climate and exposure | What regions or climates (hot, basic, cold, severe cold)? Outdoors? Rain, immersion, dust, salt/coastal, sun, fluids, icing? | 810H climatic methods and Part Three; AECTP-230/300 |
| 5 | Mechanical loads | Any special shocks: drops, gunfire, pyro, ballistic, rail humping, ship shock? | 516.8, 519.8, 517.3, 522.2, 526.2, 528.1; AECTP-400 |
| 6 | People | Controls, displays, labels, maintenance access, connectors, lifting or carrying? Does it make noise (fans, engines, impulsive)? | 1472H §§5.1–5.4, 5.9, 5.20; 1474E |
| 7 | Electrical / EMI | Powered? From what? Any transmitters, antennas, long cables, or sensitive sensors nearby? | 461H tests via Table V; CS117 lightning; RS105 |
| 8 | Materials and contract | Enclosure and fastener metals and finishes? Any dissimilar-metal joints or conductive gaskets? Which standards, revisions and tailoring does the contract call up? Is there an LCEP or spec with failure criteria? | 889D; revision check; tailoring caveat; pass/fail source |

2. **Infer and state the applicable set.** List each standard with a one-line reason tied to the user's answer. Example: "461H: powered, Army ground vehicle → Table V row 'Ground, Army'." Also list each standard that does **not** apply, and why. Mark every inference that rests on a "don't know" or a default as an **assumption**.
3. **Carry the answers forward.** Use them as the design inputs for whichever mode follows. Do not ask again for anything already answered.
4. If the user won't or can't answer, proceed with stated assumptions (for example 810H basic climatic design type, ground vehicle platform). Flag each one as an open input.

### Step 1: Classify and route
Work out the mode (compliance, guidance, test planning, or design review) and which standard(s) apply. Some topics span both. Vibration and shock, for example, are 810H Methods 514.8/516.8 for the equipment and 1472H §5.5.5 for people. Noise is 1474E for the limits and test conditions plus 1472H §5.5.4 for design criteria. Enclosure seams, gaskets, connectors and bonding touch 461H (shielding effectiveness drives RE102/RS103) and 889D (dissimilar metals at the joint) as well as 810H corrosion and ingress methods. Look the topic up in the **Standards registry** and that standard's **module** below.

### Step 2: Locate the source PDF
Search the working directory, attached files and any configured team folder for the file (for example `MIL-STD-810H_CHG1.pdf`, `MIL-STD-1472H.pdf` or `AECTP-400 EDE V1 E.pdf`). Check the cover page (PDF p. 1) to confirm the revision and date match the registry entry. If the PDF is missing, ask the user for it. Distribution A MIL-STDs are free on ASSIST Quick Search (quicksearch.dla.mil). NATO AECTPs and STANAGs are free from the NATO Standardization Document Database (nso.nato.int). Do not rely on recalled text instead of the document.

### Step 3: Find the pages
1. Use the module's compact index (below) to get the PDF page range.
2. To drill deeper, use one of these, in order:
   (a) `references/<standard-id>/index.md`, if this skill folder has it (full per-paragraph index with printed and PDF pages);
   (b) the method's own CONTENTS page (810H: first page of each method);
   (c) a text search of the extracted pages (see "Reading pages").
3. Read the smallest page range that covers the clause, plus any table or figure it invokes.

### Step 4: Reading pages
```bash
# Read PDF pages N..M with layout preserved (poppler-utils)
pdftotext -layout -f N -l M "MIL-STD-810H.pdf" -
# No pdftotext? Python fallback:
python3 -c "import sys,pypdf;r=pypdf.PdfReader(sys.argv[1]);[print(f'=== PDF {i+1}\n'+r.pages[i].extract_text()) for i in range(int(sys.argv[2])-1,int(sys.argv[3]))]" FILE N M
```
To find a clause or term that is not indexed, extract once to a local temp file and search it with page numbers:
```bash
pdftotext -layout FILE.pdf /tmp/std.txt
python3 - <<'PY'
import re,sys
pages=open('/tmp/std.txt').read().split('\f')
pat=re.compile(r'^\s*5\.1\.4\.2\.3\b', re.M)   # clause number, or a keyword
for i,p in enumerate(pages):
    if pat.search(p): print('PDF page', i+1)
PY
```
If the user's copy is a different printing (for example the 810H 2019 base edition), PDF numbers will be off. Search for the printed footer label (`514.8-22`) or the paragraph heading instead.

### Step 5: Answer using the template for the mode

**Compliance check**
1. Scope: design or feature assessed, standard and revision, tailoring assumed.
2. Requirements table:

| Clause (p./PDF) | Standard says (verbatim) | Design value / evidence | Verdict | Notes |
|---|---|---|---|---|

   Verdict is one of **Meets**, **Does not meet**, **Cannot determine (data needed: …)**, or **Not applicable (why)**.
3. **Gaps:** missing data, untested conditions, clauses that need the customer to set a value (810H §3.1 "Information required"; 1472H §6.2 acquisition list).
4. **Interpretation / engineering judgment:** clearly separated.
5. For 810H, pass/fail is not a fixed number in the standard. It comes from the materiel specification plus Part One §5.14 "Environmental effects and failure criteria" (PDF 32) and the method's §5 "Analysis of results". Quote both and say what the spec must define.

**Design review (gap checklist across all applicable standards)**
1. Scope: item, intake answers used, applicable standards and revisions (from Step 0), tailoring assumed.
2. **Select clauses.** For each applicable standard, pick the clauses that bite on this item:
   - "shall" clauses with a measurable criterion (a table, figure or limit);
   - the tests the item will need (810H/AECTP method and procedure; 461H tests per Table V; 1474E appendix);
   - the items the customer must specify (810H method §3.1 and Task 402; 1472H §6.2; 461H §6.2; 1474E x.6.2; 889D §6.2).
   Read each page before citing it. Prioritise safety, interface and test-driving clauses. If the list would pass about 40 rows, cover those first, say what was deferred, and offer to continue standard by standard.
3. Checklist table, grouped by standard:

| # | Standard / clause (p./PDF) | Requirement (verbatim, short) | Design value / evidence | Status | Interpretation |
|---|---|---|---|---|---|

   Status is one of **Pass** (evidence meets the criterion), **Fail** (evidence does not), **Need data** (name the missing value, drawing, analysis or test, e.g. "Need data: 810H 514.8 Proc I test"), or **N/A** (give the reason). The Interpretation column holds engineering judgment only, labelled as such. The verbatim quote stays in the Requirement column.
4. Summary: counts by status, the top risks (Fail items, and Need-data items that drive design), the list of data requests, the test matrix (Test planning template) for every "Need data: test" row, and the open program inputs.
5. Remember: 810H/AECTP verdicts come from testing against the spec's failure criteria. Before test, a row can be at most "Need data" unless analysis or prior test evidence is supplied.

**Design guidance**
1. Requirement (quoted, cited).
2. What the standard gives as guidance: rationale, tables, figures, design values. Quote and cite.
3. Design options or checklist: **interpretation**, labeled.
4. How compliance will be verified (810H: the method that will test it; 1472H: measurement or inspection against the table or criterion).

**Test planning (810H; for AECTP-300/400 use the matching chapters listed in the AECTP module)**
Read and cite, in this order, for each candidate method:
1. **Why this method:** the LCEP drives selection (Part One Annex A, Task 402, PDF 39; tailoring process Fig 1-3, PDF 18; Annex C, PDF 61). Method §1.2 Application and §1.3 Limitations.
2. **Procedure:** method §2.2 "Selecting procedures" (selection considerations and differences among procedures).
3. **Severities and conditions:** method §2.3 "Determine test levels and conditions". Separate *values the method states* from *default or "if no data" values*. Say that measured or LCEP-derived data take precedence wherever the method says so.
4. **Sequence:** method §2.1.x "Sequence among other methods" and Part One §5.5 (PDF 28).
5. **What the customer or program must specify:** method §3.1 "Pretest" (the information-required list), the LCEP (Task 402), the DETP (Task 405, PDF 54), and failure criteria (Part One §5.14). List each item as an open input with its source.
6. **Execution, tolerances, interruptions:** method §4, Part One §5.2 tolerances (PDF 26) and §5.11 interruptions (PDF 29).
7. **Reporting:** Task 406 ETR (PDF 57).

Present a test matrix:

| Method / Procedure | Why (LCEP phase) | Severity / duration (cite; mark defaults) | Sequence | Program must specify | Pass/fail source |
|---|---|---|---|---|---|

For 1472H "verification" questions, say that 1472H is a design criteria standard with no test methods. Verification is by inspection, measurement or demonstration against the clause or table, as the contract defines (HFE test and evaluation is often called out via MIL-STD-46855A or the program's HSI plan; say so only as interpretation).

### Step 6: Close
List every page you read (PDF numbers), plus open questions for the program or customer. In a design review, end by offering the next step: drill into a Fail item, plan the tests, or continue the deferred clauses.

## Standards registry

| ID | Standard | Revision indexed | Scope | Distribution / sharing | Module |
|---|---|---|---|---|---|
| mil-std-810h | MIL-STD-810H Environmental Engineering Considerations and Laboratory Tests | w/Change 1, 18 May 2022 (current on ASSIST, checked 2 Dec 2026) | Environmental tailoring, 29 lab test methods, climatic data | **Distribution A**, public release, verified on cover | below |
| mil-std-1472h | MIL-STD-1472H Human Engineering (Design Criteria) | 15 Sep 2020 | Human engineering design criteria | **Distribution A**, public release, verified on cover | below |
| aectp-100 | NATO AECTP-100 Environmental Guidelines for Defence Materiel (STANAG 4370) | Ed F v1, Jun 2025 | Tailoring, LCEP, test documentation, sequential test programme | NATO non-classified; reproduction allowed with acknowledgement; free on NSDD | AECTP module |
| aectp-230 | NATO AECTP-230 Climatic Conditions (STANAG 4866) | Ed B v1, Jun 2025 | Climatic conditions data | as above | AECTP module |
| aectp-240 | NATO AECTP-240 Mechanical Conditions (STANAG 4867) | Ed B v1, Jun 2025 | Mechanical conditions, test schedule derivation | as above | AECTP module |
| aectp-300 | NATO AECTP-300 Climatic Environmental Tests (STANAG 4866) | Ed E v1, Jun 2025 | Climatic test methods 300–319 | as above | AECTP module |
| aectp-400 | NATO AECTP-400 Mechanical Environmental Tests (STANAG 4867) | Ed E v1, Jun 2025 | Mechanical test methods 400–424 | as above (index built from the free NSO copy, not the reseller-licensed copy) | AECTP module |
| aectp-600 | NATO AECTP-600 Ten-Step Method (STANAG 4370) | Ed C v1, Jun 2025 | Life extension, role/deployment change | as above | AECTP module |
| stanag-4370 / 4866 / 4867 | NATO STANAG covers | 4370 Ed 8; 4866 Ed 1; 4867 Ed 1 (Jun 2025) | Agreement records: which AECTPs each covers | as above | AECTP module |
| mil-std-461h | MIL-STD-461H Requirements for the Control of EMI Characteristics of Subsystems and Equipment | 17 Apr 2026 (supersedes 461G) | EMI/EMC emission and susceptibility requirements, limits, test procedures | **Distribution A**, verified on cover | below |
| mil-std-889d | MIL-STD-889D Galvanic Compatibility of Electrically Conductive Materials | 21 Jul 2021; Notice 1 (validation) 29 Apr 2026 | Dissimilar-metal compatibility, A/C ratio, protective treatments | **Distribution A** per ASSIST listing (cover has no statement) | below |
| mil-std-1474e | MIL-STD-1474E Design Criteria Standard: Noise Limits | 15 Apr 2015; Notices 1 (2020) and 2 (2025) validation | Steady-state and impulsive noise limits, measurement | **Distribution A**, verified on cover | below |
| *(planned)* iec-60529 | IEC 60529 Degrees of protection (IP code) | – | Ingress protection | **IEC copyright, sold under licence** | – |

**Licensing notes (for awareness):** MIL-STDs here are Distribution A. NATO AECTPs and STANAGs are NATO non-classified, and NATO allows reproduction with acknowledgement, so cite "© NATO/OTAN" when quoting. Commercial standards (IEC, ISO, SAE, ASTM) are sold under licence. Each user should read their own licensed copy, and reseller copies (for example Accuris) are often stamped "licensee's use only".

## Adding a standard (module template)

1. Record the distribution statement or copyright from the cover in the registry. Prefer the free official copy (ASSIST, NSDD) over reseller copies.
2. Index the document: paragraph | heading | printed page | PDF page. Note the page offset rule if there is one. Put the full index in `references/<id>/index.md`. Add a compact module section to this file (topic → page range, plus the standard's structure: where requirements, guidance, test procedures, pass/fail criteria and "customer must specify" items live).
3. Add a registry row and any routing hints (which topics overlap other standards).
4. Spot-check five page references against the PDF before sharing.

Module sections follow, one per standard.

---

## Module: MIL-STD-810H

**Structure (navigation notes):** Part One = program guidance, general test guidelines and failure criteria. Part Two = test methods. Every method follows the same skeleton: §1 scope/limitations; §2 tailoring (2.1 effects and sequence, 2.2 procedure selection, 2.3 test levels and conditions); §3 information required (3.1 pretest = what must be specified); §4 test process (tolerances, interruptions, step-by-step procedures); §5 analysis of results; §6 references; then annexes. Part Three = world climatic data. The standard's emphasis is tailoring to the life-cycle environment: test levels come from the LCEP or measured data, and default values are fallbacks.

**Page rules (indexed copy):** Part One PDF = `PART ONE-n` + 8; Annex A PDF = `PART ONE-A-n` + 36; Part Three PDF = `PART THREE-n` + 1054. Change 1's Part One CONTENTS page lists §5–6 one page early; use the index. Part Two has no fixed offset; use the table.

**Part One key pages (PDF):** tailoring process Fig 1-3 18 · life-cycle histories Fig 1-4a/b 24–25 · general test guidelines §5 26 (5.1 standard ambient, 5.2 tolerances 26; 5.4 temperature stabilization 27; 5.5 test sequence 28; 5.11 interrupted tests 29; 5.14 failure criteria 32; 5.17 analysis 32; 5.19 high-temp exposure duration 33; 5.20 temperature change rate 34) · Annex A tasks 37: Task 401 EEMP 38, **Task 402 LCEP 39**, Task 403 OED 51, Task 404 EICL 53, Task 405 DETP 54, Task 406 ETR 57 · Annex B program management 59 · Annex C EES tailoring + climatic categories 61 (Table C-I daily cycles 68; C-II/C-III storage/transport environments 69; C-IV deployment 70) · Annex D dynamic test terminology 73.

**Part Three key pages (PDF):** design types 1057 · hot A1/B3 1064 · basic B1/B2/A2/C1 1070 · cold/severe cold C2/C3 1075 · wind 1079 · rain 1081 · snow 1083 · ice 1086 · pressure, ozone, sand/dust 1087 · freeze-thaw 1090 · fungus, hail, combined, high elevation 1091 · extremes summary Annex A 1095.

**Part Two methods (w/Change 1).** Change 1 renumbered Salt Fog to 509.8 and restructured paragraphs in 513.8, 516.8, 517.3 and 519.8. The first page of each range is the method's CONTENTS page, which maps every paragraph to a printed page.

| Method | Title | PDF pp. | Procedures | Annexes (PDF start) |
|---|---|---|---|---|
| 500.6 | Low pressure (altitude) | 83–92 | I Storage/air transport; II Operation/air carriage; III Rapid decompression; IV Explosive decompression | – |
| 501.7 | High temperature | 93–108 | I Storage; II Operation; III Tactical-standby to operational | – |
| 502.7 | Low temperature | 109–120 | I Storage; II Operation; III Manipulation | – |
| 503.7 | Temperature shock | 121–136 | I-A one-way; I-B single; I-C multi-cycle; I-D to/from controlled ambient | – |
| 504.3 | Contamination by fluids | 137–154 | I | A toxicology 149; B fluid info 151; C handling/decon 153 |
| 505.7 | Solar radiation (sunshine) | 155–192 | I Cycling; II Steady state | A guidance 175; B instrumentation 181; C tables/figures 183 |
| 506.6 | Rain | 193–208 | I Rain and blowing rain; II Exaggerated; III Drip | – |
| 507.6 | Humidity | 209–232 | I Induced + natural cycles (B1/B2/B3); II Aggravated | A physical phenomena 231 |
| 508.8 | Fungus | 233–252 | single procedure (variations in 2.2) | A decontamination 249; B fungus-inert materials 251 |
| 509.8 | Salt fog / corrosive environments | 253–272 | single procedure | – |
| 510.7 | Sand and dust | 273–292 | I Blowing dust; II Blowing sand | – |
| 511.7 | Explosive atmosphere | 293–304 | I Operation in explosive atmosphere; II Explosion containment | – |
| 512.6 | Immersion | 305–314 | I Immersion; II Fording | – |
| 513.8 | Acceleration | 315–342 | I Structural; II Operational; III Crash hazard; IV Strength | A test considerations 335 |
| 514.8 | Vibration | 343–532 | I General vibration; II Loose cargo transportation; III Large assembly transport; IV Assembled aircraft store captive carriage and free flight | A engineering info 383; B manufacture/maintenance 395; C transportation tailoring 397; D operational tailoring 429; E supplemental 455; F test schedule development 463 (appendices A–F 483–532) |
| 515.8 | Acoustic noise | 533–558 | I Diffuse field (Ia uniform intensity, Ib direct field); II Grazing incidence; III Cavity resonance | A initial test severity 549; B technical guidance 555 |
| 516.8 | Shock | 559–643 | I Functional shock; II Transportation shock; III Fragility; IV Transit drop; V Crash hazard; VI Bench handling; VII Pendulum impact; VIII Catapult launch/arrested landing (see 4.6.1.3 overview, PDF 587) | A measurement system 613; B additional time-history guidance 625; C statistics 636 |
| 517.3 | Pyroshock | 644–689 | I Near-field actual config; II Near-field simulated; III Mid-field mechanical device; IV Far-field mechanical device; V Far-field electrodynamic shaker | A time-history guidance 680 |
| 518.2 | Acidic atmosphere | 690–699 | single procedure | – |
| 519.8 | Gunfire shock | 700–757 | I Measured input/response under TWR; II SRS-generated pulse sequence under TWR; III Stochastic (Annex C) | A Proc I 724; B Proc II 736; C Proc III 744 |
| 520.5 | Combined environments (temp, humidity, vibration, altitude) | 758–801 | I Engineering development; II Flight or mission support; III Platform envelope | A supplemental tailoring 798 |
| 521.4 | Icing/freezing rain | 802–811 | Ice accretion | – |
| 522.2 | Ballistic shock | 812–833 | I BH&T; II LSBSS; III LWSM; IV Mechanical shock simulator; V MWSM; VI Drop table | – |
| 523.4 | Vibro-acoustic/temperature | 834–861 | single procedure | A test philosophy 854 |
| 524.1 | Freeze/thaw | 862–869 | I Diurnal cycling; II Fogging; III Rapid temperature change | – |
| 525.2 | Time waveform replication | 870–927 | I SESA replication of field-measured time trace | A SESA post-test analysis 894; B post-test processing 918 |
| 526.2 | Rail impact | 928–941 | single procedure | – |
| 527.2 | Multi-exciter test (MET) | 942–1018 | I MET time-domain (TWR, Annex C); II MET frequency-domain (SDM, Annex D) | A transducer placement 962; B system ID 966; C 973; D 979; E test schedule development 983 |
| 528.1 | Mechanical vibrations of shipboard equipment | 1019–1050 | I Type I environmental vibration; II Type II internally excited | A response prominences 1043; B notes/guidance 1047 |

**Topic routing hints (810H):** temperature extremes → 501.7/502.7, rapid change → 503.7, cycling with humidity → 507.6/520.5 · altitude/air transport → 500.6 · water: rain 506.6, immersion/fording 512.6, humidity 507.6, icing 521.4, freeze/thaw 524.1 · corrosion: salt fog 509.8, acidic 518.2, fluids 504.3, fungus 508.8 · dust/sand 510.7 · dynamics: vibration 514.8 (transport schedules Annex C, operational Annex D), shock 516.8, pyro 517.3, gunfire 519.8, ballistic 522.2, rail 526.2, acoustic 515.8, vibro-acoustic 523.4, TWR 525.2, multi-exciter 527.2, shipboard 528.1, acceleration 513.8 · explosive atmosphere 511.7.

---

## Module: MIL-STD-1472H

**Structure (navigation notes):** §4 general requirements; §5 detailed requirements in 20 topic areas. Quantitative criteria live mostly in TABLES and FIGURES, which the clause invokes. Read both. §6.2 (PDF 453–455) lists, as a. through qqq., the items the acquiring activity must specify, each linked to a clause. Check it in every compliance answer to flag values the customer still has to set. §1.3 (PDF 18): the standard should be tailored by the Government via contract, and applies to men and women unless a clause states otherwise. Definitions §3.2 PDF 33–38 (for example central 90 percent accommodation, multivariate accommodation).

**Page rule (indexed copy):** PDF = printed page + 17.

**Clause index (PDF pages).** Depth-2 clauses are listed for the areas a hardware design team uses most. Every other depth-2 and depth-3 heading, and all 50 tables and 102 figures, are in `references/mil-std-1472h/index.md`. Without it, search the extracted text for the clause number.

- **4 General requirements** (PDF 39–43): 4.2 design objectives 39; 4.4 off-the-shelf equipment 39; 4.5 human engineering design / 4.5.3 accommodation 39; 4.6 failure modes / fail-safe 41; 4.7 simplicity 41; 4.9 safety 41; 4.10 ruggedness 42; 4.11 CBRNE survivability 42; 4.12 EMP hardening 42; 4.13 automation 43; 4.14 functional use of color 43; 4.19 aircraft emergency escape 43; 4.20 human performance 43
- **5.1 Controls** (PDF 44): 5.1.1 General criteria 44; 5.1.2 Control/display integration 53; 5.1.3 Information system controls 61; 5.1.4 Mechanical controls 82; 5.1.5 Miniature controls 122; 5.1.6 Eye- and head-based controls 122
- **5.4 Labeling and marking** (PDF 162): 5.4.1 General 162; 5.4.2 Location 163; 5.4.3 Placement 164; 5.4.4 Orientation 164; 5.4.5 Visibility and legibility 165; 5.4.6 Wording and information 166; 5.4.7 Design of label characters 167; 5.4.8 Label mounting 169; 5.4.9 Pictorial symbols 170; 5.4.10 Equipment labeling 170
- **5.5 Environment** (PDF 172): 5.5.1 Environmental range 172; 5.5.2 General workplace considerations 172; 5.5.3 Workspace lighting 177; 5.5.4 Acoustical energy and noise 182; 5.5.5 Vibration and shock 185; 5.5.6 Sustained G 193
- **5.7 Warnings, hazards, and safety** (PDF 232): 5.7.1 General 232; 5.7.2 Display of warnings and hazards 233; 5.7.3 Visual alerting systems 234; 5.7.4 Auditory warnings and hazards 235; 5.7.5 General workspace hazards 236; 5.7.6 General equipment-related hazards 239; 5.7.7 Platforms 240; 5.7.8 Electrical hazards 241; 5.7.9 Mechanical hazards 248; 5.7.10 Explosion hazards 249; 5.7.11 Fluid hazards 250; 5.7.12 Toxic hazards 250; 5.7.13 Radiation hazards 252; 5.7.14 Laser hazards 252; 5.7.15 Fire 253; 5.7.16 Dust 254; 5.7.17 Mud and water 254; 5.7.18 Training systems 254; 5.7.19 Software safety 254; 5.7.20 Health hazards 255
- **5.9 Design for maintainability** (PDF 260): 5.9.1 General 260; 5.9.2 Mounting of items within units 263; 5.9.3 Mounting 263; 5.9.4 Unit design for efficient handling 265; 5.9.5 Adjustment controls 265; 5.9.6 Access and accessibility 266; 5.9.7 Access openings and covers 271; 5.9.8 Cover and case mounting 272; 5.9.9 Cases 273; 5.9.10 Covers 273; 5.9.11 Fasteners 274; 5.9.12 Lubrication 276; 5.9.13 Lines and cables 277; 5.9.14 Connectors 280; 5.9.15 Diagnostics and troubleshooting 282; 5.9.16 Failure indications and fuse requirements 282; 5.9.17 Test and service points 283; 5.9.18 Test equipment 284; 5.9.19 Tools 285; 5.9.20 Printed circuit boards 286; 5.9.21 Stored energy devices 286; 5.9.22 Hydraulic systems 287
- **5.20 Strength and handling** (PDF 432): 5.20.1 General 432; 5.20.2 Human strength and handling capacity 432; 5.20.3 Lifting limits 434; 5.20.4 Carrying limits 440; 5.20.5 Load assistance devices 441; 5.20.6 Push and pull forces 443; 5.20.7 Handles and grasp areas 449
- **Other areas (PDF start; sub-clauses in the reference index):** 5.2 Visual displays 123 · 5.3 Speech and audio systems 145 · 5.6 Ground vehicles 196 · 5.8 Anthropometric accommodation 256 · 5.10 Workspace and workstation design 288 · 5.11 Physical environment design 319 · 5.12 Virtual environments, remotely handled systems, automated systems, telepresence, teleoperations, and telemedicine 343 · 5.13 Individual, crew-served, ground and air weapons systems, and optics 358 · 5.14 Ship and industrial structure valves 371 · 5.15 Habitability 378 · 5.16 Cybersecurity 379 · 5.17 Information systems 382 · 5.18 Ship bridge design 412 · 5.19 Handheld and wearable PEDs 424
- **6.2 Acquisition requirements** (PDF 453–455): lettered list a.–qqq. of items the acquiring activity specifies, each with its clause

**Topic routing hints (1472H):** controls 5.1 (general criteria and Tables I–IV in 5.1.1; mechanical controls 5.1.4) · displays/legibility 5.2 · alarms and audio 5.3 + 5.7.4 · labels/markings 5.4 · noise, lighting, vibration exposure for people 5.5 · reach, clearance, accommodation 5.8 + 5.10 · maintenance access, fasteners, connectors, handles on units 5.9 · stairs/ladders/ramps 5.11.8 · hazards 5.7 (general equipment 5.7.6, electrical 5.7.8, mechanical 5.7.9) · lifting/carrying/push-pull/handles 5.20 · software UI 5.17 · handheld/wearable devices 5.19.

---

## Module: NATO AECTP series (STANAG 4370 / 4866 / 4867)

**Document family (all June 2025, NSO copies; printed page = PDF page in every AECTP):**

| STANAG | Covers | Indexed AECTP |
|---|---|---|
| 4370 Ed 8 — Environmental Testing | AECTP-100, AECTP-600 | AECTP-100 Ed F v1 (guidelines, tailoring, LCEP; read first); AECTP-600 Ed C v1 (ten-step method for life extension or role change) |
| 4866 Ed 1 — Climatic Environmental Conditions and Test Methods | AECTP-230, AECTP-300 | AECTP-230 Ed B v1 (climatic conditions data); AECTP-300 Ed E v1 (climatic tests 300–319) |
| 4867 Ed 1 — Mechanical Environmental Conditions and Test Methods | AECTP-240, AECTP-400 | AECTP-240 Ed B v1 (mechanical conditions, test schedule derivation); AECTP-400 Ed E v1 (mechanical tests 400–424) |
| 4868 — Electrical and electromagnetic | AECTP-250, AECTP-500 | not uploaded |

The STANAG covers record national agreement and ratification. The technical content is in the AECTPs, so cite the AECTP and edition, plus the STANAG when the program calls it up. AECTP-200 is cancelled; its content moved into AECTP-100, 230, 240 and 250. In Edition E, AECTP-400 sits under STANAG 4867. It used to be under STANAG 4370.

**How to use the family:** AECTP-100 (tailoring, LCEP) → conditions from **230** (climatic) or **240** (mechanical) → tests from **300** or **400** → **600** for life extension or role change. In each test method, the chapter "Information to be provided in the test instruction" (compulsory and if-required items) is the "what the customer must specify" list. "Evaluation of the test results" is the pass/fail basis, read with the materiel specification. Chapter numbers vary by method, so go by title. Severity guidance sits in a separate "Severities" chapter in most 400-series methods. Many 300-series methods have none, so look in Test guidance (for example "choice of test severities/parameters").

**AECTP-100 key pages:** scope, instrumentation 1.4 (20), interruption 1.5 (21) · tailoring process Ch 3 (25) · documentation Ch 4 (27): LCEP 4.3 (27), design criteria 4.4 (28), test specification 4.5 (28), test instruction 4.6 (29), test report 4.7 (29) · generic usage profiles Ch 5 (31) and Annex C (55) · sequential test programme Ch 6 (33) and Annex D (71) · use of AECTP-100 through 600 Ch 7 (35) · service life analysis Annex B (45) · glossary Annex E (99).

**AECTP-600 key pages:** the ten steps §5 (27–33), steps 1–4 LCEP comparison (27–28), steps 5–7 critical cases and treatments (29–30) · Annex A worked demonstration (35) · Annex B conditions vs LCEP descriptions (42) · Leaflets 601 reverse engineering (51), 602 (67), 603 (73), 604 (80), 605 LCEP information requirements (93), 606 probabilistic analyses (100), 607 role/deployment changes (111).

**AECTP-230 leaflets (PDF ranges):** 231/1 General 13–30 · 232/1 Transportation 31–50 · 233/1 Handling and storage 51–61 · 234/1 Man-mounted and portable 62–74 · 235/1 Deployment or installation on or in vehicles 75–88 · 236/237/1 Deployment on aircraft 89–108 · 238/1 Deployment on ships 109–116 · 239/1 Weapons 117–134 · 2310/1 Validation of test severities 135–152 · 2311 Worldwide extreme climatic and environmental conditions for defining design/test criteria 153–162 · 2311/1 Climatic categories and their geographical location 163–172 · 2311/2 World-wide ambient air temperature and humidity conditions and levels of direct solar radiation 173–200 · 2311/3 Additional climatic environmental factors 201–221

**AECTP-240 parts/chapters (PDF ranges):** Part 1 Ch 1 General 21–26 · Part 2 Ch 1 Road transportation up to forward base 27–44 · Part 2 Ch 2 Rail transportation up to forward base 45–54 · Part 2 Ch 3 Air transportation up to forward base 55–72 · Part 2 Ch 4 Sea transportation up to forward base 73–80 · Part 2 Ch 5 Transportation beyond forward base 81–92 · Part 3 Ch 1 Handling 93–100 · Part 3 Ch 2 Storage 101–106 · Part 4 Ch 1 Man mounted and portable 107–114 · Part 5 Ch 1 Deployment on tracked vehicles 115–124 · Part 5 Ch 2 Deployment on wheeled vehicles 125–138 · Part 6 Ch 1 Deployment on jet aircraft 139–152 · Part 6 Ch 2 External carriage on jet aircraft 153–172 · Part 6 Ch 3 Deployment on propeller aircraft 173–194 · Part 7 Ch 1 Deployment on rotary wing aircraft 195–210 · Part 8 Ch 1 Deployment on surface ships 211–222 · Part 8 Ch 2 Deployment on submarines 223–232 · Part 9 Ch 1 Air and surface weapons 233–248 · Part 9 Ch 2 Underwater weapons 249–262 · Part 10 Ch 1 Data measurement and verification 263–296 · Part 10 Ch 2 Development of laboratory vibration test schedules 297–442 · Part 10 Ch 3 Development of laboratory shock test schedules 443–496 · Part 10 Ch 4 Factoring 497–504 · Part 11 Ch 1 Test apparatus, jigs, fixtures and test control 505–540

**AECTP-300 climatic test methods** (chapter start pages, PDF):

| Method | Title | PDF pp. | Guidance | Severities | Info for test instruction | Conditions & procedures | Evaluation | Procedures |
|---|---|---|---|---|---|---|---|---|
| 300 | General guidance and requirements | 15–62 | 27 (Ch 4 general conditions; Ch 8 test programme 53) | – (tolerances Ch 3, 24) | 42 | 34 (Ch 5 test considerations) | 57 | – |
| 301 | Low pressure | 63–81 | 67 | – | 72 | 74 | 78 | – |
| 302 | High temperature | 82–115 | 86 | 91 | 97 | 101 | 110 | I High Temperature Storage or Transport; II High Temperature Operation; III High Temperature Tactical Standby to Operational |
| 303 | Low temperature | 116–137 | 121 | – | 126 | 128 | 133 | – |
| 304 | Thermal shock | 138–157 | 143 | – | 147 | 149 | 153 | – |
| 305 | Solar radiation | 158–217 | 163 | 168 | 174 | 179 | 192 | I Heating Effects; II Actinic Effects |
| 306 | Humid heat | 218–241 | 222 | – | 230 | 232 | 236 | – |
| 307 | Immersion | 242–260 | 246 | – | 250 | 252 | 257 | – |
| 308 | Mould growth | 261–291 | 267 | – | 272 | 274 | 285 | – |
| 309 | Salt fog | 292–310 | 296 | – | 300 | 302 | 307 | – |
| 310 | Rain/watertightness | 311–350 | 317 | – | 323 | 325 | 331 | – |
| 311 | Icing | 351–369 | 355 | – | 360 | 362 | 366 | – |
| 312 | Reserved | 370–371 | – | – | – | – | – | – |
| 313 | Sand and dust | 372–406 | 377 | 381 | 388 | 392 | 403 | I Blowing Dust; II Blowing Sand |
| 314 | Contamination by fluids | 407–429 | 411 | – | 417 | 419 | 423 | – |
| 315 | Freeze/thaw | 430–448 | 434 | – | 438 | 440 | 445 | – |
| 316 | Explosive atmosphere | 449–470 | 454 | – | 459 | 461 | 467 | I Explosive atmosphere; II Explosion containment |
| 317 | Temperature/humidity/altitude | 471–541 | 477 | 481 | 501 | 505 | 533 | I Engineering Development; II Mission Support; III Platform Envelope |
| 318 | Reserved (now in 317) | 542–543 | – | – | – | – | – | – |
| 319 | Acidic atmosphere | 544–561 | 548 | – | 552 | 554 | 559 | – |

**AECTP-400 mechanical test methods** (chapter start pages, PDF):

| Method | Title | PDF pp. | Guidance | Severities | Info for test instruction | Conditions & procedures | Evaluation | Procedures |
|---|---|---|---|---|---|---|---|---|
| 400 | Mechanical environmental tests (general) | 17–42 | 21 | – | 25 (Ch 3 test information) | 31 | 39 | – |
| 401 | Vibration | 43–144 | 49 | 55 | 57 | 59 | 71 | – |
| 402 | Acoustic noise | 145–174 | 149 | 153 | 155 | 157 | 163 | I Diffuse Field Acoustic Noise; II Grazing Incidence Acoustic Noise; III Cavity Resonance Acoustic Noise |
| 403 | Shock testing | 175–294 | 183 | 193 | 205 | 207 | 249 | I Functional; II Transportation; III Fragility; IV Transit drop; V Crash hazard; VI Bench handling; VII Pendulum impact; VIII Catapult launch/arrested landing |
| 404 | Constant acceleration | 295–315 | 299 | 303 | 305 | 307 | 311 | I Centrifuge; II Trolley (Sled) |
| 405 | Gunfire | 316–396 | 325 | 333 | 335 | 337 | 351 | I Measured input/response under TWR (Annex A); II SRS-generated pulse sequence under TWR (Annex B) |
| 406 | Loose cargo | 397–426 | 401 | 403 | 405 | 407 | 411 | I Loose Cargo Test; II Packaging Test (AEPP-3) |
| 408 | Large assembly transport | 427–444 | 431 | 433 | 435 | 437 | 439 | – |
| 409 | Materiel lifting (superseded by 424) | 445–446 | – | – | – | – | – | – |
| 410 | Materiel stacking (superseded by 424) | 447–448 | – | – | – | – | – | – |
| 411 | Materiel bending (superseded by 424) | 449–450 | – | – | – | – | – | – |
| 412 | Materiel racking (superseded by 424) | 451–452 | – | – | – | – | – | – |
| 413 | Acoustic noise combined with temperature and vibration | 453–482 | 457 | 461 | 463 | 465 | 469 | – |
| 414 | Handling (superseded by 403) | 483–484 | – | – | – | – | – | – |
| 415 | Pyroshock | 485–534 | 489 | 499 | 503 | 505 | 517 | I Near-Field with Actual Configuration; II Near-Field with Simulated Configuration; III Far-Field with Mechanical Test Device; IV Far-Field with Electrodynamic Exciter |
| 416 | Rail impact | 535–550 | 539 | 541 | 543 | 545 | 547 | I US cushioned coupler car; II European railway; III Laboratory simulation |
| 417 | SRS shock (superseded by 403) | 551–552 | – | – | – | – | – | – |
| 418 | Motion platform | 553–568 | 557 | 559 | 561 | 563 | 565 | – |
| 419 | UNDEX | 569–646 | 583 | – | 591 | 593 | 595 | – |
| 420 | Buffet vibration | 647–682 | 651 | 657 | 659 | 661 | 663 | – |
| 421 | Multi-exciter vibration and shock testing | 683–752 | 695 | 699 | 701 | 703 | 715 | I Time-domain reference criteria; II Frequency-domain reference criteria |
| 422 | Ballistic shock | 753–777 | 753 | 759 | 761 | 763 | 771 | see 5.6 Test procedures, 766 |
| 423 | Time waveform replication | 778–864 | 793 | 795 | 797 | 799 | 813 | – |
| 424 | Storage and transit | 865–887 | 869 | 871 | 873 | 875 | 879 | I Lifting; II Tiedown; III Stacking and side/end loading; IV Bending; V Racking |

**Cross-reference to 810H (interpretation: equivalent topics, not equivalent requirements):** low pressure 301↔500.6 · high/low temperature 302/303↔501.7/502.7 · thermal shock 304↔503.7 · solar 305↔505.7 · humid heat 306↔507.6 · immersion 307↔512.6 · mould 308↔508.8 · salt fog 309↔509.8 · rain 310↔506.6 · icing 311↔521.4 · sand/dust 313↔510.7 · fluids 314↔504.3 · freeze/thaw 315↔524.1 · explosive atmosphere 316↔511.7 · temp/humidity/altitude 317↔520.5 · acidic 319↔518.2 · vibration 401↔514.8 · acoustic 402↔515.8 · shock 403↔516.8 · acceleration 404↔513.8 · gunfire 405↔519.8 · loose cargo 406↔514.8 Proc II · large assembly 408↔514.8 Proc III · vibro-acoustic/temperature 413↔523.4 · pyroshock 415↔517.3 · rail impact 416↔526.2 · multi-exciter 421↔527.2 · ballistic shock 422↔522.2 · TWR 423↔525.2. When a program cites both, compare the actual clauses and severities. Never assume they match.

---

## Module: MIL-STD-461H

**Structure (navigation notes):** §4.2 interface requirements; §4.3 verification requirements (PDF 22: tolerances, shielded enclosure, ground plane, LISNs, EUT configuration and cabling, bandwidths and scan rates, Tables I–III). §5.2 (PDF 39) and **Table IV** (PDF 40, which requirements exist) plus **Table V** (PDF 41, which apply per installation: surface ship, submarine, aircraft, space, ground, etc.) decide the test list. Start every "which EMI tests" answer there. Each test §5.x has *applicability*, *limits* and *test procedure*. **The limit figure for the platform is the pass/fail criterion.** §6.2 acquisition requirements and §6.4 tailoring guidance (PDF 178) list what the procuring activity specifies. **Appendix A** (PDF 180) is the application guide: A.5.x mirrors 5.x with rationale and tailoring. It is guidance, not requirements.

**Page rule (indexed copy):** PDF = printed page + 14. Full index: `references/mil-std-461h/index.md`.

**Test index (PDF start page):**

| Test | Subject | PDF | Test | Subject | PDF |
|---|---|---|---|---|---|
| CE101 | Conducted emissions, audio freq currents, power leads | 42 | CS116 | Damped sinusoidal transients, cables and power leads | 96 |
| CE102 | Conducted emissions, RF potential, power leads | 50 | CS117 | Lightning induced transients | 103 |
| CE106 | Conducted emissions, antenna port | 56 | CS118 | Personnel borne ESD | 116 |
| CS101 | Conducted susceptibility, power leads | 64 | RE101 | Radiated emissions, magnetic field | 123 |
| CS103 | Antenna port, intermodulation | 73 | RE102 | Radiated emissions, electric field (ground limit Fig RE102-4, PDF 136) | 129 |
| CS104 | Antenna port, rejection of undesired signals | 74 | RE103 | Antenna spurious and harmonic outputs | 141 |
| CS105 | Antenna port, cross modulation | 75 | RS101 | Radiated susceptibility, magnetic field | 147 |
| CS109 | Structure current | 76 | RS103 | Radiated susceptibility, electric field (limits Table XI, PDF 165) | 158 |
| CS114 | Bulk cable injection | 80 | RS105 | Transient electromagnetic field | 172 |
| CS115 | Bulk cable injection, impulse | 90 | | | |

**Test planning (461H):** for each test give applicability from Table V (cite PDF 41 and the platform row), the limit figure or table for that platform, and the §4.3 setup conditions. Open inputs: installation/platform, power type, antenna ports, Table V "L" (limited) and "S" (procuring activity specifies) entries, and every §6.2 item. Check Appendix A for the tailoring rationale before suggesting relief.

**Topic routing hints (461H):** enclosure shielding, seams, gaskets, apertures → RE102/RS103 · cable shielding and filtering → CE102/CS114/CS116 · power quality → CE101/CS101 · lightning → CS117 · ESD → CS118 · magnetic fields near sensors → RE101/RS101 · EMP → RS105.

---

## Module: MIL-STD-889D

**Structure (navigation notes):** Standard Practice. Rev D judges compatibility by the **corrosion rate of the anodic member** in artificial seawater, not by potential difference alone. §5 detailed requirements (PDF 10–13): 5.1 compatibility; 5.2 minimizing corrosion; 5.3 galvanic series; 5.4 protection of incompatible materials (PDF 11); **5.5 anode-to-cathode area ratio** (PDF 11); 5.6 additive manufacturing, 5.7 conductive-component materials, 5.8 seawater, 5.9 non-metallics, 5.10 magnesium (all PDF 12); 5.11 joining methods (PDF 13). §6.2 acquisition requirements (PDF 14).

**Page rule (indexed copy):** PDF = printed page + 6. Full index: `references/mil-std-889d/index.md`.

**Key pages (PDF):** Table I bare-metal couples 16 · Table II treated couples 17 · Table III bare vs treated 18 (all at 1:1 A/C, immersed) · Table IV galvanic series 19 · Appendix A surface protective treatments by material 21 · Appendix B polarization test method for new materials 30 · Appendix C principles 39, accelerating factors Tables C-I–C-III 47–49, A/C ratio calculation C.2.13.

**Using it:** for a joint, identify both materials and their finishes, read the matching Table I–III cell, then adjust for area ratio (§5.5 and C.2.13) and exposure (Tables C-I–C-III). State that the tables assume immersion at 1:1, so a sheltered or larger-cathode joint needs the Appendix C factors. Pairs with 810H Method 509.8 (salt fog / corrosive environments) and AECTP-300 Method 309 for verification.

---

## Module: MIL-STD-1474E

**Structure (navigation notes):** §4 general requirements for all systems (PDF 13): total and component noise 4.1, hazard and signage 4.2, speech communication 4.3 (Table I, PDF 17), steady-state 4.6.1 (PDF 18) and impulsive 4.6.2 (PDF 19), instrumentation and microphone placement 4.7 (Table II, PDF 24), calibration, data and corrections 4.8–4.9 (Table III, PDF 29), ground-equipment test conditions 4.10 and testing 4.11. §5.1: the detailed limits are in the appendices the program invokes. §6.2 acquisition requirements (PDF 31).

**Page rule (indexed copy):** PDF = printed page + 6. Full index: `references/mil-std-1474e/index.md`.

**Appendices (PDF start):** A steady-state noise, personnel-occupied areas 35 · B impulsive noise (AHAAH/ARU, LIAeq100ms) 41 · C aural non-detectability 61 · D aircraft 75 · E shipboard equipment 93 · F shipboard compartments 109. Each opens with its own contents list and ends with "Details specified by the procuring activity" (x.6.2): use that as the customer-must-specify list.

**Using it:** 1474E is a design criteria standard, but unlike 1472H it carries measurement conditions (§4.7–4.11), so a compliance answer cites the appendix limit and the measurement setup used. Pair with 1472H §5.5.4 (PDF 182) for acoustic design criteria and 5.3 for speech intelligibility.
