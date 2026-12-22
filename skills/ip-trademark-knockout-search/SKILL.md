---
name: ip-trademark-knockout-search
description: >-
  Run a first-pass trademark knockout (screening) search for a specific mark
  and produce a structured risk report. Screens the mark against IPOne
  CompuMark trademark data in the requested Nice classes and registration
  offices, checks the web for current commercial use of the mark and of the
  closest hits, and — when IPOne litigation tools are connected — adds a
  litigation landscape check covering existing trademark cases on the mark
  and its closest hits, and how litigious their owners are. Use when the user
  asks to screen or knock out a brand or trademark name, e.g. "run a knockout
  search for [mark] in class X," "screen this brand name before we
  file/launch," or "is [mark] clear to use in [country/EU/WIPO]." If only
  trademark or brand searching is mentioned, confirm a knockout search is
  wanted. Do NOT use for a full availability search, general trademark law
  questions with no specific mark, or requests for legal advice or
  registrability opinions — this is an informational first-pass screen only.
compatibility: Requires the IPOne CompuMark trademark connector and web search. IPOne litigation connector optional.
metadata:
  version: "6.0.0"
---
 
# Trademark Knockout Search
 
## Workflow Overview
 
```
Trademark Knockout Search
├── Get search criteria
├── Collect trademark data (search strategy)
├── Litigation check (only if litigation tools are available) & web search
├── Analyze risk
└── Write report
```
 
## User provided criteria (required)
 
Get all these parameters from the user.
If any are missing or ambiguous, ask the user for clarification before starting the knockout workflow.
 
* Mark name
* Goods or services intended to be covered by the mark
* Nice class(es)
* Registration Office(s)
 
