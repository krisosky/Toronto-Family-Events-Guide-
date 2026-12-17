# DUPLICATE_DETECTION_RULES.md

Version 1.0

Last updated: 2026-12-17

Owner: Family Events Guide


## 1. Purpose

This document establishes the mandatory rules for identifying, preventing and resolving duplicate event records within the Family Events Guide.

The objectives are to:

- Prevent duplicate public event listings.
- Maintain accurate and consistent event records.
- Reduce unnecessary event research and verification.
- Reduce unnecessary AI processing and operational costs.
- Preserve supporting evidence from multiple sources.
- Prevent conflicting versions of the same event.
- Protect previously verified and approved information.
- Support consistent event management across all FEG markets.

All applicable OpenClaw agents MUST comply with these rules.

These requirements become operational upon authorized approval.

---

## 2. Related Knowledge Documents

| Document | Purpose |
| --- | --- |
| FEG_MASTER_RULES.md | Overall governance and authority |
| EVENT_DATA_SCHEMA.md | Standard event data structure |
| SOURCE_VERIFICATION_RULES.md | Source credibility and authorization |
| SOURCE_REPOSITORY_SCHEMA.md | Central source repository structure |
| EVENT_VERIFICATION_RULES.md | Individual event verification |
| EVENT_MAINTENANCE_RULES.md | Event updates and ongoing monitoring |
| EVENT_PUBLICATION_RULES.md | Publication requirements |
| AGENT_PERMISSIONS.md | Agent access and authority |
| HUMAN_ESCALATION_RULES.md | Human review requirements |
| DATA_PRIVACY_RULES.md | Privacy and information handling |

Agents MUST use the approved versions of these documents.

Agents MUST NOT invent the contents of missing policies.

---

## 3. Fundamental Principles

### 3.1 Central Event Record

FEG SHOULD maintain one authoritative event record for each distinct event, with related occurrence records where applicable.

Multiple sources MAY be associated with the same event record.

Discovering an event through a new source does not automatically justify creating a new event record.

### 3.2 Duplicate Detection Before Record Creation

Agents MUST check the central event repository before creating a new authoritative event record.

Incoming information MAY be retained in an authorized intake or staging record while duplicate detection is performed.

### 3.3 Duplicate Detection Before Publication

All events MUST undergo duplicate detection before publication.

An unresolved potential duplicate MUST NOT advance to publication.

### 3.4 Preservation of Information

Duplicate resolution MUST preserve relevant:

- Event identifiers
- Source references
- Verification evidence
- Submission history
- Approval history
- Event occurrences
- Material changes
- Audit records

Agents MUST NOT discard relevant information simply because multiple records describe the same event.

### 3.5 Matching Is Not Verification

A duplicate match does not independently verify event information.

New information MUST still comply with EVENT_VERIFICATION_RULES.md.

---

## 4. Scope of Duplicate Detection

Duplicate detection applies to events received through:

- Automated event discovery
- Approved websites and directories
- Municipal calendars
- Public library calendars
- APIs and event feeds
- Social media sources
- Organizer submissions
- Public submissions
- Authorized manual entry
- Approved third-party integrations

Duplicate detection MUST consider existing records regardless of their current publication status.

Previously rejected, cancelled, archived or unpublished events MUST NOT be recreated to bypass earlier decisions.

---

## 5. Event Matching Criteria

Agents SHOULD compare the following information when available.

| Matching Field | Relative Importance |
| --- | --- |
| Trusted external event identifier | Very High |
| Official event URL | Very High |
| Organizer identity | High |
| Event title | High |
| Event date | High |
| Event start time | High |
| Venue and location | High |
| Registration URL | High |
| Event occurrence information | High |
| Event description | Supporting |
| Event category | Supporting |
| Age group | Supporting |
| Event image | Supporting |
| Pricing information | Supporting |

Matching importance is qualitative and does not establish a numerical scoring system.

No single matching field MUST be treated as conclusive unless it reliably identifies the specific event or occurrence.

External event identifiers MUST be evaluated within the namespace of the issuing source or provider.

Generic registration pages, venue websites and recurring event series URLs MUST NOT independently establish a match.

---

## 6. Data Normalization

Agents SHOULD normalize information for comparison without altering the original verified event information.

### 6.1 Event Titles

Title comparison MAY account for:

- Uppercase and lowercase differences
- Extra whitespace
- Punctuation differences
- Common abbreviations
- Minor spelling variations
- Equivalent title formatting

Meaningful information MUST be preserved, including:

- Event year
- Session number
- Age restrictions
- Location distinctions
- Program level
- Event edition

