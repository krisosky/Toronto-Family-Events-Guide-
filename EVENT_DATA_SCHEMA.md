# Family Events Guide — Event Data Schema

Version: 1.0

Last Updated: 2026-12-02

Owner: Family Events Guide


## 1. Purpose

This document establishes the standardized data structure for all events collected, submitted, verified, stored, managed and published by the Family Events Guide.

The objective is to ensure that event information is:

- Accurate
- Consistent
- Complete
- Verifiable
- Searchable
- Properly categorized
- Securely maintained
- Suitable for automated processing
- Suitable for worldwide expansion
- Compatible with approved website integrations

All OpenClaw agents MUST follow the approved event data schema when creating, processing or updating event records.

Agents MUST NOT independently create alternative data structures, field names, classifications or status values.

All event information MUST be maintained using a consistent central data structure.

### 1.1 Interpretation of Rules

- MUST indicates a mandatory requirement.
- MUST NOT indicates a prohibited action.
- SHOULD indicates a recommended practice.
- MAY indicates a permitted action within approved limits.

These requirements become operational upon human approval.

Agents MUST NOT treat a draft document as approved policy.

---

## 2. Related Knowledge Documents

This document MUST be used in conjunction with the approved versions of the following documents:

- FEG_MASTER_RULES.md
- SOURCE_VERIFICATION_RULES.md
- SOURCE_REPOSITORY_SCHEMA.md
- EVENT_VERIFICATION_RULES.md
- FAMILY_FRIENDLY_DEFINITION.md
- EVENT_CATEGORIES.md
- AGE_GROUPS.md

Additional approved documents governing publication, privacy, security, duplicate detection and event maintenance MUST also be followed when available.

The event data schema defines how information is stored.

It does not independently determine whether an event is verified, family-friendly or approved for publication.

Agents MUST NOT invent the contents of missing knowledge documents.

---

## 3. Scope of the Event Data Schema

This schema applies to events obtained through:

- Automated event discovery
- Approved websites
- Official event calendars
- Approved APIs
- Approved RSS feeds
- Approved calendar feeds
- Website submission forms
- Event organizer submissions
- Public submissions
- Manual entry by FEG personnel
- Approved third-party integrations

The same data structure MUST be used regardless of the original method of collection.

### 3.1 Central Event Repository

All events MUST be maintained in a centrally controlled event repository.

The repository MUST act as the authoritative internal record of FEG event information.

Individual bots MUST NOT maintain separate, conflicting versions of the same event.

Temporary working records MAY be maintained during research, provided that they are reconciled with the central repository.

### 3.2 Schema Independence

This document defines the logical event data schema.

It does not require a specific database technology, programming language, content management system or website platform.

The physical implementation MUST be approved by the FEG technical team.

---

## 4. Data Types and Field Requirements

### 4.1 Supported Data Types

| Data Type | Description |
| --- | --- |
| UUID | Unique system-generated identifier |
| String | Short text value |
| Text | Longer text value |
| Integer | Whole number |
| Decimal | Numeric value with decimal precision |
| Boolean | True or false |
| Date | Calendar date |
| Time | Local time of day |
| DateTime | Date and time |
| URL | Valid web address |
| Email | Valid email address |
| Enum | One value from an approved list |
| Array | Collection of values |
| Object | Structured collection of related fields |
| Null | Unknown, unavailable or not applicable |

### 4.2 Field Requirement Levels

| Code | Requirement |
| --- | --- |
| R | Required when the record is created |
| P | Required before publication |
| C | Conditionally required |
| O | Optional |

A field marked P MAY be incomplete during discovery or verification but MUST be completed before publication.

A field marked C MUST be completed when its applicable condition is met.

Optional fields SHOULD be populated when reliable information is available.

### 4.3 Missing Information

Agents MUST distinguish between:

- Unknown information
- Information that has not been verified
- Information that is not applicable
- Confirmed negative information

Unknown values MUST be stored as null where supported.

Agents MUST NOT use fabricated values, placeholder dates, zero prices or false Boolean values to represent unknown information.

For example:

- Unknown cost is not the same as free.
- Unknown accessibility is not the same as inaccessible.
- Unknown registration requirements are not the same as registration not being required.

### 4.4 Naming Conventions

All internal field names MUST use snake_case.

Examples:

- event_id
- event_title
- start_date
- registration_url
- verification_status

Agents MUST use the approved field names consistently.

Public website labels MAY use reader-friendly wording without changing the underlying field names.

---

## 5. Event Identification Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| event_id | UUID | R | Unique internal event identifier |
| event_title | String | P | Public event title |
| event_slug | String | P | URL-friendly event identifier |
| external_event_id | String | O | Identifier assigned by an external source |
| event_series_id | UUID | O | Identifier linking related event occurrences |
| organizer_id | UUID | P | Reference to the event organizer |
| venue_id | UUID | C | Reference to the event venue |
| market_id | UUID | P | Reference to the applicable FEG market |
| record_version | Integer | R | Current version of the event record |
| schema_version | String | R | Version of the schema used |

### 5.1 Event ID Rules

Every event MUST receive a unique event_id.

The event_id MUST:

- Be generated by the approved system.
- Remain unchanged throughout the event lifecycle.
- Be independent of the event title.
- Be independent of the event date.
- Be independent of the source website.
- Never be reused for an unrelated event.

An event MUST NOT receive a new event_id simply because its title, date, price or location changes.

### 5.2 Event Slug Rules

Event slugs MUST:

- Use lowercase characters.
- Use hyphens between words.
- Avoid unnecessary special characters.
- Be unique within the applicable website routing scope.
- Remain stable after publication whenever possible.

Example:

    toronto-family-science-festival-2027

If a published slug changes, the website integration SHOULD maintain an appropriate redirect.

### 5.3 External Event IDs

External event IDs MUST NOT replace the internal event_id.

External identifiers MUST be associated with their original source_id.

The same external identifier MAY exist on different source platforms.

Multiple external identifiers MAY be associated with a single FEG event through its source records.

---

## 6. Event Content Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| event_title | String | P | Official or accurate public event name |
| short_description | Text | P | Concise event summary |
| full_description | Text | P | Detailed event description |
| primary_category | Enum | P | Main approved event category |
| secondary_categories | Array | O | Additional approved categories |
| age_groups | Array | P | Applicable approved age groups |
| tags | Array | O | Approved descriptive tags |
| event_language | Array | O | Languages used during the event |
| event_format | Enum | P | In-person, virtual or hybrid |
| official_event_url | URL | C | Official event information page |
| featured_image_url | URL | O | Approved event image |
| image_alt_text | String | C | Accessible description of the image |
| image_credit | String | C | Required image attribution |
| image_rights_status | Enum | C | Permission status for image use |

### 6.1 Event Title Rules

Event titles MUST accurately identify the event.

Agents MUST NOT:

- Create misleading event titles.
- Add unsupported promotional claims.
- Include unnecessary keywords.
- Describe an event as free unless confirmed.
- Describe an event as family-friendly before assessment.
- Add unsupported age recommendations.

### 6.2 Description Rules

Event descriptions MUST:

