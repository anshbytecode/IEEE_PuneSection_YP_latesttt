# IEEE vTools Organization & Event Retrieval API
## Implementation Specification for Organization-Specific Historical Event Retrieval

**Version:** 1.0  
**Target Organization:** IEEE Pune Section Young Professionals  
**IEEE SPOID:** `YP00120`  
**Primary API:** IEEE vTools Events API v8  
**Purpose:** Retrieve, normalize, verify, and store all publicly available events associated with a specific IEEE Organizational Unit (OU), with special focus on historical retrieval.

---

# 1. Objective

The objective of this module is to allow the application to answer queries such as:

> "Retrieve all events conducted by IEEE Young Professionals Pune from its beginning until the present."

For the example organization:

```text
Organization:
Pune Section Affinity Group, YP

SPOID:
YP00120

Common Name:
IEEE Young Professionals Pune

Parent:
IEEE Pune Section
```

The system must retrieve events, identify the organization's relationship with each event, remove duplicates, preserve source evidence, and expose the resulting historical timeline to the application's RAG/search layer.

---

# 2. Why SPOID Must Be Used

Do not depend exclusively on:

```text
"IEEE Young Professionals Pune"
```

because event titles and organization names can vary.

Use:

```text
YP00120
```

as the canonical external organization identifier.

The IEEE vTools Events API currently supports a `spoid` parameter in API v8. However, IEEE documents that this parameter is valid only with a named custom feed covering an appropriate region, society, or section-group scope. A standalone request such as:

```text
/events/list?spoid=YP00120
```

should NOT be assumed to work.

Therefore, the implementation must support both:

1. **Official API retrieval**
2. **Fallback historical discovery and verification**

---

# 3. Official API

IEEE vTools provides a REST-based Events API.

Current API version:

```text
v8
```

Base pattern:

```text
https://events.vtools.ieee.org/RST/events/api/public/v8/
```

IEEE documents the Events API as a REST service for programmatic interaction with the Events application.

---

# 4. Events List Endpoint

The primary endpoint is:

```text
/RST/events/api/public/v8/events/list
```

JSON can be requested directly because JSON is the default response format.

Example:

```http
GET https://events.vtools.ieee.org/RST/events/api/public/v8/events/list
```

With pagination:

```http
GET https://events.vtools.ieee.org/RST/events/api/public/v8/events/list?limit=100&page=1
```

---

# 5. Important API Parameters

The Events List API supports several useful filters.

| Parameter | Purpose |
|---|---|
| `category_id` | Filter by event category |
| `subcategory_id` | Filter by subcategory |
| `span` | Filter using event start time |
| `sort` | Sort results |
| `delta` | Retrieve changes/events incrementally |
| `limit` | Number of records per page |
| `page` | Pagination |
| `id` | Retrieve a specific event |
| `published` | Published/draft filter |
| `reported` | Reported/not-reported filter |
| `location_type` | Virtual/physical/hybrid |
| `tags` | Tag filtering |
| `spoid` | Sub-OU filtering under supported named feeds |

These parameters are documented by IEEE's current Events API documentation.

---

# 6. Organization Configuration

Create an organization record in your application:

```json
{
  "external_id": "YP00120",
  "external_id_type": "IEEE_SPOID",
  "name": "Pune Section Affinity Group, YP",
  "canonical_name": "IEEE Young Professionals Pune",
  "organization_type": "AFFINITY_GROUP",
  "parent_section": "IEEE Pune Section",
  "country": "India",
  "city": "Pune",
  "active": true
}
```

Database representation:

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    external_id VARCHAR(50) UNIQUE NOT NULL,
    external_id_type VARCHAR(50) NOT NULL,
    canonical_name TEXT NOT NULL,
    official_name TEXT,
    organization_type VARCHAR(50),
    parent_organization_id UUID,
    city VARCHAR(100),
    country VARCHAR(100),
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

---

# 7. Event Database Schema

Create a canonical event table:

```sql
CREATE TABLE events (
    id UUID PRIMARY KEY,

    external_event_id VARCHAR(100),
    source VARCHAR(100),

    title TEXT NOT NULL,
    description TEXT,

    start_time TIMESTAMP,
    end_time TIMESTAMP,

    timezone VARCHAR(100),

    venue TEXT,
    address TEXT,
    city VARCHAR(100),
    country VARCHAR(100),

    category VARCHAR(100),
    subcategory VARCHAR(100),

    registration_url TEXT,
    event_url TEXT,

    cancelled BOOLEAN DEFAULT FALSE,
    published BOOLEAN,

    created_at TIMESTAMP,
    updated_at TIMESTAMP,

    raw_data JSONB
);
```

