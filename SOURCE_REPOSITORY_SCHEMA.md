# SOURCE_REPOSITORY_SCHEMA.md

Version 1.0

Last updated: 2026-12-17

Owner: Family Events Guide


## 1. Purpose

This document defines the standard data structure for the Family Events Guide Central Source Repository.

The repository serves as the central reference for all event information sources researched, assessed, approved, restricted or rejected by FEG.

The repository is intended to:

- Maintain a centralized inventory of event sources.
- Prevent duplicate source research.
- Record source credibility and reliability.
- Maintain source approval records.
- Document permitted collection methods.
- Support event discovery and verification.
- Track source availability and reliability.
- Support expansion into additional cities.
- Maintain accountability and auditability.

All applicable OpenClaw agents MUST use the central repository rather than maintaining independent authoritative source lists.

This document defines a logical data structure and does not require a specific database technology.

---

## 2. Related Knowledge Documents

This document MUST be used in conjunction with the approved versions of:

| Document | Purpose |
| --- | --- |
| FEG_MASTER_RULES.md | Overall governance |
| SOURCE_VERIFICATION_RULES.md | Source assessment and approval |
| EVENT_DATA_SCHEMA.md | Event data structure |
| EVENT_VERIFICATION_RULES.md | Individual event verification |
| AGENT_PERMISSIONS.md | Agent access and authority |
| DATA_PRIVACY_RULES.md | Privacy and data protection |
| HUMAN_ESCALATION_RULES.md | Human review and escalation |

This document MUST NOT override the approved source verification or governance requirements.

---

## 3. Repository Structure

The Central Source Repository SHOULD maintain the following logical record types:

| Record Type | Purpose |
| --- | --- |
| sources | Primary source identification |
| source_endpoints | Individual collection URLs and feeds |
| source_market_assignments | Approved geographic coverage |
| source_assessments | Source verification evidence |
| source_approvals | Human approval decisions |
| source_monitoring | Availability and reliability checks |
| source_audit_log | Historical changes and accountability |

Each source MUST have a unique source identifier.

Related records MUST reference that identifier.

A single source MAY have multiple:

- Collection endpoints
- Geographic market assignments
- Verification assessments
- Approval decisions
- Monitoring records
- Historical audit records

---

## 4. Primary Source Record

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| source_id | UUID | Yes | Unique source identifier |
| source_name | String | Yes | Official source name |
| organization_name | String | Conditional | Organization responsible for the source |
| primary_url | URL | Yes | Primary source website or public reference URL |
| canonical_domain | String | Yes | Normalized website domain |
| source_type | Enum | Yes | Source classification |
| reliability_tier | Enum | Yes | Source reliability classification |
| approval_status | Enum | Yes | Current approval status |
| operational_status | Enum | Yes | Current operational condition |
| description | Text | No | Brief factual description |
| parent_source_id | UUID | No | Related parent source |
| created_at | DateTime | Yes | Record creation timestamp |
| updated_at | DateTime | Yes | Most recent update timestamp |
| created_by | String | Yes | Responsible agent or human |
| updated_by | String | Yes | Most recent modifying agent or human |
| record_version | Integer | Yes | Current record version |
| internal_notes | Text | No | Restricted internal notes |

Newly discovered sources MUST NOT automatically receive an approved status.

Unknown information MUST NOT be fabricated.

---

## 5. Source Type Classification

The proposed source_type values are:

- government
- municipal
- public_library
- museum
- educational_institution
- community_organization
- nonprofit
- religious_organization
- recreation_centre
- commercial_attraction
- event_organizer
- event_venue
- tourism_organization
- festival_organization
- ticketing_platform
- registration_platform
- news_media
- event_directory
- parenting_website
- social_media
- community_calendar
- other
- unknown

Source type describes the nature of the source.

Source type MUST NOT independently determine source reliability or approval status.

For example, a ticketing platform is not automatically authoritative for every event listed on that platform.

---

## 6. Source Reliability Tiers

Reliability tiers MUST follow the approved SOURCE_VERIFICATION_RULES.md.

| Value | Classification |
| --- | --- |
| unassessed | Source assessment has not been completed |
| tier_1 | Primary / Authoritative |
| tier_2 | Secondary / Supporting |
| tier_3 | Discovery Only |
| tier_4 | Untrusted / Restricted |

New sources MUST default to unassessed.

Reliability classification MUST be supported by documented assessment evidence.

A reliability tier does not independently authorize automated collection.

---

## 7. Source Approval Status

| Value | Description |
| --- | --- |
| pending | Awaiting assessment or approval |
| approved | Approved for specifically authorized uses |
| restricted | Limited use permitted under documented conditions |
| suspended | Previously permitted use has been suspended |
| rejected | Source is not approved for operational use |