- Be factually accurate.
- Be written in clear language.
- Reflect verified event information.
- Identify important participation requirements.
- Avoid misleading promotional language.
- Comply with approved content standards.

Agents MUST NOT copy entire descriptions from external websites without authorization.

Descriptions SHOULD be written in original wording using verified factual information.

### 6.3 Category Rules

All category values MUST come from EVENT_CATEGORIES.md.

Each event MUST have one primary category.

An event MAY have multiple secondary categories.

Agents MUST NOT create new categories without human approval.

Website navigation labels MUST NOT automatically be treated as new event categories.

### 6.4 Age Group Rules

All age group values MUST come from AGE_GROUPS.md.

An event MAY apply to multiple age groups.

The proposed initial age groups are:

- 0-4
- 5-7
- 8-10
- 11-12
- 13-17
- Family / All Ages
- Multi-Gen / Seniors

The approved AGE_GROUPS.md document remains the authoritative source for exact labels and definitions.

Agents MUST NOT assume that an event is suitable for all ages simply because no age restriction has been published.

### 6.5 Event Format Values

| Value | Description |
| --- | --- |
| in_person | Attendance at a physical location |
| virtual | Attendance through an online platform |
| hybrid | Both physical and virtual attendance |

Unknown event formats MUST remain null until confirmed.

---

## 7. Event Date and Time Fields

Event scheduling information SHOULD be maintained through event occurrence records.

An event MAY have one or multiple occurrences.

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| occurrence_id | UUID | R | Unique occurrence identifier |
| event_id | UUID | R | Associated event identifier |
| start_date | Date | P | Local event start date |
| end_date | Date | P | Local event end date |
| start_time | Time | C | Local event start time |
| end_time | Time | C | Local event end time |
| timezone | String | P | IANA time zone identifier |
| all_day_event | Boolean | P | Whether the event is all day |
| time_status | Enum | P | Confirmed timing status |
| start_datetime_utc | DateTime | C | Calculated UTC start time |
| end_datetime_utc | DateTime | C | Calculated UTC end time |
| recurrence_rule | String | O | Approved recurrence pattern |
| occurrence_status | Enum | P | Current occurrence status |
| previous_start_date | Date | O | Previous date if rescheduled |
| previous_start_time | Time | O | Previous time if rescheduled |

### 7.1 Date Format

Dates MUST use ISO 8601 format:

    YYYY-MM-DD

Example:

    2027-02-15

Agents MUST NOT use ambiguous date formats such as:

    02/03/2027

### 7.2 Time Format

Local times MUST use the 24-hour format:

    HH:mm:ss

Example:

    14:30:00

The website MAY display times in a locally appropriate reader-friendly format.

### 7.3 Time Zone Rules

Every publishable event occurrence MUST have an applicable time zone.

Time zones MUST use IANA identifiers.

Examples:

- America/Toronto
- America/New_York
- America/Vancouver
- Europe/London
- Australia/Sydney

Agents MUST NOT use fixed UTC offsets as a substitute for geographic time zones.

Daylight saving time MUST be handled by the approved system.

For virtual events, the organizer's published time zone MUST be retained.

The website MAY additionally display the time in the visitor's local time zone.

### 7.4 Timing Status Values

| Value | Description |
| --- | --- |
| confirmed | Applicable event times are confirmed |
| all_day | Confirmed all-day event |
| to_be_announced | Organizer explicitly states time is pending |
| unknown | Timing information has not been confirmed |

Unknown start times MUST NOT be represented as midnight.

Publication of events with unannounced times requires approval under the event verification rules.

### 7.5 Date Validation

The event end date MUST NOT occur before the event start date.

When both times are known, the complete end date and time MUST NOT precede the start.

Events spanning midnight MUST use the correct start and end dates.

For a confirmed single-day event, the start and end dates MAY be the same.

For all-day events, start_time and end_time MAY remain null.

### 7.6 Recurring Events

Recurring events MUST be represented in a way that allows individual occurrences to be managed.

Examples include:

- Weekly library story time
- Monthly family workshops
- Weekend museum activities
- Summer camps
- Multi-day festivals
- Seasonal programs

Individual occurrences MUST have unique occurrence identifiers.

Cancellation of one occurrence MUST NOT automatically cancel the entire event series.

Agents MUST NOT generate future occurrences beyond the organizer's confirmed schedule.

Recurrence rules MAY use RFC 5545 RRULE syntax when supported by the approved implementation.

Exceptions and cancelled occurrences MUST be recorded separately.

---

## 8. Event Location and Geographic Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| venue_id | UUID | C | Reference to the venue record |
| venue_name | String | C | Official venue name |
| address_line_1 | String | C | Street address |
| address_line_2 | String | O | Additional address information |
| city | String | C | City or municipality |
| region | String | C | Province, state or equivalent |
| country | String | C | Country name |
| country_code | String | C | ISO 3166-1 alpha-2 country code |
| postal_code | String | C | Postal or ZIP code where applicable |
| neighbourhood | String | O | Local neighbourhood |
| latitude | Decimal | O | Verified geographic latitude |
| longitude | Decimal | O | Verified geographic longitude |
| location_type | Enum | P | Physical, online or hybrid |
| indoor_outdoor | Enum | O | Indoor or outdoor classification |
| location_details | Text | O | Additional location instructions |
| virtual_platform | String | C | Online event platform if applicable |
| virtual_access_url | URL | C | Approved public virtual access page |
| location_visibility | Enum | P | Permitted visibility of location details |

### 8.1 Geographic Hierarchy

The system MUST support the following hierarchy:

    Country
        Region / Province / State
            City / Municipality
                Neighbourhood
                    Venue

The hierarchy MUST accommodate countries that use different administrative structures.

Agents MUST NOT assume that every country uses provinces, states or postal codes.

### 8.2 Market Assignment

An event's physical location MUST be distinguished from its assigned FEG market.

For example:

    Event City: Mississauga
    Event Region: Ontario
    Event Country: Canada
    Assigned Market: Toronto

This assignment is permitted only if the approved Toronto market boundaries include Mississauga.

Agents MUST NOT describe an event as physically located in Toronto when it takes place in another municipality.

An event MAY be associated with multiple approved markets through a market association record.

Multiple market associations MUST NOT create duplicate event records.

### 8.3 Location Type Values

| Value | Description |
| --- | --- |
| physical | Physical event location |
| online | Online event location |
| hybrid | Physical and online locations |

### 8.4 Indoor and Outdoor Values

| Value | Description |
| --- | --- |
| indoor | Indoor event |
| outdoor | Outdoor event |
| both | Indoor and outdoor components |
| not_applicable | Classification does not apply |

Unknown values MUST remain null.

### 8.5 Location Visibility Values

| Value | Description |
| --- | --- |
| public | Approved for public display |
| registration_only | Location provided through registration |
| restricted | Internal or restricted information |

Private residential addresses MUST NOT be published without an approved privacy and safety review.

Private meeting links, access codes and participant credentials MUST NOT be published.

Physical events MUST have sufficient verified location information before publication.

Exceptions require authorized human review.

### 8.6 Geographic Coordinate Rules

Latitude MUST be between -90 and 90.