---

# 8. Organization ↔ Event Relationship

This table is critical.

Do NOT simply store:

```text
event.organization = YP00120
```

because an organization can be:

- Primary organizer
- Co-host
- Sponsor
- Co-sponsor
- Supporter
- Partner

Create a relationship table:

```sql
CREATE TABLE organization_events (
    id UUID PRIMARY KEY,

    organization_id UUID NOT NULL,
    event_id UUID NOT NULL,

    relationship_type VARCHAR(50) NOT NULL,

    confidence DECIMAL(5,4),

    source_url TEXT,
    evidence TEXT,

    verified BOOLEAN DEFAULT FALSE,

    created_at TIMESTAMP,

    UNIQUE(organization_id, event_id, relationship_type)
);
```

Recommended relationship types:

```text
ORGANIZER
PRIMARY_HOST
COHOST
SPONSOR
COSPONSOR
SUPPORTER
PARTNER
UNKNOWN
```

---

# 9. Source Evidence

Every retrieved event should preserve where it came from.

```sql
CREATE TABLE event_sources (
    id UUID PRIMARY KEY,

    event_id UUID NOT NULL,

    source_type VARCHAR(50),
    source_url TEXT NOT NULL,

    source_title TEXT,

    retrieved_at TIMESTAMP,

    content_hash TEXT,

    raw_content JSONB
);
```

Recommended source types:

```text
VTOOLS_API
VTOOLS_EVENT
IEEE_REPORT
IEEE_ENOTICE
IEEE_WEBSITE
SECTION_WEBSITE
LINKEDIN
UNIVERSITY_WEBSITE
OTHER
```

---

# 10. Retrieval Architecture

The recommended architecture is:

```text
                 USER QUERY
                     |
                     v
          Organization Resolver
                     |
                     v
              YP00120
                     |
          +----------+----------+
          |                     |
          v                     v
   IEEE vTools API       Historical Sources
          |                     |
          |               +-----+------+
          |               |            |
          v               v            v
       Events          Reports      eNotices
          |               |            |
          +---------------+------------+
                          |
                          v
                  Event Normalizer
                          |
                          v
                    Deduplication
                          |
                          v
              Organization Relation
                     Classifier
                          |
                          v
                  Evidence Storage
                          |
                          v
                   PostgreSQL
                          |
                          v
                   Vector / RAG
                          |
                          v
                       User
```

---

# 11. API Retrieval Strategy

## Phase 1 — Official API

Attempt to use the IEEE vTools API with the organization's supported feed configuration.

Conceptually:

```http
GET /RST/events/api/public/v8/events/list
```

with:

```text
uid=<named_custom_feed>
spoid=YP00120
```

The exact `uid` must be obtained from the applicable IEEE custom feed configuration.

Do NOT hard-code an invented `uid`.

IEEE states that custom feeds for specific subsets of events can be requested from IEEE staff.

---

# 12. Pagination

The API supports:

```text
limit
page
```

and returns pagination information in the response metadata.

Implementation:

```python
page = 1

while True:

    response = get_events(
        limit=100,
        page=page
    )

    save_events(response["data"])

    pagination = response["meta"]["paging"]

    if page >= pagination["total_pages"]:
        break

    page += 1
```

Never assume that page 1 contains all events.

---

# 13. Incremental Synchronization

The API provides a `delta` parameter for incremental retrieval.

Store:

```text
last_successful_sync
```

Example:

```text
last_successful_sync =
2026-08-18T23:00:00Z
```

Then retrieve changes/events after that point where supported by the API feed configuration.

Recommended process:

```text
Initial Sync
     |
     v
2016 → Current
     |
     v
Save last_sync
     |
     v
Daily/Weekly Sync
     |
     v
Retrieve changes
     |
     v
Upsert
```

---

# 14. Historical Retrieval

The API alone should NOT be treated as proof that you have reconstructed the organization's complete history.

Use a historical discovery layer.

For:

```text
YP00120
```

search sources using:

```text
"YP00120"
"YP00120" IEEE
"YP00120" Pune
"YP00120" event
"YP00120" vTools
"YP00120" annual report
```

Also search organization aliases:

```text
"IEEE YP Pune"
"IEEE Young Professionals Pune"
"Pune Section Affinity Group, YP"
"IEEE Pune Section YP"
```

Search year-by-year:

```text
2016
2017
2018
2019
2020
2021
2022
2023
2024
2025
2026
```

---

# 15. Historical Source Priority

Use the following priority:

```text
1. IEEE vTools API
2. IEEE vTools event page
3. IEEE Annual Reports
4. IEEE eNotices
5. IEEE Pune Section website
6. IEEE YP website
7. Official organization social media
8. University/event partner websites
9. Search-engine indexed copies
```

Primary IEEE sources should receive the highest confidence.

---

# 16. Event Relationship Classification

For every candidate event, determine:

```text
Did YP00120 organize this event?
```

Use this evidence hierarchy:

### Level 1 — Explicit SPOID

```text
event.primary_host.spoid == YP00120
```

Confidence:

```text
1.00
```

Relationship:

```text
PRIMARY_HOST
```

---

### Level 2 — Explicit organization name

Example:

```text
Primary Host:
Pune Section Affinity Group, YP
```

Confidence:

```text
0.95
```

---

### Level 3 — Co-host

```text
cohost.spoid == YP00120
```

Relationship:

```text
COHOST
```

---

### Level 4 — Sponsor

Description says:

```text
Sponsored by IEEE Young Professionals Pune
```

Relationship:

```text
SPONSOR
```

Confidence:

```text
0.90
```

---

### Level 5 — Supporting organization

Relationship:

```text
SUPPORTER
```

Confidence:

```text
0.80
```

---

### Level 6 — Keyword only

Example:

```text
"IEEE YP Pune members attended..."
```

Do NOT automatically associate the event.

Confidence:

```text
LOW
```

---

# 17. Event Normalization

Different sources may refer to the same event differently.

Example:

```text
IEEE YP STEP-UP 2026
IEEE YP STEP UP 2026
STEP-UP 2026
IEEE Young Professionals STEP-UP
```

Normalize:

```python
normalized_title = normalize_title(title)
```

Then compare:

```text
title similarity
+
date
+
venue
+
organization
+
description
```

Example:

```python
if (
    title_similarity > 0.90
    and date_difference <= 1
    and same_city
):
    merge_events()
```

---

# 18. Deduplication Model

Create:

```text
canonical_event_id
```

and preserve all source records.

Example:

```text
Canonical Event
       |
       +---- IEEE vTools
       |
       +---- Annual Report
       |
       +---- eNotice
       |
       +---- University Page
```

Do not delete duplicate source records.

Instead:

```text
1 event
4 evidence sources
```

---

# 19. Example Organization Query

User:

```text
Show me all events conducted by IEEE Young Professionals Pune.
```

Backend:

```json
{
    "organization": {
        "external_id": "YP00120",
        "name": "IEEE Young Professionals Pune"
    },
    "intent": "EVENT_HISTORY",
    "date_range": {
        "from": "2016-01-01",
        "to": "2026-12-31"
    }
}
```

---

# 20. Internal Retrieval

```python
organization = resolve_organization(
    name="IEEE Young Professionals Pune"
)

organization_id = organization.external_id

events = retrieve_events(
    organization_id="YP00120",
    start_year=2016,
    end_year=2026
)
```

Then:

```python
events = normalize_events(events)

events = deduplicate_events(events)

events = verify_organization_relationship(
    events,
    organization_id="YP00120"
)
```

Finally:

```python
return build_timeline(events)
```

---

# 21. Recommended API Service

Create a dedicated backend service:

```text
backend/
│
├── services/
│   └── ieee/
│       ├── vtools_client.py
│       ├── event_retriever.py
│       ├── organization_resolver.py
│       ├── event_normalizer.py
│       ├── event_deduplicator.py
│       └── relationship_classifier.py
│
├── models/
│   ├── organization.py
│   ├── event.py
│   └── event_source.py
│
└── routes/
    └── ieee.py
```

---

# 22. `vtools_client.py`

Conceptual implementation:

```python
import requests

BASE_URL = (
    "https://events.vtools.ieee.org"
    "/RST/events/api/public/v8"
)


class VToolsClient:

    def get_events(
        self,
        limit=100,
        page=1,
        **params
    ):
        url = f"{BASE_URL}/events/list"

        params.update({
            "limit": limit,
            "page": page
        })

        response = requests.get(
            url,
            params=params,
            timeout=30
        )

        response.raise_for_status()

        return response.json()
```

---

# 23. Event Retrieval Service