### 6.2 Dates and Times

Dates and times MUST be compared using the applicable event time zone and approved data formats.

Agents MUST account for:

- Different date formats
- Twelve-hour and twenty-four-hour time formats
- Time zone differences
- Multi-day events
- Recurring event occurrences

Unknown dates or times MUST NOT be replaced with invented values.

### 6.3 Locations

Location comparison SHOULD account for:

- Street address abbreviations
- Venue name variations
- Postal code formatting
- Verified venue aliases
- Municipality naming variations

Similar venue names MUST NOT automatically establish that two events occur at the same location.

### 6.4 URLs

URL comparison SHOULD account for:

- Tracking parameters
- Trailing slashes
- Verified redirects
- HTTP and HTTPS variations
- Confirmed equivalent URLs

Meaningful URL parameters, event identifiers and session identifiers MUST be preserved.

---

## 7. Duplicate Match Classifications

The following match classifications are proposed.

| Classification | Meaning | Required Action |
| --- | --- | --- |
| exact_match | Sufficient evidence confirms the same event or occurrence | Link evidence or propose an authorized update |
| probable_match | Strong similarities exist but confirmation is incomplete | Investigate and hold duplicate resolution |
| possible_match | Some similarities exist but evidence is insufficient | Perform additional comparison |
| no_match | No duplicate identified after applicable checks | Continue the normal event workflow |

These classifications describe duplicate detection outcomes.

They MUST NOT replace event verification, risk assessment or publication status values.

### 7.1 Exact Match

An exact match MAY be established when:

- A trusted event-specific identifier matches.
- An authoritative event-specific URL matches.
- Organizer, title, schedule and location collectively establish the same event.
- Authoritative evidence confirms that both records describe the same event or occurrence.

The agent MUST check for conflicting material information.

### 7.2 Probable Match

A probable match MAY exist when:

- Event titles are substantially similar.
- Organizer and location information match.
- Event dates match but times are incomplete.
- Different sources describe substantially the same activity.
- A registration URL suggests a shared event identity.

Additional evidence MUST be obtained before treating the records as confirmed duplicates.

### 7.3 Possible Match

A possible match MAY exist when:

- Event titles are similar but other details differ.
- Events occur at the same venue on the same date.
- Organizer information is incomplete.
- Recurrence or session information is unclear.

Similarity alone MUST NOT justify merging records.

### 7.4 No Match

A no_match outcome MAY be assigned after the applicable repository searches and comparisons have been completed.

This outcome permits the event to continue through the normal intake and verification workflow.

---

## 8. Standard Duplicate Detection Workflow

The responsible agent MUST:

1. Retrieve the incoming event information.
2. Confirm the applicable source eligibility.
3. Normalize relevant comparison fields.
4. Search the central event repository.
5. Compare potential event and occurrence matches.
6. Evaluate matching and conflicting information.
7. Assign a duplicate match classification.
8. Record the supporting evidence and rationale.
9. Determine the authorized resolution action.
10. Escalate unresolved matches where required.

Duplicate detection SHOULD be repeated when material event information changes or new evidence becomes available.

A final duplicate check MUST occur before publication.

---

## 9. Duplicate Resolution Rules

### 9.1 Confirmed Existing Event

When an incoming event matches an existing event record:

- The existing event identifier SHOULD be retained.
- Relevant new source references SHOULD be associated with the existing record.
- New information MUST be evaluated for accuracy.
- Conflicting information MUST be documented.
- Material changes MUST trigger re-verification.
- Existing approvals MUST NOT be bypassed.

Agents MAY link supporting evidence when authorized.

Agents MUST NOT silently overwrite verified information.

### 9.2 Multiple Existing Event Records

When multiple existing records describe the same event:

- Identify all affected records.
- Identify the proposed authoritative record.
- Compare verification and publication history.
- Identify related event occurrences.
- Preserve relevant source and submission information.
- Prepare a recommended resolution.
- Request authorized human review before merging.

Agents MUST NOT independently merge or delete approved event records.

### 9.3 Unresolved Matches

When a potential duplicate cannot be resolved:

- Record the matching concerns.
- Preserve the incoming information.
- Prevent duplicate publication.
- Request additional evidence or human review.

The agent MUST NOT arbitrarily select a record.

---

## 10. Source Information Prioritization

When multiple sources describe the same event, agents MUST apply SOURCE_VERIFICATION_RULES.md and EVENT_VERIFICATION_RULES.md.

Agents SHOULD prioritize evidence from the source with direct authority over the information being evaluated.

For example:

- The organizer may establish the event schedule.
- The venue may establish the event location.
- The authorized ticketing provider may establish availability.

The newest source is not automatically the most authoritative.

Multiple copied listings MUST NOT be treated as independent confirmation of event information.

Conflicting values MUST NOT be combined into an invented event record.

---

## 11. Recurring Events

Recurring events MUST NOT automatically be classified as duplicate events.

Agents MUST distinguish between:

- The recurring event series
- Individual scheduled occurrences
- Separately bookable sessions
- Occurrence-specific changes
- Occurrence-specific cancellations

Examples include:

- Weekly library story time
- Monthly family workshops
- Daily museum programs
- Seasonal recreation classes

The same workshop occurring at 10:00 AM and 2:00 PM may represent two distinct occurrences.

Occurrence records MUST follow EVENT_DATA_SCHEMA.md.

Agents MUST NOT generate unconfirmed future occurrences.

---

## 12. Multi-Day Events and Related Activities

Agents MUST distinguish between:

- A continuous multi-day event
- Individual daily occurrences
- Separately registered activities
- Activities within a larger festival
- Related events organized by the same organization

A festival and its individual workshops are not necessarily duplicate events.

Related events SHOULD be associated using the approved event relationship structure where available.

Agents MUST NOT merge distinct activities solely because they share an organizer, venue or event date.

---

## 13. Annual and Seasonal Events

Events occurring in different years MUST NOT automatically be classified as duplicates.

Examples include:

- Annual Christmas markets
- Summer festivals
- March Break programs
- Annual community celebrations

Each confirmed annual edition SHOULD be represented separately according to EVENT_DATA_SCHEMA.md.

Previous-year records MUST NOT be overwritten to create current-year listings.

Historical event information MUST remain traceable.

---

## 14. Rescheduled, Postponed and Cancelled Events

A confirmed rescheduling of an existing event SHOULD normally retain the existing event identity.

Agents MUST:

- Confirm the relationship to the original event.
- Preserve previous schedule information.
- Record the new authoritative evidence.
- Initiate applicable re-verification.
- Follow authorized event maintenance procedures.

A changed date does not automatically establish a new event.

A cancelled event MUST NOT be recreated as an active event without authoritative evidence of reinstatement or replacement.

Replacement events MUST be assessed individually.

---

## 15. Duplicate Organizer and Public Submissions

When an event is submitted through the FEG website, agents MUST check whether the event already exists.

If a matching event exists:

- Preserve the authorized submission record.
- Associate relevant information with the existing event.
- Evaluate new or conflicting information.
- Protect private submitter information.
- Follow the applicable response workflow.

Multiple submissions MUST NOT automatically produce multiple public listings.

Agents MUST NOT independently send external communications unless authorized.

---

## 16. Cross-Market Duplicate Detection

Duplicate detection MUST operate across all authorized FEG markets.

The same event MAY be relevant to multiple geographic markets.

Where supported by the approved event schema, a single authoritative event record SHOULD have multiple market assignments rather than duplicate event records.

Agents MUST distinguish between:

- The physical event location
- The applicable FEG market
- Multiple locations of a touring event
- Separate occurrences in different cities
- Virtual events available across multiple markets

A touring event occurring in Toronto and Vancouver on different dates represents distinct occurrences or events, according to the approved event data structure.

Market-specific publication decisions MUST remain separate from event identity.

---

## 17. Agent Responsibilities and Permissions

| Agent / Function | Responsibility |
| --- | --- |
| Event Discovery | Search for existing records and identify potential duplicates |
| Event Intake | Check submitted events against existing records |
| Duplicate Detection | Compare records and recommend match outcomes |
| Event Verification | Resolve factual discrepancies using authoritative evidence |
| Event Maintenance | Identify duplicates arising from event changes |
| Quality Assurance | Confirm duplicate detection requirements are satisfied |
| Supervisory Agent | Coordinate resolution and escalation |
| Authorized Human Reviewer | Approve restricted merges and exceptional resolutions |
| System Administrator | Maintain repository integrity and technical controls |

Actual permissions MUST follow AGENT_PERMISSIONS.md.

Duplicate detection MAY be implemented as a specialist agent, a shared service or an authorized workflow function.

Agents MUST NOT assume authority beyond their approved role.

---

## 18. Minimum Duplicate Assessment Output

Every completed duplicate assessment MUST produce a traceable result containing:

- Assessment identifier
- Incoming event or intake reference
- Candidate existing event identifiers
- Match classification
- Matching fields
- Conflicting fields
- Supporting evidence references
- Assessment rationale
- Recommended resolution
- Escalation requirement
- Assessment timestamp
- Responsible agent or reviewer