Longitude MUST be between -180 and 180.

Coordinates MUST correspond to the verified event location.

Agents MUST NOT invent geographic coordinates.

Coordinates SHOULD be generated or verified through an approved geocoding service.

---

## 9. Event Pricing Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| pricing_type | Enum | P | General event pricing classification |
| currency_code | String | C | ISO 4217 currency code |
| minimum_price | Decimal | C | Lowest applicable confirmed price |
| maximum_price | Decimal | O | Highest applicable confirmed price |
| adult_price | Decimal | O | Confirmed adult admission price |
| child_price | Decimal | O | Confirmed child admission price |
| family_price | Decimal | O | Confirmed family admission price |
| price_unit | Enum | C | Unit to which the price applies |
| mandatory_fees | Decimal | O | Additional required fees |
| fees_included | Boolean | O | Whether listed prices include fees |
| tax_included | Boolean | O | Whether listed prices include tax |
| free_eligibility | Text | C | Conditions for free participation |
| pricing_notes | Text | O | Additional pricing information |
| pricing_url | URL | O | Official pricing information page |
| price_last_verified_at | DateTime | C | Most recent pricing verification |

### 9.1 Pricing Type Values

| Value | Description |
| --- | --- |
| free | No mandatory participation cost |
| paid | Payment is required |
| mixed | Both free and paid participation options |
| donation | Donation-based participation |
| pay_what_you_can | Participant determines payment amount |
| unknown | Pricing has not been confirmed |

### 9.2 Currency Rules

Currency codes MUST use ISO 4217 standards.

Examples:

- CAD
- USD
- GBP
- EUR
- AUD

Toronto event prices will normally use CAD.

Agents MUST NOT assume the currency based solely on the dollar symbol.

Prices MUST be stored in their original confirmed currency.

Currency conversions MAY be displayed separately but MUST NOT overwrite original pricing.

### 9.3 Price Unit Values

| Value | Description |
| --- | --- |
| per_person | Price for one participant |
| per_child | Price for one child |
| per_adult | Price for one adult |
| per_family | Price for a family |
| per_group | Price for a group |
| per_session | Price for one session |
| per_day | Price for one day |
| per_week | Price for one week |
| per_program | Price for the complete program |

### 9.4 Free Event Rules

An event MUST NOT be classified as free unless the required cost of participation is confirmed.

The following MUST be considered:

- Admission charges
- Mandatory registration fees
- Required material fees
- Mandatory booking fees
- Required venue admission
- Mandatory accompanying adult admission

Examples:

- Free workshop requiring paid museum admission MUST NOT be classified as entirely free.

- Free admission for children with mandatory paid adult admission SHOULD be classified as mixed.

- Free registration with a mandatory participation fee MUST NOT be classified as free.

- Optional purchases do not automatically prevent an otherwise free event from being classified as free.

- A genuinely optional donation MAY qualify as free participation, subject to approved policy.

Unknown pricing MUST NOT be represented as zero.

Events with unknown pricing MUST NOT appea on the Free Events page.

### 9.5 Pricing Validation

All monetary values MUST be non-negative.

Maximum price MUST NOT be less than minimum price when both refer to the same pricing basis.

A price of zero MUST represent a confirmed zero-cost amount.

Unknown amounts MUST remain null.

Agents MUST retain any conditions associated with promotional or discounted prices.

---

## 10. Registration and Availability Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| registration_required | Boolean | P | Whether registration is required |
| registration_status | Enum | P | Current registration status |
| registration_url | URL | C | Official registration page |
| registration_open_date | DateTime | O | Registration opening date |
| registration_close_date | DateTime | O | Registration closing date |
| ticket_url | URL | C | Official ticket purchase page |
| capacity | Integer | O | Confirmed maximum attendance |
| availability_status | Enum | P | Current event availability |
| walk_ins_allowed | Boolean | O | Whether walk-ins are permitted |
| waitlist_available | Boolean | O | Whether a waitlist exists |
| registration_notes | Text | O | Additional registration instructions |
| availability_checked_at | DateTime | C | Last availability check |

### 10.1 Registration Status Values

| Value | Description |
| --- | --- |
| not_required | Registration is not required |
| not_yet_open | Registration has not opened |
| open | Registration is open |
| closed | Registration has closed |
| waitlist | Registration is through a waitlist |
| unknown | Registration status is not confirmed |

### 10.2 Availability Status Values

| Value | Description |
| --- | --- |
| available | Availability is confirmed |
| limited | Limited availability is confirmed |
| sold_out | Tickets are sold out |
| full | Participant capacity has been reached |
| waitlist | Waitlist participation is available |
| unavailable | Participation is unavailable |
| unknown | Current availability is not confirmed |

### 10.3 Registration Rules

Agents MUST:

- Use official or authorized registration links.
- Confirm the relationship between the registration platform and the event organizer.
- Record the date of the availability check.
- Identify applicable registration restrictions.

Agents MUST NOT:

- Register participants without authorization.
- Purchase tickets.
- Collect payment information.
- Create accounts on behalf of families.
- Guarantee availability.
- Collect children's registration information.

Availability MUST NOT be described as confirme unless supported by current evidence.

If registration is required but the registratio method cannot be verified, the event MUST be held or escalated.

---

## 11. Event Organizer Fields

Organizer information SHOULD be maintained in a separate organizer repository.

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| organizer_id | UUID | R | Unique organizer identifier |
| organizer_name | String | P | Official organizer name |
| organizer_type | Enum | O | Type of organization |
| organizer_website | URL | O | Official organizer website |
| organizer_email | Email | O | Public organizational email |
| organizer_phone | String | O | Public organizational phone number |
| organizer_social_url | URL | O | Authenticated official social account |
| organizer_verification_status | Enum | P | Organizer verification outcome |
| organizer_source_id | UUID | C | Supporting approved source |
| organizer_last_verified_at | DateTime | C | Last organizer verification |
| organizer_notes | Text | O | Internal organizer information |

### 11.1 Organizer Type Values

Proposed organizer types include:

- government
- public_library
- educational_institution
- museum
- cultural_organization
- nonprofit
- charity
- faith_based_organization
- community_organization
- commercial_business
- recreation_organization
- independent_organizer
- other
- unknown

### 11.2 Organizer Verification Status Values

| Value | Description |
| --- | --- |
| not_reviewed | Organizer has not been assessed |
| pending | Verification is in progress |
| verified | Organizer identity is confirmed |
| unable_to_verify | Identity cannot currently be confirmed |
| rejected | Organizer failed applicable verification |
| suspended | Previously accepted organizer requires review |

### 11.3 Organizer Rules

Agents MUST distinguish between:

- Event organizer
- Event venue
- Event sponsor
- Ticketing provider
- Event listing publisher
- Event submission contact

These entities MUST NOT automatically be treated as the same organization.

Organizer information MUST be verified using appropriate source evidence.

Only approved public organizational contact information MAY be displayed on the website.

Private submission contact information MUST remain internal.

---