New sources MUST default to pending.

Only authorized human reviewers MAY approve new sources or authorize changes to their approved scope.

Agents MUST NOT interpret pending status, missing approval information or human silence as permission to use a source operationally.

---

## 8. Source Operational Status

| Value | Description |
| --- | --- |
| unknown | Operational condition has not been established |
| active | Source is operational |
| inactive | Source is no longer actively maintained |
| temporarily_unavailable | Temporary access failure |
| unavailable | Source cannot currently be accessed |
| outdated | Source information is no longer sufficiently current |
| discontinued | Source has permanently ceased operation |

Operational status MUST remain separate from approval status.

An active source is not necessarily approved.

An approved source may become unavailable or outdated.

---

## 9. Source Endpoints

A source MAY contain multiple collection endpoints, such as event calendars, APIs, RSS feeds or individual website sections.

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| endpoint_id | UUID | Yes | Unique endpoint identifier |
| source_id | UUID | Yes | Associated source |
| endpoint_url | URL | Yes | Exact collection URL |
| endpoint_type | Enum | Yes | Type of endpoint |
| collection_method | Enum | Yes | Intended collection method |
| permission_status | Enum | Yes | Collection permission status |
| permitted_uses | Array | Yes | Authorized uses |
| access_restrictions | Text | No | Applicable access limitations |
| permission_evidence_ref | String | Conditional | Evidence supporting permission |
| terms_url | URL | No | Applicable terms of use |
| robots_txt_url | URL | No | Applicable robots.txt location |
| rate_limit | Object | No | Approved collection limits |
| authentication_required | Boolean | Yes | Whether authentication is required |
| credential_reference | String | No | Secure credential reference |
| is_enabled | Boolean | Yes | Whether collection is enabled |
| last_accessed_at | DateTime | No | Most recent authorized access |

### 9.1 Endpoint Types

- website
- event_calendar
- event_listing_page
- api
- rss_feed
- calendar_feed
- social_media_page
- registration_page
- organizer_communication
- other

### 9.2 Collection Methods

- manual_review
- web_browsing
- authorized_web_scraping
- api
- rss
- calendar_feed
- direct_submission
- authorized_integration
- other

### 9.3 Collection Permission Status

- unknown
- permitted
- restricted
- prohibited

New endpoints MUST default to:

- permission_status: unknown
- is_enabled: false

### 9.4 Permitted Uses

- event_discovery
- event_verification
- event_monitoring
- organizer_verification
- registration_verification
- supporting_evidence

Permitted uses MUST remain consistent with the approved source reliability tier.

Collection permissions MUST be evaluated for the specific endpoint and intended method.

Source approval MUST NOT be interpreted as unrestricted collection permission.

The absence of a robots.txt restriction does not independently establish permission.

Credentials, API keys and passwords MUST NOT be stored directly in repository records.

---

## 10. Geographic Market Assignments

Sources MAY serve one or multiple geographic markets.

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| assignment_id | UUID | Yes | Unique assignment identifier |
| source_id | UUID | Yes | Associated source |
| market_id | String | Yes | Approved FEG market identifier |
| country_code | String | Yes | ISO 3166-1 alpha-2 country code |
| region_code | String | No | Applicable subdivision code |
| city_name | String | No | Applicable municipality |
| coverage_type | Enum | Yes | Geographic coverage classification |
| languages | Array | No | Applicable language codes |
| approval_status | Enum | Yes | Market-specific approval status |
| approval_reference | UUID | Conditional | Applicable approval record |
| coverage_notes | Text | No | Geographic limitations |

### 10.1 Geographic Coverage Types

- local
- regional
- provincial
- national
- international
- global
- virtual
- unknown

### 10.2 Toronto Market Example

- market_id: toronto_ca
- country_code: CA
- region_code: CA-ON
- city_name: Toronto
- coverage_type: local

The market identifier is illustrative and MUST match the approved market configuration.

Approval for Toronto MUST NOT automatically authorize use in other FEG markets.

Physical source location and geographic event coverage MUST NOT be treated as the same information.

---

## 11. Source Assessment Records

Each completed source assessment MUST produce a traceable assessment record.

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| assessment_id | UUID | Yes | Unique assessment identifier |
| source_id | UUID | Yes | Associated source |
| assessed_record_version | Integer | Yes | Source version assessed |
| assessment_at | DateTime | Yes | Assessment timestamp |
| assessed_by | String | Yes | Responsible agent or human |
| recommended_tier | Enum | Yes | Recommended reliability tier |
| recommended_status | Enum | Yes | Recommended approval status |
| identity_verified | Boolean | Conditional | Source identity assessment |
| evidence_urls | Array | Conditional | Supporting evidence URLs |
| evidence_summary | Text | Yes | Assessment findings |
| identified_risks | Array | Yes | Documented source concerns |
| identified_restrictions | Array | Yes | Applicable limitations |
| escalation_required | Boolean | Yes | Human escalation requirement |
| assessment_rationale | Text | Yes | Reason for recommendation |
| policy_version | String | Yes | Verification policy version used |