The assessment MUST be associated with the applicable event or intake record.

Field names and storage structures MUST be aligned with the approved EVENT_DATA_SCHEMA.md before implementation.

---

## 19. Human Escalation Requirements

Agents MUST escalate:

- Unresolved probable or possible matches that block publication.
- Conflicting verified event records.
- Duplicate published event listings.
- Proposed merges of approved event records.
- Uncertain recurring event relationships.
- Conflicting organizer identities.
- Uncertain rescheduled or replacement event identities.
- Potential loss of verification or approval history.
- Suspected attempts to bypass previous rejection decisions.
- Privacy or security concerns.

Escalation records MUST identify the affected records, supporting evidence, identified concerns and required decision.

Human silence MUST NOT be interpreted as approval.

---

## 20. Technical Controls and Audit Requirements

The approved implementation SHOULD include:

- Unique internal event identifiers.
- Source-specific external identifier validation.
- Indexed event comparison fields.
- Normalized comparison values.
- Duplicate checks before authoritative record creation.
- Duplicate checks before publication.
- Transactional or equivalent concurrency controls.
- Authorized record merge procedures.
- Protected audit history.

Concurrent agent operations MUST NOT create duplicate authoritative records through simultaneous submissions.

Every authorized merge or material duplicate resolution MUST retain an audit record containing:

- Affected event identifiers
- Retained authoritative event identifier
- Previous record information
- Resolution action
- Resolution rationale
- Responsible agent or reviewer
- Resolution timestamp
- Applicable approval reference

Merged or superseded identifiers SHOULD remain traceable.

Technical controls MUST supplement agent instructions.

---

## 21. Agent Prohibited Actions

Agents MUST NOT:

- Create duplicate authoritative event records knowingly.
- Merge distinct event occurrences.
- Merge separate annual event editions.
- Treat similar titles as conclusive evidence.
- Invent missing information to establish a match.
- Delete existing approved event records without authorization.
- Overwrite verified information without applicable review.
- Remove supporting source evidence.
- Conceal duplicate detection failures.
- Bypass previous rejection or publication decisions.
- Publish unresolved duplicate listings.
- Expose private submitter information.
- Modify approved duplicate detection rules.
- Invent numerical matching thresholds.

---

## 22. Duplicate Detection Decision Examples

| Scenario | Required Outcome |
| --- | --- |
| Same event discovered on three websites | One event with multiple source references |
| Organizer submits an existing event | Review and associate with existing record |
| Weekly library story time | Separate confirmed occurrences |
| Same workshop at different times | Separate occurrences where applicable |
| Annual festival in different years | Separate annual editions |
| Festival containing individual workshops | Related events, not automatic duplicates |
| Similar titles with different organizers | Investigate before assigning a match |
| Confirmed event rescheduling | Retain identity and preserve schedule history |
| Same event relevant to two FEG markets | Shared event identity with applicable market assignments |
| Same venue hosting two unrelated events | Separate event records |
| Previously rejected event submitted again | Review existing decision and new evidence |
| Two duplicate published listings | Escalate for authorized resolution |
| Generic ticketing URL shared by multiple events | Do not assume an exact match |

---

## 23. Mandatory Duplicate Detection Checklist

Before allowing an event to advance, confirm:

- [ ] The central event repository has been searched.
- [ ] Applicable event identifiers have been compared.
- [ ] Organizer information has been compared.
- [ ] Event titles have been compared.
- [ ] Dates and times have been compared.
- [ ] Locations have been compared.
- [ ] Relevant source URLs have been compared.
- [ ] Recurring and multi-day relationships have been considered.
- [ ] Cross-market matches have been considered.
- [ ] A match classification has been recorded.
- [ ] Supporting evidence and rationale have been retained.
- [ ] Unresolved matches have been placed on hold.
- [ ] Required human approvals have been obtained.
- [ ] Existing verification and approval history is protected.

Non-applicable checks SHOULD be documented where necessary.

---

## 24. Approval and Change Management

This document requires authorized management and technical approval before operational implementation.

Approval MUST address:

- Event matching criteria.
- Duplicate match classifications.
- Automatic evidence-linking permissions.
- Authorized record update permissions.
- Human approval requirements.
- Record merge procedures.
- Cross-market duplicate handling.
- Technical duplicate prevention controls.
- Audit and retention requirements.

Numerical matching thresholds MAY be introduced following technical testing and authorized approval.

Agents MUST NOT independently establish or modify matching thresholds.

Approved versions MUST be maintained under version control.

---

