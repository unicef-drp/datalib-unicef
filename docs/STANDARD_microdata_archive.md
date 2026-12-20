# The UNICEF Microdata Archive: Standard for promoted vintages

[← datalib README](../README.md) · [Documentation hub](README.md) · [Governance](GOVERNANCE_microdata_deposit.md) · [Deposit quickstart](DEPOSIT_QUICKSTART.md)

*Draft v0.5 · 18 Dec 2026 · owner: the Chief Statistician · for the Microdata Core Group, then the Standards Board*

The [governance proposal](GOVERNANCE_microdata_deposit.md) says who decides. This Standard says what a vintage must look like when it is promoted out of staging into the archive's canonical trees, and how it is kept afterwards. It is written as numbered rules so that the review gate can cite them: "fails N2" is a finding a depositor can act on.

## Contents

- [Status of this draft](#status-of-this-draft)
- [Scope](#scope)
- [Terms](#terms)
- [N. Naming](#n-naming)
- [C. Contents](#c-contents)
- [D. Documentation](#d-documentation)
- [I. Integrity](#i-integrity)
- [A. Access and holds](#a-access-and-holds)
- [R. Change and retirement](#r-change-and-retirement)
- [The review gate, rule by rule](#the-review-gate-rule-by-rule)
- [Register](#register)
- [Annex: renames made in the pilot](#annex-renames-made-in-the-pilot)

## Status of this draft

**Nothing in this Standard has been ratified.** Each rule carries one of four labels, which say where it comes from:

| Label | Meaning |
|---|---|
| **In force** | part of contract v1 ([`config/grammar.md`](../config/grammar.md)) or of the [README's file-naming rules](../README.md#file-naming-inside-the-folders) on this repository's development branch, which the tools implement today |
| **Proposed (governance draft)** | taken from the [governance proposal](GOVERNANCE_microdata_deposit.md), which is itself a draft for discussion |
| **Proposed (branch)** | written in the `datalib create` folder-plan work, which is not yet merged into the development branch |
| **Proposed (new)** | new in this Standard |

A rule becomes **Ratified** when the Standards Board adopts it. The [Register](#register) records that date, and whether a pilot library followed the rule.

Every rule has the same shape: the rule, then **Why**, then **Check**, which says how the gate verifies it.

The convention these rules build on is the IHSN-aligned folder convention specified in 2014 in Annex 1, "Datalib Files Organization", of the ECAPOV Harmonization Guideline (Cancho and Azevedo, 21 March 2014). Where a rule restates that text, it says so.

## Scope

**Covered:**
- every master and adaptation vintage promoted into the canonical trees after this Standard is ratified;
- the promotion itself;
- what happens afterwards to the vintage and to the staging copy it came from (R2).

**Not covered:**
- **What sits in staging.** A team's existing holdings land in staging exactly as they are ([stock vs flow](GOVERNANCE_microdata_deposit.md#stock-vs-flow--the-differentiated-approach)), and these rules do not apply to them until they are promoted, apart from A3 (no identifying data enters staging) and A4 (a held deposit stays there).
- **Aggregates.** Indicator outputs live in DW-Production's own store, under its own process.
- **Topology.** Whether the canonical trees are one root or one per domain is open decision 1 of the governance proposal. The rules work under either answer.

**Vintages already in the canonical trees,** and any promoted before ratification, are not held to this Standard until they are next changed. The Data Steward keeps a list of those that do not conform.
- **Before ratification,** a vintage on the list may be corrected where it stands, including by a rename. Each correction is logged: a rename under N7, any other change in the readme's Changes field (D1, field 13).
- **After ratification,** a vintage is not renamed and its data are not changed (N5, I4). A correction is promoted as a new vintage, and the list records which one conforms. An analysis that cites the old vintage keeps it.
  - When the code and year stay the same, the correction is the next version, and a load that omits the version gets it.
  - When N1, N2, N3 or N4 changes the code or the year, the correction is a new survey folder. The old vintage stays loadable under its old name, its readme points to the new folder, and the correction is logged under N7.

## Terms

| Term | Meaning here |
|---|---|
| **Survey** | one data collection: one country, one round of one programme. A producer's pooled file of several rounds is filed as a survey of its own (N4). |
| **Release** | one set of files a producer published for a survey |
| **Vintage** | one folder holding one release (a master) or one harmonisation of a master (an adaptation) |
| **Master** | `CCC_YYYY_SSSS_vMM_M`: a release as received |
| **Adaptation** | `CCC_YYYY_SSSS_vMM_M_vAA_A_HHHH`: version `vAA` of a harmonisation of master `vMM`, for collection `HHHH` |
| **Token** | one part of a folder name, between underscores: `CCC`, `YYYY`, `SSSS` and so on |
| **Collection** | the code of a harmonisation (`HLT`, `IPUMS`, …), registered in [`config/collections.yml`](../config/collections.yml) |
| **Module** | one data file's part of a survey (household, women, children …), named by a short lowercase code |
| **Module list** | the legal module codes for a collection in `config/collections.yml`, or, on the folder-plan branch, the list for MICS-shaped surveys in the README |
| **MICS-shaped survey** | a survey whose data come in the MICS module files (households, household members, women, children …), so that the MICS module list applies |
| **Format folders** | `Data/Stata/`, `Data/SPSS/`, `Data/R/` and `Data/Other/`: the data in the forms people load, as opposed to `Data/Original/` |
| **Exact-suffix matching** | how the loaders find a survey: the requested code must equal the whole of the folder's third token, so `SAP` does not find `SAP-POOLED` |
| **Canonical trees** | the archive's IHSN-structured folders, where promoted vintages live |
| **Staging** | the area where teams deposit their holdings as they are, before review |
| **Promotion** | the Data Steward's move of a vintage from staging into the canonical trees, once it has passed the review gate |
| **DDI** | the Data Documentation Initiative's XML format for describing a survey and its variables |
| **Checksum** | a SHA-256 hash of a file's bytes: if one byte changes, the checksum changes |
| **Sidecar** | a small file beside a data file that records its checksum and where it came from |
| **Manifest** | the list of every file's path, size and checksum, kept under version control away from the storage that holds the archive |
| **Deposit log** | the Data Steward's record of each promotion: who, what, when, from where |
| **Rename log** | the archive's record of vintages promoted under a name different from the one they arrived with (N7) |
| **Holding area** | a folder outside the archive where files that leave it are kept, with their checksums |

## N. Naming

**N1. Folder names follow the contract grammar.** *In force* ([grammar](../config/grammar.md#folder-name-grammar); [README](../README.md#file-naming-inside-the-folders)).
- Country folder `CCC`; survey folder `CCC_YYYY_SSSS`; master `CCC_YYYY_SSSS_vMM_M`; adaptation `CCC_YYYY_SSSS_vMM_M_vAA_A_HHHH`.
- The token count is fixed at 3, 5 and 8.
- A sub-national entity goes in token 3 after a hyphen (`BEL_2016_PIRLS-BFL`), never in token 1. Token 1 is a real ISO3 code; the README also allows `WLD` and regional codes.
- **Why:** the folder name is the survey's identity, and the tools parse it by position.
- **Check:**
  - the name splits on `_` into 3, 5 or 8 tokens;
  - token 1 is an ISO3, `WLD` or a regional code;
  - token 2 is four digits;
  - tokens 1 and 3 are uppercase;
  - version tokens are `v` and two digits, and the markers are `M` and `A`;
  - the survey folder's name is the vintage's first three tokens, and the country folder's name is its first token;
  - *Proposed (new):* an adaptation's collection is registered in `config/collections.yml`. The loaders accept unregistered collections today.

**N2. The year is the year data collection started.** A survey fielded from October 2010 to March 2011 is `CCC_2010_SSSS`, whatever year appears on its report or in its producer's short name. The one exception is a pooled release (N4). *Proposed (branch).* This restates the 2014 source text: "YYYY = survey year (4 digits); we use the year when data collection started".
- **Why:** a survey fielded over two years otherwise gets whichever year the person naming the folder chose, and two copies of one survey then look like two surveys.
- **Check:** the year token is the first fieldwork year that the readme gives, with its source (D1, field 3).

**N3. The survey code is the survey's own acronym.** *Proposed (new),* building on the 2014 source text ("SSSS = survey acronym (e.g., MICS, DHS, LSMS, CWIQ, HBS, etc) (capitalized)").
- Take it from the report's title page or the producer's catalogue. It is not the agency's name.
- A standard round of a multi-country programme takes the programme's code (`MICS`, `DHS`, `MSNA`), whatever its report is titled. A survey run with a programme's support, but not as a standard round, does not: a survey run with DHS Program support but not as a standard DHS is not `DHS`.
- When a survey carries two names, use the acronym of the main report's main title, not of its subtitle or a name in brackets, and record the other in the readme. The 2013-14 Afghanistan survey's main report is the Afghanistan Living Conditions Survey, while its questionnaires still say NRVA: it is `ALCS`. The 2011-12 report's main title is the National Risk and Vulnerability Assessment: it stays `NRVA`.
- Use uppercase letters and digits only, and drop other characters: `IE&LFS` becomes `IELFS`. The hyphen is reserved for the extensions in N1 and N4.
- **Why:** one code per programme finds its rounds across countries and years. An agency runs many surveys, so its name identifies none of them, and another programme's code suggests a design and file structure the survey does not have.
- **Check:** the readme names the source of the acronym (D1, field 4).

**N4. A pooled release is a survey of its own,** coded `<SSSS>-POOLED` and filed under the year of its last wave. A file pooling waves 2006 to 2015 is `CCC_2015_SSSS-POOLED`; the readme lists the waves. *Proposed (new).*
- **Why:**
  - Each cumulative release is a different file. Under the single-wave code it would collide with that year's own release.
  - Survey matching is exact-suffix, so a request for `SSSS` never returns the pooled file.
- **Note:** loaders add a `year` column from the folder name when the data have none (grammar, shared semantics, rule 4). So a pooled file should carry its own year or wave variable, or every row will be stamped with the last wave's year.
- **Check:** the code ends in `-POOLED`, the year is the last wave's, the readme lists the waves, and the data carry a year or wave variable.

**N5. Versions are numbered in order and never reused.** *Proposed (branch),* extended: the branch counts versions within one survey folder, and counting across trees is new.
- A new release of the same survey is the next master version (`v02_M`). A new harmonisation of the same master for the same collection is the next adaptation version.
- "Next" counts every vintage of that survey in every canonical tree.
- Earlier versions stay, unless one is withdrawn under R1.
- **Why:** an analysis cites a vintage, and the citation has to keep pointing at the same bytes.
- **Check:** no existing vintage folder is renamed or removed at promotion (before ratification, see the Scope), and the new number is one above the highest number in use.

**N6. File names inside a vintage.**
- **`Data/Original/`** holds the release exactly as received, under the producer's file names. *In force* (README: "Raw microdata exactly as received").
- **When the survey's programme has a module list,** the files in `Data/Stata/` and `Data/R/` are named `<vintage-folder>_<module>.<ext>`. *In force.* The folder-plan branch adds `Data/SPSS/` to these. The stem is the vintage folder name verbatim, and the module is lowercase, from the module list. *Proposed (branch):* a producer's file that carries several modules joins them with a hyphen (`_hl-wm`), and `all` is reserved for a file that carries every module.
- **When it has none,** as for most programmes outside the registered collections and MICS-shaped surveys, the format folders may hold copies of the producer's files under the producer's names. The release itself is still in `Data/Original/`. *Proposed (new),* relaxing the rule in force, which names every file in `Data/Stata/` and `Data/R/` `<vintage-folder>_<module>`.
  - The readme gives the `datalib` call that loads such a file by name, with `filename()`.
  - Today, `filename()` in Stata and R reads only from `Data/Stata/`, and Python has no such option. A file in another format folder has no load call yet, and the readme says so.
- **Documents and programs** take descriptive names. *In force* (README: "e.g. `CCC_YYYY_SSSS_questionnaire.pdf`"). A producer's document may keep its own name when that name is already descriptive.
- **Why:** the loaders find a module by its file name, and the producer's names are the record of what was received. Renaming files for which no module list exists would invent module codes.
- **Check:**
  - `Data/Original/` holds the release;
  - with a module list, every file in `Data/Stata/` and `Data/R/` (and `Data/SPSS/` on the folder-plan branch) matches `<vintage-folder>_<module>.<ext>` with a listed module;
  - without one, the readme's load call names a file in `Data/Stata/` that exists, or the readme says that no load call exists yet.

**N7. A rename is recorded.** When a vintage is promoted under a name different from the folder it arrived in, three records are written. *Proposed (new).*
- The rename log gets the old name, the new name, the rule applied and the date.
- The vintage readme gets the old name (D1, field 4).
- Each file's provenance gets the old path (I1).
- **Why:** people and scripts know a survey by its old name. Promotion creates new paths, so a script that reads the old path stops working once the staging copy is retired (R2). The log is how it gets repointed.
- **Check:** the rename log has an entry for every promoted vintage whose staging folder had a different name, for every vintage renamed before ratification, and for every correction promoted after ratification under a new code or year (Scope).

## C. Contents

**C1. A vintage has a fixed set of subfolders.** *Proposed (branch).*
- A vintage, master or adaptation, has `Data/{Original,Stata,SPSS,R,Other}`, `Doc/{Questionnaires,Reports,Technical}` and `Programs/`.
- Every subfolder is created even when it is empty.
- On the folder-plan branch, the Stata `datalib create` builds this tree for both kinds under its default plan. With its `placeholder` option, it puts a placeholder file (`.datalib-keep`) in each folder, so that an empty folder survives a copy. Its `ihsn2014` plan gives an adaptation `Data/Harmonized` and a bare `Doc/`, which the branch attributes to the 2014 text. The R and Python versions, and the development branch today, build `Data/{Original,Stata,R,Other}` with a flat `Doc/`.
- **Why:** an empty `Doc/Technical/` says "we looked, there is none", which is information.
- **Check:**
  - all the subfolders exist;
  - nothing else sits directly under `Data/` or `Doc/`. As the 2014 text allows, subfolders may be made inside `Data/Original/` (for a release received in several formats), inside the three `Doc/` folders, and inside `Programs/`;
  - the only files at the vintage root are the readme (D1, which takes the place of the branch's `Readme_<vintage>.txt`), the DDI copy (D2), the release's Nesstar and RDF files where it has them (named for the vintage, as the folder-plan branch places them), and a `datalib.yaml` catalogue record where one is written. This repository's tools do not read `datalib.yaml`; the generic datalib package does;
  - sidecars (I1) and placeholders may sit beside any file or in any folder.

**C2. A master holds the release as received.**
- Files in `Data/Original/` are never modified. *In force* (README: "the untouched source of truth").
- A conversion of a whole file that changes only its format (the same variables, values and labels) may sit in the master's format folders, and the readme says how it was made. The 2014 text stores a Stata copy in every master this way. *Proposed (new).*
- Nothing in a master is recoded, subset or harmonised.
- Files merged by UNICEF are not stored in a master; a file the producer itself released merged is part of the release. *Proposed (new),* hardening the branch's "Prefer not to store merged files in a master vintage folder".
- **Why:** a master is the reference that every adaptation and every analysis traces back to.
- **Check:**
  - the checksums of `Data/Original/` match the ones recorded at promotion (I1), and the producer's own checksums where it publishes them;
  - every conversion is described in the readme.

**C3. Work derived from a release goes into an adaptation, or stays out.** *Proposed (new).*
- Extracts, recodes, indicator outputs and a team's own scripts belong in an adaptation with its collection code, or stay in staging.
- `Programs/` in a master holds only the producer's programs. The README's "data-preparation scripts" does not say whose; this rule settles it.
- **Why:** mixing a team's work into a master makes it impossible to tell what the producer published.
- **Check:** every file in the master can be traced to the producer's release, or is a conversion under C2.

**C4. An archive goes in as received, and its contents beside it.** *Proposed (new).*
- A zip goes into `Data/Original/` unchanged.
- Its data files are also extracted into the format folders, then named under N6 and, where needed, converted under C2.
- The readme names any archive nested inside it, and says why if a member was not extracted.
- **Why:** the zip is the release, and the extracted files are what people use.
- **Check:** every data member of the zip, including those of a nested archive, has been extracted, or the readme says why not. Where N6 renamed a member or C2 converted it, the readme's Contents field (D1, field 12) says which file it became.

**C5. What is left out is listed.** *Proposed (new).*
- Every file in staging that belongs to this survey and is not promoted is listed in the readme, with the reason and where a copy is kept.
- A byte-identical duplicate is promoted once, and the readme says so.
- If that copy is later retired (R2), the readme is updated to point to the holding area (I4).
- **Why:** a file left out without a trace looks lost to the next person.
- **Check:** every staging file that belongs to the survey is either in the vintage or in the readme's list.

**C6. An adaptation that comes with programs has them re-run before it is promoted.** *Proposed (governance draft)*, gate check 3: "a non-author can re-run the preparation script from staging".
- An adaptation UNICEF makes carries the programs that made it, in `Programs/`. *Proposed (new).*
- Any adaptation whose programs are in `Programs/` has them re-run from the deposit by someone other than the person who last ran them, and the re-run gives the same data files. That covers UNICEF's own programs, and an outside harmoniser's programs that UNICEF ran to build the files, such as IPUMS's syntax. The gate records who did it, when and the result.
- An adaptation received as data only is promoted with its documentation, and its readme says that no programs came with it. *Proposed (new).*
- **Why:** an adaptation is only as trustworthy as the code that made it, and only a re-run shows that the code is complete.
- **Check:** for an adaptation with programs, the deposit log has a re-run record by someone other than the person who last ran them, and the re-run's data files match those deposited. They are compared by checksum, or, for a format that writes the time into each file (Stata's `.dta` does), by comparing the data themselves. For one received as data only, the readme says so.

## D. Documentation

**D1. Every vintage has a readme at its root,** `README.md`, with these fields in this order. *Proposed (new).*

1. **What it is:** the survey and the release, in one sentence.
2. **Producer:** as the report's title page names it.
3. **Fieldwork:** the dates and their source (N2), or the waves of a pooled file (N4).
4. **Name:** the source of the acronym (N3). For a renamed vintage, also the name it arrived under and the rule that changed it (N7).
5. **What it is not:** for example, "not recoded", "only two modules", "the draft report".
6. **How to load:** the `datalib` call that loads it, with `filename()` where N6 requires it, or a note that no load call exists yet (N6).
7. **Provenance:** who deposited it, from where, and when the files were copied.
8. **What was left out** (C5).
9. **Checksums:** where each file's checksum is recorded (I1).
10. **Terms of use** (D3).
11. **Known limits.**
12. **Contents:** file counts by subfolder, any conversions (C2), and which file each renamed or converted archive member became (C4).
13. **Changes:** each later change to the vintage, dated (I4).

- **Why:** the readme is the only thing a future reader is sure to find. The conversation that produced the deposit is gone.
- **Check:** all thirteen fields are present. A field that does not apply says so; it is not left out.

**D2. A DDI codebook that comes with the release goes at the vintage root,** named for the vintage: `<vintage-folder>.xml`. *Proposed (branch).*
- **Why:** the DDI is the machine-readable description that a catalogue will read.
- **Check:** if the release as received includes a DDI file, a copy is at the vintage root under that name.

**D3. Terms of use are quoted, not summarised.** The readme quotes the terms, names the document they come from and gives its date. When none were found, it says "none recorded in the deposit". *Proposed (new).*
- **Why:** a summary of a licence is an interpretation, and access decisions (A1, A4) rest on the actual words.
- **Check:** the terms field quotes a named source, or says that none was found.

## I. Integrity

A pilot library applied these rules, with the gaps the [Register](#register) records. The canonical trees have no implementation yet: the scheduled checks need somewhere to run, and the manifest needs a home away from the storage. **Until an implementation exists, gate check 8 is recorded as "not available", not as passed.**

**I1. Every file's checksum is recorded when it is written.** *Proposed (new).*
- The SHA-256 goes in a sidecar beside the file (`<file>.provenance.json`) and in a manifest held under version control away from the storage.
- A sidecar records at least the file's path, its size, its SHA-256, when it was hashed and where it came from.
- **Why:** a checksum kept only beside the file can be overwritten by the same accident that damages the file.
- **Check:** every promoted file has a sidecar and a manifest row, and their checksums agree.

**I2. Nothing is written in place.** *Proposed (new).*
- A copy is written under a temporary name, read back and compared with the source checksum, and only then moved into place.
- The final step must refuse an existing destination by itself: a check for the destination followed by a replace leaves a gap in which another writer can be overwritten.
- **Why:** a copy tool can report success and leave a file of the right size whose contents are incomplete. Its exit status is not evidence.
- **Check:** the deposit log records a checksum comparison for every file written.

**I3. The archive is checked on a schedule.** *Proposed (new).*
- A quick check (size, modification date, and the first bytes of the file, where copy tools leave their marks) runs daily.
- A full check, which re-reads every file and compares its checksum, runs monthly.
- Each check writes its result to a file that a separate job reads. A missing or out-of-date result counts as a failure.
- **Why:** damage is found only by reading, and a check that silently stops running looks the same as one that passes.
- **Check:** the latest quick result is under 36 hours old, and the latest full result under 33 days old.

**I4. A master's data files never change.** *Proposed (new).*
- No file under a master's `Data/` is modified or removed after promotion.
- The only additions allowed under `Data/` are conversions under C2 and extractions under C4.
- The readme, the DDI copy, a `datalib.yaml` record (C1) and the sidecars may be updated, and documents may be added to `Doc/`.
- Each addition or change is dated in the readme's Changes field (D1, field 13), and appears in the manifest's history.
- A damaged file restored from a verified copy with its recorded checksum is a repair (R3), not a change. A withdrawn version is retired whole (R1), which is not a change either.
- Any other change to the data files is a new version (N5).
- **Why:** every adaptation and analysis built on a master assumes its data are fixed, while documentation has to be correctable.
- **Check:** no file under any master's `Data/` has a changed checksum or has gone, other than by a repair (R3) or the retirement of a withdrawn version (R1). The scheduled checks (I3) show this, or, until they exist, the manifest's history. Every addition or change has a dated entry.

## A. Access and holds

**A1. Each survey has one access tier,** assigned at the gate: Open-internal, Licensed or Restricted. *Proposed (governance draft).* Confirming the tiers is the governance proposal's open decision 3.
- **Why:** access follows the producer's terms and the data's sensitivity, survey by survey; it cannot be assumed.
- **Check:** the deposit log records the tier, and who assigned it.

**A2. Depositing does not re-license.** The producer's terms travel with the files, and access never goes beyond them. *Proposed (governance draft).*
- **Why:** UNICEF holds survey data under the producers' terms. MICS data belong to the countries, and DHS access is per project.
- **Check:** the tier (A1) is consistent with the quoted terms (D3).

**A3. Only de-identified microdata are promoted:** no direct identifiers (names, addresses, telephone numbers), and no geography below the level the producer approved. As the governance proposal says, such data must not enter staging either. *Proposed (governance draft).*
- **Why:** the archive is shared across teams; identifying data cannot be.
- **Check:** the gate's de-identification record (gate check 7).

**A4. A deposit whose terms no tier can honour is held.** *Proposed (new).*
- Some terms limit use to a registered project or to one named purpose: the DHS Program's per-project registration, or a producer's approval for one piece of work. Whether any tier can honour such terms depends on how the tiers are settled, which is open decision 3 of the governance proposal.
- Until it is settled, the gate records such terms as an open question. The Core Group decides at the gate whether the deposit is promoted or held, on the depositing Unit Chief's access decision, as the governance proposal divides those roles.
- A held deposit stays in staging, with its reason recorded. The governance proposal has every staging copy reviewed within one quarter of deposit; a held deposit is reviewed again each quarter after that. *Proposed (new).*
- **Why:** promotion makes a file available to everyone in its tier, which some terms do not allow.
- **Check:** every held deposit has a recorded reason, the Unit Chief's access decision, the Core Group's gate decision and, once it is a quarter old, a review in the last quarter; every promoted deposit with such terms has the open question recorded.

## R. Change and retirement

**R1. Files are retired, not deleted.** *Proposed (new).*
- A file that leaves the archive moves to a holding area outside it, with a list of checksums and a readme saying why. Its manifest rows are removed in the same change.
- A withdrawn version (N5) is retired the same way.
- Deleting from the holding area is a separate decision, and it is recorded.
- **Why:** a deletion cannot be checked or undone; a move with checksums can be both.
- **Check:** for every file removed, the holding area has a copy whose checksum matches the removed manifest row. For a damaged file (R3), it matches the SHA-256 recorded in its note instead.

**R2. A staging copy is retired once its contents are promoted.** *Proposed (governance draft)* ("staging is a waypoint … the staging copy is retired by agreement with the depositing unit"); the method is *Proposed (new)*.
- It is retired by agreement with the depositing unit, after the unit has repointed its scripts using the rename log (N7).
- It is retired as R1 describes.
- The readmes that point to it are updated (C5).
- **Why:** otherwise the archive holds every file twice. And the governance promises teams that their scripts keep running, so the copy cannot go before they are ready.
- **Check:** as for R1, plus the unit's agreement in the deposit log.

**R3. A damaged file is marked, not removed.** *Proposed (new).*
- A note beside the file records what was measured, how and when, without claiming more than was measured. It also records the file's SHA-256, read where the file is stored, before any move.
- A repair writes a verified copy (I2) and moves the damaged file to the holding area (R1).
- **Why:** the damaged file is still the record of what was deposited, and a reading taken over a network can be wrong about the file on disk.
- **Check:** every file the checks report as damaged has a note or a recorded repair.

## The review gate, rule by rule

The governance proposal's [gate](GOVERNANCE_microdata_deposit.md#the-review-gate-checklist) has seven checks. This Standard gives each its rules and adds an eighth.

| Gate check | Rules |
|---|---|
| 1. Inventory | C1, C2 (conversions described), C3, C4, C5, D1 |
| 2. Naming | N1–N7, D2 |
| 3. Reproducibility | C6 |
| 4. No breakage | N5, N7 |
| 5. Licence recorded | D3, A2, A4 |
| 6. Access tier assigned | A1 |
| 7. De-identification confirmed | A3 |
| **8. Integrity** (new; "not available" until implemented) | I1, I2, C2 (checksums) |

**Checked after promotion, not at the gate:** I3, I4, R1, R2 and R3. The Data Steward applies them for as long as the vintage is in the archive, through the scheduled checks once they exist (I3).

## Register

The pilot column records whether one pilot library followed each rule. That library is kept outside the canonical trees, and is run with the generic datalib package and its own integrity tools, not with this repository. Its December 2026 deposit turned loose survey folders already inside the library into vintages. Rules written for staging copies (C5, N7, R2) were applied to those loose folders where the Register says so.

| Rule | Status | Source | Pilot | Ratified |
|---|---|---|---|---|
| N1 | In force | contract v1, README | followed by the promoted vintages; the library also holds folders outside the grammar | — |
| N2 | Proposed (branch) | folder-plan branch; 2014 text | partly: the renames applied it (annex), but no readme gives the fieldwork dates and their source | — |
| N3 | Proposed (new) | 2014 text, extended | partly: the renames applied it (annex), but only 2 of the 16 deposited Afghanistan readmes say where the acronym comes from | — |
| N4 | Proposed (new) | — | not followed: the two pooled releases are filed without `-POOLED` (annex) | — |
| N5 | Proposed (branch), extended | folder-plan branch | not exercised | — |
| N6 | In force; no-module-list case Proposed (new) | README | partly: most of the library's master originals are renamed `<vintage>.zip`; 8 of the 16 deposited Afghanistan masters have nothing in `Data/Original/` | — |
| N7 | Proposed (new) | — | followed, for loose folders rather than staging | — |
| C1 | Proposed (branch) | folder-plan branch | partly: the deposited Afghanistan vintages followed it; many older masters have a `Data/dat/` folder, and their DDI files and reports sit directly under `Doc/` | — |
| C2 | In force (Original); rest Proposed (new and branch) | README; branch; 2014 text | partly: one master holds a harmonised extract; 8 Afghanistan masters hold the producer's files only in format folders (N6); 5 readmes say a Stata conversion belongs in an adaptation, where C2 allows it in the master | — |
| C3 | Proposed (new) | — | partly: as C2 | — |
| C4 | Proposed (new) | — | partly: two zips not extracted, neither with a reason | — |
| C5 | Proposed (new) | — | partly, for loose folders rather than staging: one readme has no left-out field, and several describe groups of files without listing them | — |
| C6 | Proposed (governance draft); carrying programs Proposed (new) | gate check 3 | partly: the latest IPUMS adaptations carry the programs that built them, and a rebuild of a sample reproduced their data (compared by data signature), but the person who built them ran it. Earlier IPUMS versions carry almost no programs, and have no readme to say so | — |
| D1 | Proposed (new) | — | partly: only the 16 deposited Afghanistan vintages have a readme. Theirs have 9 to 11 of the 13 fields, none has Fieldwork or Changes, and 6 give no load call (they say that none exists) | — |
| D2 | Proposed (branch) | folder-plan branch | not exercised: the pilot's records show no release that came with a DDI file, though they do not list what is inside zips. The library's DDI files come from the IHSN catalogue, named `<vintage>.ddi.xml` under `Doc/` (C1) | — |
| D3 | Proposed (new) | — | partly: two readmes summarise DHS Program terms instead of quoting them; the others quote a note or say that none was recorded | — |
| I1, I3 | Proposed (new) | — | followed | — |
| I2 | Proposed (new) | — | followed, but the no-overwrite step was a check followed by a replace | — |
| I4 | Proposed (new) | — | partly: data files unchanged; readmes replaced without a dated Changes entry | — |
| A1–A3 | Proposed (governance draft) | governance | not exercised | — |
| A4 | Proposed (new) | — | partly: one deposit held, but in its loose folder in the library rather than in staging; for some promoted deposits the terms question is open, pending open decision 3 | — |
| R1 | Proposed (new) | — | followed | — |
| R2 | Proposed (governance draft); method Proposed (new) | governance | not exercised: the unit's staging copies are kept. The loose duplicates in the library were retired under R1 | — |
| R3 | Proposed (new) | — | followed | — |

**Followed:** the pilot's records show the rule applied. **Partly:** what departed from it is named. **Not followed:** the pilot did otherwise. **Not exercised:** the pilot had no case.

## Annex: renames made in the pilot

In December 2026 the pilot deposit took 16 Afghanistan survey folders that held survey data but no vintage folder. Two more such folders were copies of MICS rounds already in the library, and five held only documents; those were left for later.

Nine of the 16 did not follow the convention: its year rule from the 2014 text (N2), its acronym rule (N3), its four-digit year (N1), or one release per vintage. Eight were promoted under new names, and one is not yet promoted. All nine renames are logged (N7).

| Arrived as | Promoted as | What did not follow the convention | Rules |
|---|---|---|---|
| `AFG_2008_NRVA` | `AFG_2007_NRVA_v01_M` | National Risk and Vulnerability Assessment 2007/8: the year was not the year data collection started | N2 |
| `AFG_2012_NRVA` | `AFG_2011_NRVA_v01_M` | NRVA 2011-12: the same | N2 |
| `AFG_2014_LCS` | `AFG_2013_ALCS_v01_M` | Afghanistan Living Conditions Survey 2013-14: not the start year, and not the survey's own acronym | N2, N3 |
| `AFG_2020_IELFS` | `AFG_2019_IELFS_v01_M` | Income and Expenditure & Labour Force Survey 2019-20: not the start year | N2 |
| `AFG_2010_DHS` | `AFG_2010_AMS_v01_M` | Afghanistan Mortality Survey 2010: filed under another programme's acronym | N3 |
| `AFG_2021_REACH` | `AFG_2021_MSNA_v01_M` | Whole of Afghanistan Assessment 2021, the Multi-Sector Needs Assessment for Afghanistan: filed under the agency's name | N3 |
| `AFG_2022_REACH` | `AFG_2022_MSNA_v01_M` | The same, for 2022, which one of REACH's own files names `WoAA-2022-MSNA` | N3 |
| `AFG_2005-2016_SAP` | `AFG_2015_SAP_v01_M` and `AFG_2016_SAP_v01_M` | Survey of the Afghan People: the year token was not four digits, both releases started in 2006 rather than 2005, and two pooled releases (waves 2006-2015 and 2006-2016) shared one folder. Under N4 these vintages become `AFG_2015_SAP-POOLED_v01_M` and `AFG_2016_SAP-POOLED_v01_M`. They have not been renamed yet; the Scope allows it before ratification. | N1, N2, N4 |
| `AFG_2017_ALCS` | `AFG_2016_ALCS_v01_M`, not yet promoted | ALCS 2016-17: not the start year | N2 |

The other seven folders already had names that followed the convention, and kept them: `AFG_2003_NRVA`, `AFG_2005_NRVA`, `AFG_2013_CES`, `AFG_2013_NNS`, `AFG_2015_DHS`, `AFG_2018_SAP` and `AFG_2020_MSNA`.

Nothing in the library could have been reached under the old names, because the folders had no vintage, so no `datalib` call broke. Paths written into scripts did break. This is why N7 and R2 exist.

---

[← datalib README](../README.md) · [Documentation hub](README.md) · [Governance](GOVERNANCE_microdata_deposit.md) · [Deposit quickstart](DEPOSIT_QUICKSTART.md)