```python
class IEEEEventRetriever:

    def __init__(self, client):
        self.client = client

    def retrieve(self, **filters):

        page = 1
        events = []

        while True:

            response = self.client.get_events(
                limit=100,
                page=page,
                **filters
            )

            events.extend(
                response.get("data", [])
            )

            paging = (
                response
                .get("meta", {})
                .get("paging", {})
            )

            total_pages = paging.get(
                "total_pages",
                page
            )

            if page >= total_pages:
                break

            page += 1

        return events
```

---

# 24. Do Not Hard-Code the SPOID Filter Without Feed Support

This is a critical implementation rule.

Incorrect assumption:

```python
client.get_events(
    spoid="YP00120"
)
```

This may return an HTTP 400 because IEEE documents that `spoid` requires a named custom feed and appropriate scope.

Instead:

```python
client.get_events(
    uid=IEEE_CUSTOM_FEED_UID,
    spoid="YP00120"
)
```

only after the appropriate IEEE custom feed has been configured.

---

# 25. Fallback Retrieval

If the required custom feed is unavailable:

```text
vTools API
     |
     X
SPOID direct filtering unavailable
     |
     v
Retrieve broader Pune Section feed/data
     |
     v
Filter locally
     |
     v
Inspect:
primary_host.spoid
cohosts[].spoid
primary_unit
section_spoids
event description
     |
     v
YP00120
```

This is the preferred fallback architecture.

---

# 26. Local Filtering

After retrieving Pune Section events:

```python
def belongs_to_yp_pune(event):

    if event.primary_host.spoid == "YP00120":
        return True

    for host in event.cohosts:
        if host.spoid == "YP00120":
            return True

    return False
```

For sponsor/support relationships, additionally inspect:

```text
description
header
footer
keywords
cosponsor
```

but mark these relationships separately from primary hosting.

---

# 27. RAG Integration

Do not put only the event description into your vector database.

Store structured metadata:

```json
{
    "organization_id": "YP00120",
    "organization_name": "IEEE Young Professionals Pune",
    "event_id": "123456",
    "event_title": "Career Opportunities in Cyber Security",
    "event_date": "2022-03-12",
    "relationship": "PRIMARY_HOST",
    "source_type": "IEEE_ANNUAL_REPORT",
    "source_url": "...",
    "confidence": 1.0
}
```

Then your RAG filter becomes:

```text
organization_id = YP00120
```

before semantic retrieval.

This is much more reliable than asking the LLM to infer the organization from text.

---

# 28. API + RAG Architecture

Recommended:

```text
                User
                  |
                  v
             Query Parser
                  |
                  v
         Organization Resolver
                  |
                  v
             YP00120
                  |
          +-------+-------+
          |               |
          v               v
    Structured DB       Vector DB
          |               |
          +-------+-------+
                  |
                  v
             RAG Engine
                  |
                  v
              Response
```

Use the SQL database for:

```text
dates
organizations
event IDs
relationships
source IDs
filters
sorting
pagination
```

Use the vector database for:

```text
semantic questions
event descriptions
reports
eNotices
long-form historical information
```

---

# 29. Example User Questions

The implementation should eventually support:

```text
What events has IEEE YP Pune conducted?

Show all IEEE YP Pune events from 2016 to 2026.

What did IEEE YP Pune organize in 2022?

Who was the chair of IEEE YP Pune in 2020?

Show the career-development events organized by IEEE YP Pune.

Which events were sponsored by IEEE YP Pune?

Give me the complete history of IEEE YP Pune.

What were the major YP Pune initiatives during COVID?

Show all events associated with YP00120.
```

---

# 30. Historical Timeline Output

The final API can expose:

```http
GET /api/organizations/YP00120/events
```

Response:

```json
{
    "organization": {
        "id": "YP00120",
        "name": "IEEE Young Professionals Pune"
    },

    "date_range": {
        "from": "2016-01-01",
        "to": "2026-12-31"
    },

    "total_events": 0,

    "events": [
        {
            "id": "...",
            "title": "...",
            "date": "...",
            "relationship": "PRIMARY_HOST",
            "confidence": 1.0,
            "sources": []
        }
    ]
}
```

---

# 31. Recommended API Endpoints for Your Application

Implement:

```text
GET /api/ieee/organizations/:spoid

GET /api/ieee/organizations/:spoid/events

GET /api/ieee/organizations/:spoid/events?from=2016&to=2026

GET /api/ieee/organizations/:spoid/timeline

GET /api/ieee/events/:eventId

POST /api/ieee/sync/:spoid

GET /api/ieee/sources/:eventId
```

Example:

```http
GET /api/ieee/organizations/YP00120/events?from=2016&to=2026
```

---

# 32. Synchronization Job

Create a scheduled job:

```text
IEEE Sync Worker
       |
       v
Read organizations
       |
       v
Find organizations with IEEE SPOID
       |
       v
Fetch latest events
       |
       v
Compare event IDs
       |
       v
Insert / Update
       |
       v
Deduplicate
       |
       v
Update embeddings
```

Recommended frequency:

```text
Daily:
    upcoming/current events

Weekly:
    complete incremental synchronization

Monthly:
    historical verification
```

---

# 33. Failure Handling

The API service must handle:

```text
HTTP 400
HTTP 404
HTTP 429
HTTP 500
Network timeout
Malformed JSON
Missing organization
Invalid SPOID
Unavailable custom feed
```

Example:

```python
try:

    response = client.get_events(...)

except requests.Timeout:

    log_error("IEEE vTools timeout")

except requests.HTTPError as error:

    log_error(
        f"IEEE vTools error: {error}"
    )
```

Never silently return an empty event list when the API failed.

Return:

```json
{
    "status": "partial",
    "events": [],
    "error": "IEEE vTools API unavailable"
}
```

instead of:

```json
{
    "status": "success",
    "events": []
}
```

---

# 34. Data Quality Levels

Assign:

```text
HIGH
MEDIUM
LOW
```

Example:

```text
HIGH
Primary host SPOID = YP00120

MEDIUM
Official IEEE page explicitly names YP Pune

LOW
Third-party website mentions YP Pune
```

Store:

```json
{
    "confidence": 0.98,
    "verification_level": "HIGH"
}
```

---

# 35. Most Important Implementation Rule

Your system should distinguish:

```text
EVENT ORGANIZED BY YP
```

from:

```text
EVENT ASSOCIATED WITH YP
```

For example:

```text
PRIMARY_HOST
COHOST
SPONSOR
COSPONSOR
SUPPORTER
PARTNER
MENTION_ONLY
```

This prevents false historical data.

---

# 36. Recommended Technology Stack

For your existing project:

### Backend

```text
Python
FastAPI
Requests/httpx
PostgreSQL
SQLAlchemy
```

### Retrieval

```text
IEEE vTools API
Web search
Document parser
HTML parser
PDF parser
```

### RAG

```text
LangChain
Chroma / pgvector
Ollama
Embedding model
```

### Frontend

```text
React
```

---

# 37. Official Documentation References

IEEE vTools Events API:

https://events.vtools.ieee.org/api/doc

Events List API:

https://events.vtools.ieee.org/api/doc/events

Events API examples:

https://events.vtools.ieee.org/api/doc/events_examples

API version history:

https://events.vtools.ieee.org/api/doc/history

These documents should be treated as the authoritative API specification.

---

# 38. Final Implementation Flow

For your actual project, implement this exact sequence:

```text
                 USER
                   |
                   v
      "IEEE Young Professionals Pune"
                   |
                   v
        Organization Resolver
                   |
                   v
              SPOID Lookup
                   |
                   v
              YP00120
                   |
                   v
       Check Custom Feed Availability
              /          \
            YES           NO
             |             |
             v             v
        vTools API     Pune Section
        SPOID filter      Events
             |             |
             |             v
             |       Local SPOID filter
             |             |
             +------+------+
                    |
                    v
             Candidate Events
                    |
                    v
          Relationship Detection
                    |
          +---------+---------+
          |         |         |
          v         v         v
       ORGANIZER  SPONSOR   SUPPORTER
          |         |         |
          +---------+---------+
                    |
                    v
              Deduplication
                    |
                    v
             Source Evidence
                    |
                    v
              PostgreSQL
                    |
             +------+------+
             |             |
             v             v
          Search         RAG
             |             |
             +------+------+
                    |
                    v
                  USER
```

## The key takeaway

**Do not build this as a normal web scraper.**

Build it as an **IEEE Organizational Unit Retrieval Engine** where:

```text
YP00120
```

is the canonical identity.

Then your system can eventually work with:

```text
YP00120 → IEEE YP Pune
R00120  → IEEE Pune Section
<other SPOID> → another IEEE chapter/affinity group
```

and the same engine can retrieve the historical events for **any IEEE organizational unit**, not just YP Pune.

The official API's current v8 documentation confirms the existence of the `spoid` filter, pagination, event IDs, incremental `delta` retrieval, and multiple output formats; the main implementation caveat is that direct `spoid` filtering requires an appropriate named custom feed.