## 12. Family-Friendly and Accessibility Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| age_groups | Array | P | Approved applicable age groups |
| minimum_age | Integer | O | Confirmed minimum participant age |
| maximum_age | Integer | O | Confirmed maximum participant age |
| adult_supervision_required | Boolean | O | Whether adult supervision is required |
| drop_off_allowed | Boolean | O | Whether children may attend independently |
| family_friendly_status | Enum | P | Family-friendly assessment outcome |
| family_friendly_notes | Text | C | Internal assessment rationale |
| accessibility_status | Enum | O | Availability of accessibility information |
| wheelchair_accessible | Boolean | O | Confirmed wheelchair accessibility |
| sensory_friendly | Boolean | O | Confirmed sensory-friendly accommodations |
| accessible_washrooms | Boolean | O | Confirmed accessible washrooms |
| stroller_accessible | Boolean | O | Confirmed stroller accessibility |
| service_animals_allowed | Boolean | O | Published service animal information |
| accessibility_notes | Text | O | Additional accessibility details |
| accessibility_source_url | URL | C | Supporting accessibility information |
| participation_requirements | Text | O | Confirmed participation requirements |
| content_advisories | Array | O | Verified relevant content advisories |
| safety_notes | Text | O | Verified public safety information |

### 12.1 Family-Friendly Status Values

| Value | Description |
| --- | --- |
| not_assessed | Assessment has not started |
| pending | Assessment is in progress |
| meets_standards | Event meets approved FEG standards |
| requires_review | Human assessment is required |
| does_not_meet_standards | Event fails approved FEG standards |

The criteria for these decisions MUST come from FAMILY_FRIENDLY_DEFINITION.md.

Agents MUST NOT independently redefine what constitutes a family-friendly event.

### 12.2 Age Restriction Rules

Minimum and maximum ages MUST be based on verified organizer information.

A minimum age MUST NOT exceed the maximum age.

Age restrictions MUST be distinguished from general age suitability recommendations.

An event recommended for a particular age group may not necessarily prohibit attendance by other age groups.

### 12.3 Accessibility Status Values

| Value | Description |
| --- | --- |
| confirmed | Accessibility information is verified |
| partial | Some accessibility information is available |
| not_provided | Organizer has not provided information |
| unknown | Accessibility information has not been checked |

### 12.4 Accessibility Rules

Agents MUST NOT assume accessibility features based on the type of venue or organization.

Unknown accessibility information MUST remain null.

An event MUST NOT be described as sensory-friendly, wheelchair-accessible or special-needs-friendly without supporting evidence.

Specific accessibility features SHOULD be displayed rather than unsupported general assurances.

Family-friendly approval MUST NOT be presented as a guarantee of participant safety.

---

## 13. Event Source and Evidence Fields

Every event MUST have a traceable source record.

An event MAY be associated with multiple sources.

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| event_source_id | UUID | R | Unique event-source association |
| event_id | UUID | R | Associated event identifier |
| source_id | UUID | R | Reference to central source repository |
| source_url | URL | R | Exact event listing URL |
| external_event_id | String | O | Source-specific event identifier |
| source_tier | Enum | C | Reliability tier at time of assessment |
| evidence_role | Enum | R | Purpose of the supporting evidence |
| source_accessed_at | DateTime | R | Date and time source was accessed |
| source_updated_at | DateTime | O | Published source update timestamp |
| verified_fields | Array | O | Event fields supported by this source |
| evidence_summary | Text | C | Summary of supporting facts |
| evidence_reference | String | O | Approved internal evidence reference |
| source_conflict_detected | Boolean | R | Whether conflicting information exists |
| source_conflict_notes | Text | C | Details of identified conflicts |
| evidence_status | Enum | R | Current evidence assessment status |

### 13.1 Evidence Role Values

| Value | Description |
| --- | --- |
| discovery | Source used to discover the event |
| primary | Authoritative event evidence |
| supporting | Additional supporting evidence |
| organizer_confirmation | Authenticated organizer confirmation |

### 13.2 Evidence Status Values

| Value | Description |
| --- | --- |
| unreviewed | Evidence has not been assessed |
| accepted | Evidence is accepted for its stated purpose |
| conflicting | Evidence conflicts with other information |
| outdated | Evidence is no longer current |
| rejected | Evidence is unsuitable |
| unavailable | Evidence cannot currently be accessed |

### 13.3 Source Association Rules

Agents MUST follow SOURCE_VERIFICATION_RULES.md when evaluating and using event sources.

Every external source used MUST be associated with the central source repository.

A discovery-only source MUST NOT be represented as primary verification evidence.

Multiple copies of the same original listing MUST NOT be treated as independent confirmation.

Source reliability MUST NOT automatically determine event verification status.

### 13.4 Evidence Traceability

Agents SHOULD identify which source supports each important event field.

Examples:

- Event date
- Event time
- Location
- Pricing
- Registration requirements
- Age restrictions
- Accessibility
- Cancellation status

When a material field changes, the supporting evidence MUST be updated.

Historical evidence MUST be retained according to the approved retention policy.

---

## 14. Event Submission Fields

These fields identify how an event entered the Family Events Guide system.

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| submission_id | UUID | R | Unique submission identifier |
| event_id | UUID | R | Associated event identifier |
| submission_method | Enum | R | Original submission method |
| submitted_at | DateTime | R | Date and time received |
| submitted_by_agent | String | C | Agent responsible for submission |
| submitted_by_user_id | UUID | C | Authorized internal user reference |
| submitter_name | String | O | Name of external submitter |
| submitter_email | Email | O | External submitter contact email |
| submitter_phone | String | O | External submitter contact number |
| submitter_relationship | Enum | O | Relationship to the event |
| submission_consent | Boolean | C | Required submission consent |
| consent_record_id | UUID | C | Reference to recorded consent |
| autoresponder_sent | Boolean | R | Whether acknowledgement was sent |
| autoresponder_sent_at | DateTime | C | Date and time acknowledgement was sent |
| submission_status | Enum | R | Current submission workflow status |
| submission_notes | Text | O | Internal submission information |

### 14.1 Submission Method Values

| Value | Description |
| --- | --- |
| agent_discovery | Event discovered by an OpenClaw agent |
| organizer_submission | Submitted by an event organizer |
| public_submission | Submitted by a member of the public |
| manual_entry | Entered by authorized FEG personnel |
| api_import | Imported through an approved API |
| rss_import | Imported through an approved RSS feed |
| calendar_import | Imported through an approved calendar feed |
| other_approved_import | Other authorized import method |

### 14.2 Submitter Relationship Values

- organizer
- organizer_representative
- venue_representative
- community_member
- parent_or_guardian
- other
- unknown

### 14.3 Submission Rules

Submission of an event does not constitute approval of the event.

An event submitted directly by an organizer MUST still undergo verification.

Agents MUST NOT assume that a submitter is authorized to represent an organization.

Personal submitter information MUST remain separate from public event information.

Multiple submissions MAY refer to the same central event record.

### 14.4 Autoresponder Rules

The autoresponder_sent field MUST initially be false.

The field MUST only be updated to true after the approved messaging system confirms that the acknowledgement was sent.

A sent acknowledgement does not establish successful delivery or event approval.

Automated acknowledgements MUST use approved templates and authorized messaging workflows.