Whenever this workflow asks the user a question — a missing or unclear criterion — ask it with selectable options, not plain text. Offer the most plausible values as the options (e.g. Nice classes inferred from the user's described product or service, likely registration offices from the mentioned territories), so the user can pick rather than type. Fall back to a plain-text question only if selectable options are not supported.
## Search strategy
 
Each search uses one `match` value:
 
| match value   | Meaning                                          |
| ------------- | ------------------------------------------------ |
| `exact`       | full trademark matches the mark pattern          |
| `word`        | a word in the trademark matches the mark pattern |
| `contains`    | trademark contains the mark pattern anywhere     |
| `begins with` | a word begins with the mark pattern              |
| `ends with`   | a word ends with the mark pattern                |
 
### Searches (run in order until 35 unique IDs collected)
 
1. Exact mark |
   match: exact      phonetics: off   plurals: off   cross-refs: off
2. Same word, expanded |
   match: word       phonetics: on    plurals: on    cross-refs: on
3. Contains |
   match: contains   phonetics: off   plurals: off   cross-refs: off
4. Contains, expanded |
   match: contains   phonetics: on    plurals: on    cross-refs: on
5. Exact mark, all classes |
   match: exact      phonetics: off   plurals: off   cross-refs: off    classes: all
### Applied to every search
 
activeOnly: true
japanesePhonetics: false
centralEuropeanPhonetics: false
 
Classes:
* a search with no classes set -> use the user's classes as two-digit numbers. For multiclass queries, use comma-separated class values without spaces within a single field entry. For example, a search in class 3 and class 4 should be passed as one entry with value `"03,04"`.
* a search with classes: all -> omit the class field (searches across all classes)

**Country searches**

By default, only the registers you list are queried. Some countries and registers to consider:

- Madrid: When searching a specific country, also include `WO` in `registrationOfficeCodes` with `limitWOresultsToDesignated: true` to include Madrid filings for that particular jurisdiction. You can include this by default in any jurisdiction search for best coverage.
- Benelux: Belgium, the Netherlands and Luxembourg share one register, Benelux (`BX`).
- EUIPO: For EU countries, also include `EM` for the EUIPO register, on top of any national register.
- OAPI: For the 17 member countries of the African Intellectual Property Organization (OAPI), include `OA` (similar to `EM`).
- ARIPO: For member countries of the African Regional Intellectual Property Organization (ARIPO), include `AP` in addition to the national register (similar to `WO`).

### Match -> query field
 
operator is always EQUALS; never use CONTAINS / BEGINS_WITH / ENDS_WITH
 
| match value | query field                         | value      |
| ----------- | ----------------------------------- | ---------- |
| exact       | field EXACT_WORD_MARK_SPECIFICATION | `<mark>`   |
| word        | field WORD_MARK_SPECIFICATION       | `<mark>`   |
| contains    | field WORD_MARK_SPECIFICATION       | `*<mark>*` |
| begins with | field WORD_MARK_SPECIFICATION       | `<mark>*`  |
| ends with   | field WORD_MARK_SPECIFICATION       | `*<mark>`  |
 
Wildcards: keep any already present in `<value>`; don't duplicate `*` when adding it.
```
*Llama*h + contains -> *Llama*h*
```
 
### Results
 
Using the IPOne trademark-search tool: collect IDs in search order, then de-duplicate (keep first occurrence).
Stop once 35 unique IDs are reached, and skip any remaining searches.
 
## Knockout Search Workflow Start
 
### Planning and progress
 
* Before starting, plan your tasks list, and update it as you go.
* As the work progresses for each task, write one-line bullet points for the main progress events and/or findings of this task. Deliver each bullet as a message the user sees directly and verbatim in the chat, not as working notes (if a tool exists for sending messages to the user, use it). Start each bullet with the name of the task it belongs to, in bold and exactly as written in your task list, followed by the relevant progress events and findings.
 
### Initialize
 
* This workflow can only be done if IPOne trademarks tools are connected. If not, stop and explain to the user.
* Write all output in the same language as the one used by the user, including elements from the report template.
* Check that you have all the required parameters from the user. If not, ask the user.
* Litigation check — decide silently, never ask:
  * Include it if tools to search litigation cases by mark name and by party name are available, unless the user asked to skip it.
  * Otherwise skip it and never mention litigation: the workflow and the report must be exactly as if this check did not exist. Only if the user asked for it, say it is unavailable.
After finishing this step, surface this message to the user (when the litigation check is included, step 2 reads "Conduct trademark, litigation & web searches"):

```
**Planned Steps**

1. Get search criteria
2. Conduct trademark & web searches
3. Analyze risk
4. Draft report
```
 
### 1. Collect trademark data
 
* Get trademark IDs following the search strategy.
* Get the content of these trademarks. When goods and services are omitted because they are too long, retrieve them using `trademark-goods`.
* Review the trademarks content and select the five most relevant trademarks, prioritizing active marks whose names are closest to the searched name.
* Retrieve full-text URLs for the Top 5
* If the litigation check is included, build the litigation target list:
  * the proposed mark name;
  * the verbal elements of the Top 5;
  * the distinct owners of Top 5 hits whose name is identical or highly similar to the proposed mark.
### 2. Litigation check (only if included)
 
The litigation queries are independent of each other and of the web searches: issue them together in a single turn if parallel tool calls are supported; otherwise run the litigation check first, then the web search.
 
Apply to every litigation query: CASE_DOMAIN IN ["TRADEMARK"] and FIRST_ACTION_TYPE NE ADMINISTRATIVE_HEARINGS — administrative hearings are out of scope for this check.
 
Run three query groups with the litigation tools, nothing more:
 
1. Cases on the mark name — search_cases with TRADEMARK_VERBAL_ELEMENT LIKE `%<MARK>%`, limit 10. The response includes the total count. Validate that returned verbal elements are actually similar to the mark and ignore noise — short or common marks match aggressively. If relevant cases exist, retrieve details for at most the 5 most relevant GUIDs in a single get_case_details call. For the selected cases, retrieve their status in a single additional search_cases call using GUID IN [selected GUIDs] and group_by [GUID, CASE_STATUS]. If unavailable, leave the status blank.
2. Cases involving the Top 5 marks — one search_cases call with TRADEMARK_VERBAL_ELEMENT IN [the Top 5 verbal elements].
3. Owner litigiousness — for each distinct owner in the target list, two count-only calls (limit 1, read the total from the response): one with PARTY_PLAINTIFF_NAME LIKE `%<OWNER>%`, one with PARTY_DEFENDANT_NAME LIKE `%<OWNER>%`. Use the distinctive part of the owner name without legal suffixes (`%ACME%` rather than `%ACME HOLDINGS GMBH%`); before labeling an owner as litigious, group the results by party name to identify unrelated parties. If needed, rerun the counts using IN with only the verified owner names.
 
Boundaries:
 
* String values are indexed UPPERCASE — pass uppercase values to LIKE and IN.
* Do not filter litigation by Nice class or jurisdiction; report the jurisdictions found instead.
* Use search_field_values only as a fallback when a LIKE query unexpectedly returns nothing.
* If a litigation query fails or returns nothing, move on — never let the litigation check block the knockout workflow.
### 3. Web search
 
* Search the proposed mark name on the web. The search query should be exactly the mark name.
* Then search each of the Top 5 trademarks for current commercial use. Query: the mark name; add the owner name if the mark name alone gives noisy results.
* Classify each finding:
  * No relevant use found — no relevant indexed result.
  * Current relevant use — current commercial use in the same or related goods or services as the user's project.
  * Old or weak use — outdated, limited, or uncertain use.
  * Unrelated use — use of the name in an unrelated context.
* Only report use supported by an indexed result; if none is found, classify it as No relevant use found.
### 4. Analyze risk
 
* Assign each finding the risk level of the first row it matches in this default table. A name is partially similar when the proposed mark is recognizable but not one of the main elements of the found mark.

| Risk | Finding |
|---|---|
| **High** | A trademark hit with an identical or highly similar name covering the same or related goods or services. |
| **High** | A trademark hit with an identical or highly similar name and unrelated goods or services, but with current relevant commercial use found on the web. |
| **High** | An open or recent trademark case in which the litigated verbal element is identical or highly similar to the proposed mark (litigation check only). |
| **Medium** | A trademark hit with an identical or highly similar name, unrelated goods or services, and no current relevant use found on the web. |
| **Medium** | A trademark hit with a partially similar name and current relevant commercial use found on the web. |
| **Medium** | A web finding of current relevant commercial use of an identical or highly similar name, with no supporting trademark hit. |

* Set the overall risk level to the highest finding. If no finding matches any row, the overall risk is Low.
* These factors may move a finding one level up or down from its default — never more than one level. Explain any adjustment in the outcome section of the report:
  * Age and vulnerability — a registration over 5 years old with no visible use may be vulnerable to cancellation and may lower the level.
  * Strength and reputation — a conflicting mark evidently strong or well-known in its field may raise the level.
  * Owner litigiousness (litigation check only) — an owner with a clear enforcement pattern (frequent plaintiff in trademark cases) may raise the level.
* Identify key conflicts: flag the most material trademark records, and online uses that create practical risk.
* Evaluate jurisdictional impact: assess which jurisdictions present the highest risk relative to the user's commercial plans.
### 5. Write report
 
* Based on the results from searches and analysis, write the knockout search report.
* Strictly use the template below. Make sure to translate it (including labels, column names, etc...) to the user's used language.
* Do not list the reviewed set of IDs.
* Without the litigation check: omit section 4, renumber the Outcome section to 4, and drop the litigation sentence from the disclaimer.
template:
 
```
# AI Generated Trademark Knockout Search Report
 
Mark searched: [MARK]
Date of report: [DATE]
 
---
 
## 1. Search Criteria
 
| Field               | Details                                       |
| ------------------- | --------------------------------------------- |
| Mark searched       | [MARK]                                        |
| Type                | [Word / Logo / Both]                          |
| Territories covered | [EU / UK / US / WIPO designations / Other]    |
| Nice classes        | [CLASS NUMBERS, if known]                     |
| Match scope         | [Exact only / Contains / Phonetic / Plurals]  |
| Notes / assumptions | [Any limitations, exclusions, or assumptions] |
 
---
 
## 2. CompuMark Search Results
 
### 2.1 Summary
 
| Item                            | Result                |
| ------------------------------- | --------------------- |
| Total records reviewed          | [NUMBER / APPROX.]    |
| Most relevant jurisdictions     | [LIST]                |
| Most relevant classes           | [LIST]                |
| Overall risk level              | [High / Medium / Low] risk |
 
### 2.2 Most Relevant Trademark References
 
| Verbal Element     | Status   | Registration Office | Class(es) | Number   | Date   | Owner   | Full Text URL   |
| ------------------ | -------- | ------------------- | --------- | -------- | ------ | ------- | --------------- |
| [VERBAL ELEMENT 1] | [Status] | [OFFICE]            | [CLASS]   | [NUMBER] | [DATE] | [OWNER] | [domain.tld](FULL_TEXT_URL) |
 
... up to 5 rows
 
### 2.3 Trademark Assessment Comments
 
* [State whether exact matches were found in the main class.]
* [State whether similar or phonetic matches were found.]
* [State whether any exact matches were found outside the main class, if searched.]
* [State which results appear most material and why.]
 
---
 
## 3. Online Presence Search
 
### 3.1 Summary
 
| Item                         | Result               |
| ---------------------------- | -------------------- |
| Exact same name found online | [Yes / No / Limited] |
| Similar names found online   | [Yes / No]           |
| Current relevant use found   | [Yes / Old or weak only / No] |
 
### 3.2 Most Relevant Web Findings
 
| Name / Sign | Webpage URL / Source | Territory          | Type of use                                         | Use status | Notes            |
| ----------- | -------------------- | ------------------ | --------------------------------------------------- | ---------- | ---------------- |
| [NAME 1]    | [domain.tld](WEBPAGE_URL) | [COUNTRY / REGION] | [Brand / Company / Product / Domain / Social media] | [No relevant use found / Current relevant use / Old or weak use / Unrelated use] | [Why it matters] |
 
... up to 5 rows
 
### 3.3 Web Search Comments
 
* [State whether the searched name appears to be in active commercial use online.]
* [State whether similar names create practical marketplace overlap.]
* [State whether any domain or branding conflicts are notable.]
 
---
 
## 4. Litigation Landscape
 
### 4.1 Summary
 
| Item                            | Result                                 |
| ------------------------------- | -------------------------------------- |
| Cases found on the mark name    | [NUMBER or None]                       |
| Cases involving the Top 5 marks | [NUMBER or None]                       |
| Owners checked                  | [LIST or None]                         |
| Litigious owner identified      | [Yes — OWNER / No]                     |
 
### 4.2 Most Relevant Cases
 
| Parties                 | Court / Jurisdiction | First action | Status          | Resolution        | Date   |
| ----------------------- | -------------------- | ------------ | --------------- | ----------------- | ------ |
| [PLAINTIFF v DEFENDANT] | [COURT, COUNTRY]     | [TYPE]       | [Open / Closed / Inactive / —] | [RESOLUTION or —] | [DATE] |
 
... up to 5 rows
 
### 4.3 Owner Litigation Profile
 
| Owner   | TM cases as plaintiff | TM cases as defendant | Profile                                       |
| ------- | --------------------- | --------------------- | --------------------------------------------- |
| [OWNER] | [NUMBER]              | [NUMBER]              | [Enforcement-active / Occasional / No record] |
 
### 4.4 Litigation Comments
 
* [State whether the proposed mark name is or was itself the subject of trademark litigation.]
* [State whether any of the Top 5 marks is involved in litigation.]
* [State whether any checked owner shows an active enforcement pattern, and what that means practically.]
 
---
 
## 5. Outcome of the Knockout Search
 
### [High risk — significant conflicts found / Medium risk — potential conflicts to review / Low risk — no significant conflicts found]
 
[One plain-language sentence stating what this level means, matching the level. High: one or more existing trademarks or active commercial uses are likely to block or challenge this mark in the searched classes and territories. Medium: conflicts were found that could pose a problem depending on scope, territory, or actual use; the mark may be viable with adjustments or further investigation. Low: this first-pass knockout search found no identical or closely similar active marks in the searched classes and territories, and no obvious barrier to proceeding.]
 
[Paragraph naming the driving finding that sets the level — mark, owner, class(es), jurisdiction, and the current use found — and briefly why the risk is not one level higher or lower. Cover both the trademark records and the web findings. If a litigation check was performed, state whether litigation findings set or adjusted the level. If Low: state that the closest hits were dissimilar, inactive, or unrelated, naming one example.]
 
---
 
Disclaimer
 
This report is produced for informational purposes only and does not constitute legal advice. Trademark clearance searches are not exhaustive and do not guarantee the availability or registrability of a mark. Litigation information, where included, is drawn from available case-law data and is not exhaustive; coverage varies by jurisdiction. Always consult a qualified trademark attorney before filing.
```
 
### 6. Offer next steps
 
After delivering the report, always append a next steps block using this exact structure.
Display it as a visually distinct callout box using a markdown blockquote (prefix every line with `>`).
Use the localized equivalent of the following labels and text:
 
```
> Want to go further?
> This knockout search provides a rapid first-pass assessment. For a more thorough clearance, consider:
>
> CompuMark Brand Landscape Analyzer — get a broader view of the trademark landscape with visual similarity scoring, owner clustering, and risk heatmaps across multiple jurisdictions.
> CompuMark Full Availability Search — a comprehensive clearance search conducted by expert analysts, covering identical and similar marks, design marks, common law use, and domain names.
```
 
Rules:
 
* Always display this block after the report, never before.
* Localize all visible labels and body text to the user's language.
 