Assessment recommendations MUST NOT be treated as final human approval.

Historical assessments MUST remain traceable.

---

## 12. Source Approval Records

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| approval_id | UUID | Yes | Unique approval identifier |
| source_id | UUID | Yes | Associated source |
| assessment_id | UUID | Yes | Supporting assessment |
| approved_record_version | Integer | Yes | Source version reviewed |
| decision | Enum | Yes | Authorized approval decision |
| reviewed_by | String | Yes | Authorized human reviewer |
| reviewed_at | DateTime | Yes | Decision timestamp |
| approved_market_ids | Array | Yes | Authorized markets |
| approved_endpoint_ids | Array | Yes | Authorized endpoints |
| approved_uses | Array | Yes | Authorized operational uses |
| restrictions | Array | Yes | Applicable restrictions |
| decision_rationale | Text | Yes | Reason for decision |
| expires_at | DateTime | No | Approval expiry, if applicable |
| supersedes_approval_id | UUID | No | Previous approval reference |

Approval decisions MUST follow the approved source approval status values.

Approval records MUST NOT be silently overwritten or deleted.

A source MUST NOT be used beyond the scope of its applicable approval.

---

## 13. Source Monitoring Records

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| monitoring_id | UUID | Yes | Unique monitoring record |
| source_id | UUID | Yes | Associated source |
| endpoint_id | UUID | No | Applicable endpoint |
| checked_at | DateTime | Yes | Monitoring timestamp |
| checked_by | String | Yes | Responsible agent or human |
| access_successful | Boolean | Yes | Whether access succeeded |
| http_status | Integer | No | HTTP response code, if applicable |
| operational_status | Enum | Yes | Observed source condition |
| material_change_detected | Boolean | Yes | Whether a material change occurred |
| change_summary | Text | No | Description of detected changes |
| escalation_required | Boolean | Yes | Whether review is required |
| next_check_at | DateTime | No | Next authorized monitoring check |

The repository SHOULD also provide access to:

- last_assessed_at
- next_assessment_at
- last_successful_access_at
- last_monitoring_check_at
- consecutive_access_failures

These summary values SHOULD be derived from the applicable assessment and monitoring records.

Monitoring and reassessment intervals MUST follow SOURCE_VERIFICATION_RULES.md.

Agents MUST NOT independently invent alternative monitoring schedules.

---

## 14. Agent Access and Permissions

The following represents the proposed repository permission structure.

| Agent / Function | Permitted Responsibility |
| --- | --- |
| Source Research | Discover sources and create pending records |
| Source Verification | Assess sources and recommend classifications |
| Event Discovery | Read and use authorized discovery sources |
| Event Verification | Read and use authorized verification sources |
| Event Maintenance | Read sources and report detected changes |
| Source Monitoring | Record authorized monitoring results |
| Quality Assurance | Review records and identify deficiencies |
| Supervisory Agent | Coordinate tasks and escalate concerns |
| Authorized Human Reviewer | Approve, restrict, suspend or reject sources |
| System Administrator | Manage technical access and repository integrity |

Actual permissions MUST follow AGENT_PERMISSIONS.md.

Agents MUST NOT:

- Approve their own source recommendations.
- Enable unauthorized collection endpoints.
- Override geographic restrictions.
- Modify human approval records.
- Delete historical assessment evidence.
- Bypass collection restrictions.
- Modify repository schema without authorization.

---

## 15. Data Validation Requirements

The repository MUST enforce the following applicable validation requirements:

- Every source_id MUST be unique.
- Every endpoint_id MUST be unique.
- Required fields MUST be populated.
- URLs MUST use valid permitted formats.
- Enumerated values MUST be validated.
- Related records MUST reference valid identifiers.
- Country codes MUST follow ISO 3166-1 alpha-2.
- Subdivision codes SHOULD follow ISO 3166-2.
- Language codes SHOULD follow BCP 47.
- System timestamps MUST use UTC and ISO 8601.
- Record versions MUST be positive integers.
- Unknown values MUST NOT be fabricated.
- Approval scope MUST be validated before use.
- Expired or superseded approvals MUST NOT
  authorize continued collection.

Example timestamp:

    2026-12-17T15:00:00Z

Unknown optional values SHOULD use null.

Empty arrays SHOULD represent confirmed absence of applicable items.

An empty array MUST NOT be interpreted as unrestricted permission.

---

## 16. Duplicate Source Prevention

Before creating a source record, agents MUST check for existing records using:

- Canonical domain
- Normalized source URL
- Source name
- Organization identity
- Existing collection endpoints
- Parent organization relationships

URL normalization SHOULD account for:

- HTTP and HTTPS variations
- Trailing slashes
- Tracking parameters
- Known domain aliases
- Verified redirects

Meaningful query parameters and distinct collection endpoints MUST be preserved.

A shared domain does not automatically establish that two sources are identical.

For example, a municipal website MAY contain multiple departments and event calendars.

Potential duplicates MUST be reviewed before records are merged.

Agents MUST NOT independently delete or merge approved source records without authorization.

---

## 17. Audit and Change History

Material source record changes MUST be auditable.

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| audit_id | UUID | Yes | Unique audit identifier |
| source_id | UUID | Yes | Associated source |
| entity_type | String | Yes | Type of affected record |
| entity_id | UUID | Yes | Identifier of affected record |
| action | String | Yes | Action performed |
| previous_value | Object | No | Previous applicable information |
| new_value | Object | No | Updated applicable information |
| changed_by | String | Yes | Responsible agent or human |
| changed_at | DateTime | Yes | Change timestamp |
| change_reason | Text | Yes | Reason for change |
| approval_reference | UUID | No | Applicable authorization |

Audit history MUST be protected from unauthorized modification.

Sensitive information and credentials MUST NOT be included in audit records.

Retention and authorized deletion MUST follow approved privacy and retention policies.

---

## 18. Source Eligibility for Operational Use

Before using a source for routine automated event collection or verification, the agent or application MUST confirm:

- The source exists in the repository.
- The source has an applicable reliability tier.
- The source has an applicable approval.
- The approval remains valid.
- The intended market is authorized.
- The intended endpoint is authorized.
- The collection method is permitted.
- The intended use is authorized.
- Applicable restrictions are satisfied.
- The endpoint is enabled.
- No unresolved suspension prevents use.

If any mandatory requirement is not satisfied, the affected operational activity MUST stop.

Limited research of pending sources MAY occur only through the authorized source assessment workflow.

Repository eligibility MUST be enforced through technical controls wherever possible.

---

## 19. Example Source Record

The following fictional example demonstrates a newly discovered source awaiting assessment.

It does not represent an approved source.

```json
{
  "source_id": "550e8400-e29b-41d4-a716-446655440000",
  "source_name": "Example Public Library",
  "organization_name": "Example Library Services",
  "primary_url": "https://example.org",
  "canonical_domain": "example.org",
  "source_type": "public_library",
  "reliability_tier": "unassessed",
  "approval_status": "pending",
  "operational_status": "unknown",
  "description": "Potential source of family programs.",
  "parent_source_id": null,
  "created_at": "2026-12-17T15:00:00Z",
  "updated_at": "2026-12-17T15:00:00Z",
  "created_by": "source_research_agent",
  "updated_by": "source_research_agent",
  "record_version": 1,
  "internal_notes": "Awaiting source verification."
}
```

### 19.1 Example Collection Endpoint

```json
{
  "endpoint_id": "550e8400-e29b-41d4-a716-446655440001",
  "source_id": "550e8400-e29b-41d4-a716-446655440000",
  "endpoint_url": "https://example.org/events",
  "endpoint_type": "event_calendar",
  "collection_method": "web_browsing",
  "permission_status": "unknown",
  "permitted_uses": [],
  "access_restrictions": null,
  "permission_evidence_ref": null,
  "terms_url": null,
  "robots_txt_url": null,
  "rate_limit": null,
  "authentication_required": false,
  "credential_reference": null,
  "is_enabled": false,
  "last_accessed_at": null
}
```

These examples are illustrative logical records and MUST NOT be treated as executable database schemas or actual source approvals.

---

## 20. International Expansion

The repository MUST support:

- Multiple countries
- Multiple geographic markets
- Multiple languages
- Multiple regional subdivisions
- Local and international event sources
- Market-specific source approvals
- Market-specific collection restrictions
- Applicable local legal requirements

Expansion into additional cities SHOULD reuse the central repository structure.

Agents MUST NOT create separate authoritative source repositories for each city without authorized architectural approval.

Toronto source approvals MUST NOT automatically transfer to other markets.

---

## 21. Approval and Change Management

This document requires authorized management and technical approval before implementation.

Approval MUST address:

- Required repository fields
- Source classification values
- Approval status values
- Geographic market assignments
- Collection permission structures
- Agent access permissions
- Audit requirements
- Data retention requirements
- Technical validation controls

Approved versions MUST be maintained under version control.

Agents MUST NOT independently modify the approved repository schema.

Changes affecting EVENT_DATA_SCHEMA.md or other dependent documents MUST be reviewed for compatibility.

---