Agents MUST NOT send unauthorized messages.

---

## 15. Event Workflow and Status Fields

The event workflow MUST maintain separate status fields for different operational purposes.

A single status field MUST NOT be used to represent every aspect of an event.

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| submission_status | Enum | R | Submission processing status |
| verification_status | Enum | R | Event verification status |
| family_friendly_status | Enum | R | Family-friendly assessment status |
| quality_assurance_status | Enum | R | Quality review status |
| publication_status | Enum | R | Website publication status |
| event_status | Enum | R | Real-world event status |
| risk_score | Integer | O | Internal assessed risk score |
| risk_level | Enum | R | Internal risk classification |
| hold_reason | Text | C | Reason processing is on hold |
| rejection_reason | Text | C | Reason the event was rejected |
| internal_notes | Text | O | Internal operational notes |

### 15.1 Submission Status Values

The initial submission workflow uses:

| Value | Description |
| --- | --- |
| new | Newly received event |
| needs_review | Requires initial review |
| missing_info | Required information is missing |
| verification_pending | Event verification is in progress |
| approved | Approved for the next authorized stage |
| rejected | Submission has been rejected |
| published | Associated event has been published |

These values preserve the existing proposed FEG submission workflow.

Submission approval MUST NOT bypass separate verification or publication requirements.

### 15.2 Verification Status Values

| Value | Description |
| --- | --- |
| not_started | Verification has not started |
| pending | Verification is in progress |
| missing_information | Required information is missing |
| conflicting_information | Material information conflicts |
| verified | Event meets approved verification rules |
| unable_to_verify | Event cannot currently be verified |
| failed | Event failed verification |
| re_verification_required | Previously verified event requires review |

### 15.3 Quality Assurance Status Values

| Value | Description |
| --- | --- |
| not_started | Quality review has not started |
| pending | Quality review is in progress |
| passed | Event passed quality review |
| corrections_required | Corrections are required |
| failed | Event failed quality review |

### 15.4 Publication Status Values

| Value | Description |
| --- | --- |
| draft | Internal event record |
| on_hold | Publication is temporarily blocked |
| pending_approval | Awaiting publication approval |
| approved | Approved for publication |
| scheduled | Approved for scheduled publication |
| published | Event is publicly available |
| unpublished | Event has been removed from public display |
| archived | Event is retained as a historical record |

### 15.5 Event Status Values

| Value | Description |
| --- | --- |
| unknown | Real-world status has not been confirmed |
| scheduled | Organizer has scheduled the event |
| postponed | Organizer has postponed the event |
| rescheduled | Organizer has announced a replacement schedule |
| cancelled | Organizer has cancelled the event |
| completed | Event is confirmed to have concluded |

Event status describes the real-world event.

Publication status describes the FEG website record.

A cancelled event MAY remain published with a clearly visible cancellation notice.

A published event is not necessarily still available for registration.

### 15.6 Default Record Values

New event records MUST begin with:

    submission_status: new
    verification_status: not_started
    family_friendly_status: not_assessed
    quality_assurance_status: not_started
    publication_status: draft
    event_status: unknown
    risk_level: unassessed
    risk_score: null

The applicable submission record MUST also begin with:

    autoresponder_sent: false

Agents MUST NOT initialize new records as verified, approved or published.

### 15.7 Status Management Rules

Agents MUST only update statuses within their approved operational responsibilities.

An agent MUST NOT mark an event as verified unless the applicable verification rules have been satisfied.

An agent MUST NOT approve its own work where independent review is required.

An agent MUST NOT mark an event as published until the approved website integration confirms successful publication.

Material changes MUST trigger reassessment of the affected verification and approval decisions.

---

## 16. Risk Assessment Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| risk_score | Integer | O | Calculated internal risk score |
| risk_level | Enum | R | Current risk classification |
| risk_factors | Array | O | Identified risk factors |
| risk_assessment_notes | Text | C | Explanation of identified concerns |
| risk_assessed_at | DateTime | C | Date and time of assessment |
| risk_assessed_by | String | C | Agent or reviewer responsible |
| escalation_required | Boolean | R | Whether escalation is required |
| escalation_reason | Text | C | Reason for escalation |
| risk_policy_version | String | C | Version of applied risk policy |

### 16.1 Risk Level Values

| Value | Description |
| --- | --- |
| unassessed | Risk assessment has not occurred |
| low | Limited identified concerns |
| medium | Additional review is required |
| high | Significant unresolved concerns |
| critical | Immediate hold and escalation required |

### 16.2 Potential Risk Factors

Potential risk factors include:

- Unverified organizer identity
- Suspicious registration links
- Conflicting event information
- Misleading pricing
- Missing event location
- Unclear age restrictions
- Inappropriate event content
- Privacy concerns
- Suspected fraudulent activity
- Unresolved source credibility concerns
- Unauthorized image use
- Unclear supervision requirements

### 16.3 Risk Scoring Rules

The proposed risk score range is 0 to 100.

A higher score represents greater assessed risk.

Risk scores MUST be calculated using an approved risk assessment methodology.

Agents MUST NOT independently assign numerical weights or risk thresholds.

Until a risk assessment methodology is approved, risk_score MUST remain null.

A missing risk score MUST NOT be interpreted as zero risk.

High and critical risks MUST block publication pending authorized human review.

A low risk score does not guarantee safety or automatically approve an event.

---

## 17. Publication and Website Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| publication_status | Enum | R | Current publication status |
| publication_approved_by | String | C | Authorized approving reviewer |
| publication_approved_at | DateTime | C | Date and time of approval |
| approved_record_version | Integer | C | Exact approved record version |
| scheduled_publish_at | DateTime | O | Scheduled publication timestamp |
| published_at | DateTime | C | Actual publication timestamp |
| published_url | URL | C | Public FEG event page |
| cms_event_id | String | O | Website CMS record identifier |
| seo_title | String | O | Approved search engine title |
| seo_description | Text | O | Approved search engine description |
| featured_event | Boolean | O | Approved featured placement |
| sponsored_event | Boolean | O | Whether placement is sponsored |
| sponsorship_disclosure | Text | C | Required sponsorship disclosure |
| newsletter_eligible | Boolean | O | Eligibility for newsletter inclusion |
| last_synced_at | DateTime | O | Last successful website synchronization |
| unpublished_at | DateTime | C | Date and time removed from publication |
| unpublish_reason | Text | C | Reason for removal |

### 17.1 Publication Requirements

Before an event may be published, the system MUST confirm that:

- All publication-required fields are complete.
- Applicable conditional fields are complete.
- The event organizer is verified.
- Required source evidence is available.
- Event verification has been completed.
- Family-friendly standards have been satisfied.
- Quality assurance has been completed.
- Material conflicts have been resolved.
- Required risk assessment has been completed.
- No unresolved publication-blocking risks exist.
- Image permissions have been confirmed where applicable.
- Required publication approval has been obtained.
- Approval applies to the current record version.

Agents MUST NOT bypass these requirements.

### 17.2 Website Synchronization

The central event repository MUST remain the authoritative internal event record.

Website synchronization MUST use approved integration methods.

Failed synchronization MUST be recorded.

Agents MUST NOT report successful publication unless the website integration confirms it.

Repeated synchronization attempts MUST NOT create duplicate website event records.

### 17.3 Featured and Sponsored Events

Featured and sponsored placements MUST be managed separately from event verification.

Payment or sponsorship MUST NOT:

- Override family-friendly standards.
- Override source verification requirements.
- Override event verification requirements.
- Remove publication restrictions.
- Influence safety assessment results.

Sponsored content MUST include appropriate disclosure under approved advertising policies.

Agents MUST NOT independently create paid placements or financial commitments.

### 17.4 Newsletter Eligibility

An event MUST NOT automatically become eligible for newsletter inclusion simply because it has been published.

Newsletter eligibility SHOULD consider:

- Current publication status
- Event date
- Event availability
- Applicable market
- Current verification status
- Newsletter content requirements
- Approved sponsorship arrangements

Newsletter eligibility MUST NOT authorize an agent to send a newsletter.

---

## 18. Website Filtering and Display Rules

Website pages SHOULD use filters applied to the central event and occurrence records.

Separate copies of events MUST NOT be created for different website pages.

### 18.1 Proposed Website Filter Mapping

| Website Page | Primary Filter |
| --- | --- |
| Events Directory | Eligible published events |
| Event Details | event_id or event_slug |
| Today | Occurrences overlapping the current local date |
| Tomorrow | Occurrences overlapping the next local date |
| This Weekend | Occurrences overlapping the approved weekend range |
| Free Events | Confirmed free participation |
| Winter Activities | Approved winter classification |
| Summer Activities | Approved summer classification |
| Arts & Crafts | Approved category or tag |
| STEM & Learning | Approved category or tag |
| Outdoor Activities | Approved category and location classification |
| Indoor Fun | Approved category and location classification |
| Festivals | Approved category |
| Museums & Attractions | Approved category or venue classification |
| Camps | Approved category |
| Calendar | Eligible published event occurrences |

### 18.2 Derived Fields

The following values SHOULD be calculated from approved event information:

- is_today
- is_tomorrow
- is_this_weekend
- is_upcoming
- is_past
- is_free
- is_registration_open
- is_available
- is_cancelled

Derived fields MUST NOT be treated as independent sources of truth.

If derived values are cached, the system MUST refresh them when underlying information changes.

### 18.3 Local Date Rules

Date-based pages MUST use the applicable market's local time zone.

For Toronto:

    America/Toronto

Multi-day events SHOULD appear on each applicable date within their confirmed occurrence range.

The proposed Toronto weekend range is Saturday through Sunday.

Inclusion of Friday evening requires a separate approved editorial rule.

Weekend definitions MUST be configurable for future markets.

### 18.4 Seasonal Classification

Seasonal classifications MUST be configurable by market.

Agents MUST NOT assume that winter and summer occur during the same months worldwide.

Seasonal activity classifications SHOULD consider both the nature of the event and its schedule.

### 18.5 Past and Cancelled Events

Past events SHOULD be excluded from upcoming event listings.

Cancelled events MUST NOT appear as active available events.

A cancelled event detail page MAY remain accessible with a clear cancellation notice.

Historical event records MUST be retained according to the approved retention policy.

---

## 19. Duplicate Detection Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| duplicate_status | Enum | R | Current duplicate assessment |
| duplicate_of_event_id | UUID | C | Reference to canonical event |
| duplicate_match_score | Decimal | O | Approved similarity score |
| duplicate_match_reasons | Array | O | Reasons for potential match |
| duplicate_checked_at | DateTime | C | Last duplicate assessment |
| duplicate_reviewed_by | String | O | Authorized duplicate reviewer |
| canonical_event_id | UUID | C | Surviving event after approved merge |

### 19.1 Duplicate Status Values

| Value | Description |
| --- | --- |
| not_checked | Duplicate assessment has not occurred |
| unique | No duplicate identified |
| possible_duplicate | Potential duplicate requires review |
| confirmed_duplicate | Duplicate has been confirmed |
| merged | Duplicate information has been reconciled |

### 19.2 Duplicate Detection Criteria

Potential duplicates SHOULD be identified using:

- Normalized event title
- Organizer identity
- Venue identity
- Event location
- Event dates and times
- Official event URL
- External event identifiers
- Registration URL
- Event series information

Agents MUST NOT rely on event title alone.

Two events with the same title MAY be different events.

Two listings with different titles MAY refer to the same event.

### 19.3 Duplicate Management Rules

Agents MUST check for existing events before creating additional publishable records.

Potential duplicates MUST be reviewed before publication.

Confirmed duplicate submissions SHOULD be linked to the existing canonical event.

Agents MUST NOT delete duplicate records or merge verified records without authorization.

Source evidence and submission history MUST be preserved during approved merges.

Recurring occurrences MUST NOT automatically be treated as duplicate events.

---

## 20. Event Maintenance and Freshness Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| first_discovered_at | DateTime | R | Initial discovery or receipt timestamp |
| last_source_check_at | DateTime | O | Most recent source check |
| last_verified_at | DateTime | C | Most recent successful verification |
| next_verification_at | DateTime | O | Scheduled verification date |
| last_availability_check_at | DateTime | O | Last availability check |
| last_material_change_at | DateTime | O | Most recent material change |
| re_verification_required | Boolean | R | Whether verification must be repeated |
| source_unavailable | Boolean | O | Whether source is currently unavailable |
| freshness_status | Enum | R | Current information freshness |
| archive_eligible_at | DateTime | O | Date eligible for archival |
| archived_at | DateTime | C | Actual archival timestamp |

### 20.1 Freshness Status Values

| Value | Description |
| --- | --- |
| not_checked | Freshness has not been assessed |
| current | Information meets approved freshness rules |
| review_due | Scheduled review is due |
| outdated | Information exceeds approved freshness limits |
| source_unavailable | Supporting source cannot be accessed |

### 20.2 Material Changes

Material changes include:

- Event date changes
- Event time changes
- Venue changes
- Organizer changes
- Pricing changes
- Registration requirement changes
- Age restriction changes
- Cancellation
- Postponement
- Changes affecting family-friendly suitability
- Changes affecting source credibility

Material changes MUST trigger the applicable re-verification workflow.

Previously approved information MUST NOT be silently overwritten.

### 20.3 Event Expiration

An event occurrence is considered past when its confirmed local schedule has ended.

The passage of the scheduled end time does not independently prove that the event occurred.

Past-event filtering SHOULD be calculated from the confirmed schedule.

The completed status MUST NOT be assigned solely because the scheduled date has passed.

### 20.4 Re-verification Frequency

Event re-verification frequency MUST be established in EVENT_VERIFICATION_RULES.md or another approved maintenance policy.

Source reassessment intervals defined in SOURCE_VERIFICATION_RULES.md MUST NOT be used as a substitute for event freshness rules.

---

## 21. Audit and Record Management Fields

| Field Name | Data Type | Requirement | Description |
| --- | --- | --- | --- |
| created_at | DateTime | R | Record creation timestamp |
| created_by | String | R | Agent or user creating the record |
| updated_at | DateTime | R | Most recent update timestamp |
| updated_by | String | R | Agent or user responsible for update |
| record_version | Integer | R | Current record version |
| change_reason | Text | C | Reason for a material change |
| reviewed_by | String | O | Assigned human reviewer |
| reviewed_at | DateTime | C | Review completion timestamp |
| archived_at | DateTime | C | Archival timestamp |
| retention_policy_id | String | O | Applicable retention policy |

### 21.1 Change History

Every material change MUST be recorded in an audit history.

The audit history SHOULD contain:

- Unique change identifier
- Event identifier
- Previous record version
- New record version
- Field changed
- Previous value
- New value
- Date and time of change
- Agent or user responsible
- Reason for change
- Supporting source evidence
- Required approval information

Agents MUST NOT modify or delete audit history without authorized administrative action.

### 21.2 Timestamp Rules

System-generated timestamps MUST be stored in UTC using ISO 8601 format.

Example:

    2026-12-01T19:30:00Z

Local event dates and times MUST be retained with their applicable time zones.

Agents MUST NOT confuse:

- Event occurrence time
- Event discovery time
- Source access time
- Verification time
- Publication time
- Record update time

### 21.3 Record Version Rules

New event records MUST begin with:

    record_version: 1

Material event record changes MUST create a new record version.

Publication approval MUST be associated with the specific approved record version.

Agents MUST NOT apply an earlier approval to materially changed information.

---

## 22. Data Visibility and Privacy

All event fields MUST be classified according to their permitted visibility.

### 22.1 Public Information

Public information MAY include:

- Event title
- Approved event descriptions
- Event dates and times
- Approved venue information
- Approved geographic information
- Pricing
- Registration information
- Approved categories
- Approved age groups
- Verified accessibility information
- Public organizer information
- Official event links
- Approved event images
- Event cancellation notices
- Sponsorship disclosures

Public information MUST satisfy the applicable verification and publication requirements.

### 22.2 Internal Information

Internal information includes:

- Risk scores
- Risk assessment notes
- Internal verification notes
- Rejection reasons
- Duplicate assessment records
- Agent identifiers
- Human reviewer information
- Internal source evidence
- Audit history
- Internal workflow statuses
- Unpublished event information
- Escalation records

Internal information MUST NOT be exposed through public website pages or public APIs.

### 22.3 Restricted Information

Restricted information includes:

- Private submitter contact details
- Consent records
- Private communications
- Restricted location information
- Private registration access details
- Sensitive supporting evidence

Restricted information MUST only be accessible to authorized personnel and approved systems.

### 22.4 Prohibited Information

The event repository MUST NOT store:

- Children's personal information
- Participant medical information
- Payment card details
- Banking information
- Passwords
- API keys
- Authentication tokens
- Unnecessary sensitive personal information

Credentials required by integrations MUST be maintained through approved secure credential management systems.

### 22.5 Retention and Deletion

Personal information MUST be retained only for approved operational and legal purposes.

Retention periods MUST be established through an approved data retention policy.

Agents MUST NOT independently establish retention periods or delete restricted records.

Public website integrations MUST use an explicit allowlist of publishable fields.

---

## 23. Agent Responsibilities and Field Ownership

Agents MUST only create or update fields within their approved responsibilities.

The following assignments represent proposed functional responsibilities.

Actual agent names and permissions will be defined in the approved OpenClaw architecture.

### 23.1 Event Discovery Function

Permitted responsibilities:

- Identify potential events.
- Create draft event records.
- Record discovery sources.
- Collect initial factual information.
- Identify potential duplicates.
- Flag missing information.

MUST NOT:

- Approve events.
- Mark events as verified.
- Approve sources.
- Publish events.

### 23.2 Source Verification Function

Permitted responsibilities:

- Evaluate source credibility.
- Recommend source classifications.
- Record source assessment evidence.
- Identify source-related risks.
- Recommend source suspension or reassessment.

MUST NOT:

- Independently approve new sources.
- Override event verification decisions.
- Publish events.

### 23.3 Event Verification Function

Permitted responsibilities:

- Verify event details.
- Record supporting evidence.
- Identify conflicting information.
- Update authorized verification fields.
- Recommend verification outcomes.
- Request human review.

MUST NOT:

- Override source restrictions.
- Independently approve publication.
- Invent missing event details.

### 23.4 Family-Friendly Assessment Function

Permitted responsibilities:

- Assess event suitability.
- Apply approved age group definitions.
- Identify family-friendly concerns.
- Record assessment rationale.
- Recommend suitability outcomes.

MUST NOT:

- Redefine family-friendly standards.
- Override verification failures.
- Independently approve publication.

### 23.5 Content Preparation Function

Permitted responsibilities:

- Prepare event summaries.
- Prepare original descriptions.
- Apply approved formatting.
- Prepare SEO information.
- Prepare image alt text.
- Suggest approved categories and tags.

MUST NOT:

- Change verified factual information without review.
- Add unsupported promotional claims.
- Publish unauthorized content.

### 23.6 Quality Assurance Function

Permitted responsibilities:

- Validate required fields.
- Check data formatting.
- Check duplicate status.
- Review evidence completeness.
- Check content consistency.
- Identify publication blockers.
- Recommend quality assurance outcomes.

MUST NOT:

- Ignore unresolved verification concerns.
- Approve exceptions to FEG policy.
- Bypass required human approval.

### 23.7 Publication Function

Permitted responsibilities:

- Prepare approved records for website integration.
- Synchronize authorized event records.
- Confirm publication results.
- Record publication timestamps and URLs.
- Apply approved publication updates.

MUST NOT:

- Publish unapproved records.
- Publish restricted information.
- Modify verified facts without authorization.
- Override publication blockers.

### 23.8 Event Maintenance Function

Permitted responsibilities:

- Monitor approved event sources.
- Identify material changes.
- Identify cancelled or postponed events.
- Flag outdated information.
- Request re-verification.
- Recommend archival.

MUST NOT:

- Silently overwrite approved information.
- Delete historical records.
- Independently change approval decisions.

### 23.9 Human Reviewer

Authorized human reviewers are responsible for:

- Required approval decisions
- Policy exceptions
- Unresolved verification conflicts
- High-risk event decisions
- Publication authorization
- Material policy changes
- Agent permission changes

Technical permissions MUST enforce these responsibilities wherever possible.

Markdown instructions alone MUST NOT be relied upon as the sole access control.

---

## 24. Recommended Data Relationships

The event repository SHOULD use related records rather than duplicate information across unrelated event entries.

### 24.1 Core Data Entities

| Entity | Purpose |
| --- | --- |
| events | Central event information |
| event_occurrences | Individual event dates and times |
| event_series | Related or recurring event groups |
| organizers | Event organizer information |
| event_organizers | Additional organizer relationships |
| venues | Reusable venue information |
| markets | Approved FEG geographic markets |
| event_markets | Event-to-market associations |
| sources | Central approved source repository |
| event_sources | Event-to-source evidence associations |
| submissions | Event intake and submission history |
| event_categories | Event category associations |
| event_age_groups | Event age group associations |
| event_pricing | Detailed pricing options |
| event_assessments | Verification and assessment records |
| event_publications | Website publication records |
| event_audit_history | Historical record changes |

### 24.2 Relationship Rules

One event MAY have:

- Multiple event occurrences.
- Multiple source records.
- Multiple submissions.
- Multiple approved categories.
- Multiple approved age groups.
- Multiple pricing options.
- Multiple organizers.
- Multiple market associations.
- Multiple assessment records.
- Multiple publication records.
- Multiple audit history records.

One organizer MAY be associated with multiple events.

One venue MAY be associated with multiple event occurrences.

One source MAY provide information about multiple events.

### 24.3 Referential Integrity

All referenced identifiers MUST correspond to valid authorized records.

Agents MUST NOT create invalid references or orphaned association records.

The approved implementation MUST enforce referential integrity wherever possible.

### 24.4 Repeated Field Names

Some field names appear in multiple sections because they are relevant to more than one operational function.

These repeated references MUST NOT create multiple conflicting authoritative fields.

The technical implementation MUST establish one authoritative storage location for each field and relationship.

For example:

- Organizer details belong to organizer records.
- Event dates belong to occurrence records.
- Submission contact information belongs to submission records.
- Publication history belongs to publication records.

Any denormalized or cached copies MUST remain synchronized with their authoritative records.

---

## 25. Event Record Example

The following JSON example represents a fictional event for schema demonstration.

It MUST NOT be treated as a real event, verified source or publishable listing.

The example represents an aggregated view of related records, not a required physical database table.

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "schema_version": "0.1",
  "record_version": 1,
  "event_title": "Example Family Science Workshop",
  "event_slug": null,
  "short_description": "Example hands-on science workshop.",
  "full_description": null,
  "primary_category": null,
  "secondary_categories": [],
  "age_groups": [],
  "event_format": "in_person",
  "official_event_url": null,
  "organizer_id": null,
  "market_id": null,
  "occurrences": [
    {
      "occurrence_id": "550e8400-e29b-41d4-a716-446655440001",
      "start_date": "2027-02-15",
      "end_date": "2027-02-15",
      "start_time": "10:00:00",
      "end_time": "12:00:00",
      "timezone": "America/Toronto",
      "all_day_event": false,
      "time_status": "confirmed",
      "occurrence_status": "scheduled"
    }
  ],
  "location": {
    "venue_id": null,
    "venue_name": null,
    "city": "Toronto",
    "region": "Ontario",
    "country": "Canada",
    "country_code": "CA",
    "location_type": "physical",
    "location_visibility": "public"
  },
  "pricing": {
    "pricing_type": "unknown",
    "currency_code": null,
    "minimum_price": null,
    "maximum_price": null
  },
  "registration": {
    "registration_required": null,
    "registration_status": "unknown",
    "registration_url": null,
    "availability_status": "unknown"
  },
  "accessibility": {
    "accessibility_status": "unknown",
    "wheelchair_accessible": null,
    "sensory_friendly": null
  },
  "workflow": {
    "submission_status": "new",
    "verification_status": "not_started",
    "family_friendly_status": "not_assessed",
    "quality_assurance_status": "not_started",
    "publication_status": "draft",
    "event_status": "unknown",
    "duplicate_status": "not_checked",
    "freshness_status": "not_checked",
    "risk_level": "unassessed",
    "risk_score": null,
    "escalation_required": false,
    "re_verification_required": false
  },
  "sources": [],
  "created_at": "2026-12-01T19:00:00Z",
  "created_by": "example_agent",
  "updated_at": "2026-12-01T19:00:00Z",
  "updated_by": "example_agent"
}
```

This example intentionally contains incomplete publication-required fields.

It demonstrates how a draft record may exist before verification and approval.

---

## 26. Mandatory Data Validation Rules

Before an event advances to publication, the system MUST validate the following.

### 26.1 Structural Validation

- Required fields are present.
- Field names match the approved schema.
- Field values use the correct data types.
- Enum values belong to approved lists.
- Referenced records exist.
- URLs are valid and appropriately authorized.
- Dates and times use approved formats.
- Geographic values are consistent.

### 26.2 Content Validation

- Event title accurately represents the event.
- Event descriptions contain verified information.
- Categories use approved values.
- Age groups use approved values.
- Pricing is accurately represented.
- Registration requirements are documented.
- Location information is sufficiently complete.
- Accessibility claims have supporting evidence.
- Image permissions are confirmed where applicable.

### 26.3 Workflow Validation

- Source requirements are satisfied.
- Event verification is complete.
- Family-friendly assessment is complete.
- Duplicate assessment is complete.
- Quality assurance has passed.
- Required risk assessment is complete.
- Required approvals are present.
- Approval matches the current record version.
- No unresolved publication blockers exist.

### 26.4 Privacy Validation

- Restricted fields are excluded from public output.
- Private contact information is protected.
- No prohibited personal information is stored.
- Required consent records are available.
- Public output uses approved field mappings.

### 26.5 Validation Failure

If validation fails, the agent MUST:

1. Identify the affected fields.
2. Record the validation errors.
3. Prevent the affected workflow transition.
4. Recommend the required corrections.
5. Escalate when human review is required.

Agents MUST NOT fabricate information to satisfy validation requirements.

---

## 27. International Expansion Requirements

The event data schema MUST support future FEG markets without requiring separate incompatible data structures.

The schema MUST accommodate:

- Multiple countries
- Multiple regions
- Multiple cities
- Multiple languages
- Multiple currencies
- Multiple time zones
- Different address formats
- Different postal code formats
- Different weekend definitions
- Different seasonal patterns
- Different accessibility terminology
- Applicable local privacy requirements

### 27.1 Market-Specific Configuration

Market-specific settings SHOULD be maintained separately from the central event schema.

Examples include:

- Default language
- Default currency
- Default time zone
- Geographic boundaries
- Weekend definition
- Seasonal definitions
- Approved local sources
- Applicable local policies
- Local website display formats

Agents MUST NOT hard-code Toronto-specific values into the worldwide event schema.

### 27.2 Multilingual Content

The implementation SHOULD support translated event content when required.

Translated records MUST remain associated with the original event_id.

Translations MUST NOT create duplicate independent event records.

Translations MUST preserve verified factual information.

Agents MUST NOT translate or modify official names in a misleading manner.

---

## 28. Approval and Change Management

This document requires FEG management and technical approval before implementation.

Approval is required for:

- Event field definitions
- Required field classifications
- Data types
- Approved enum values
- Event status workflows
- Risk assessment methodology
- Publication requirements
- Agent field permissions
- Database relationships
- Website integration mappings
- Data retention requirements
- Privacy and visibility classifications

Schema changes MUST be version-controlled.

Changes affecting existing records MUST include an approved migration or compatibility plan.

Agents MUST use the currently approved schema version.

Agents MUST NOT independently:

- Add new database fields.
- Remove existing fields.
- Rename approved fields.
- Create new enum values.
- Change data types.
- Change validation requirements.
- Modify database relationships.
- Expand their own access permissions.

Proposed schema changes MUST be submitted for authorized human review.

---


