# WSR Generator

Automates the Weekly Status Report: pulls ticket details from Jira and renders a formatted HTML report with FreeMarker.

![Java](https://img.shields.io/badge/Java-8-orange?logo=openjdk)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?logo=apachemaven&logoColor=white)
![FreeMarker](https://img.shields.io/badge/Apache%20FreeMarker-2.3.31-326CAC)
![Jira](https://img.shields.io/badge/Jira-REST%20API%20v2-0052CC?logo=jira&logoColor=white)
![Gson](https://img.shields.io/badge/Gson-2.8.8-4285F4)

## Overview

Writing the weekly status report (WSR) for a delivery team meant copying ticket numbers, titles and
epics from Jira into a document by hand every week. WSR Generator, built in 2021–22 as an internal
productivity tool while working at Brillio, removes that chore: you list the ticket keys that were
completed and those in progress, and it fetches each issue from the Jira REST API, groups them by epic,
and renders a ready-to-send HTML report with linked tickets, tracks, ETAs, plans, risks and an overall
RAG status.

## Features

- **Jira REST integration** – fetches summary, issue type, status, priority and epic link for each
  ticket from `/rest/api/2/issue/{key}`, parsed with Gson.
- **Epic grouping with caching** – issues are grouped under their epic; epic lookups are cached so
  each epic is fetched only once per run.
- **"Value delivered" section** – completed tickets, grouped by epic, with clickable Jira links.
- **Development activities** – in-progress tickets grouped by epic with a default track
  (e.g. *On-Track*, *Delayed*) and ETA.
- **Plans, risks and testing activities** – numbered bullet lists filled from the report model.
- **RAG status** – green / amber / red status cell driven by the model.
- **HTML output via FreeMarker** – the `wsr.ftl` template produces `output.html` (Bootstrap styling);
  clicking the *Track* header toggles in-place editing so the report can be tweaked before sending.

## Tech Stack

| Area        | Technology                                    |
| ----------- | --------------------------------------------- |
| Language    | Java 8                                        |
| Templating  | Apache FreeMarker 2.3.31                      |
| JSON        | Gson 2.8.8                                    |
| HTTP        | `java.net.HttpURLConnection` (Jira REST v2)   |
| Output      | HTML + Bootstrap 3                            |
| Build       | Maven                                         |

## How It Works

```mermaid
flowchart LR
    A["jira_done.txt<br/>jira_in_progress.txt<br/>(ticket keys)"] --> B[JsonGenerator]
    B --> C["JIRAApi<br/>GET /rest/api/2/issue/{key}"]
    C --> J[(Jira)]
    C --> B
    B --> M["Report model<br/>BPIDetails: values, dev activities,<br/>plans, risks, status"]
    M --> T["FreeMarker<br/>wsr.ftl"]
    T --> O[output.html]
```

## Project Structure

```
app/
├── pom.xml
└── src/main/
    ├── java/com/wsrgen/
    │   ├── App3.java               Report generator entry point (builds the model, renders wsr.ftl)
    │   ├── App.java, App2.java     FreeMarker warm-up examples
    │   ├── model/                  BPIDetails, BPIDevelopment, BPITesting, Epic, Issue,
    │   │                           JiraIssue, Plan, Risk, Value
    │   └── utils/
    │       ├── JIRAApi.java        Jira REST client with epic cache
    │       ├── JsonGenerator.java  Groups issues by epic into report sections
    │       └── DevUtils.java
    └── resources/
        ├── wsr.ftl                 Weekly status report template
        ├── jira_done.txt           Ticket keys completed this week (one per line)
        └── jira_in_progress.txt    Ticket keys in progress (one per line)
index.html                          Sample of the generated report layout
```

## Getting Started

**Prerequisites:** JDK 8+, Maven, and access to a Jira server.

1. Put this week's ticket keys in `app/src/main/resources/jira_done.txt` and
   `jira_in_progress.txt`, one key per line.
2. In `App3.java`, adjust the plans, risks, status and ETAs for the week, and set
   `JIRAApi.jiraServerCookie` to a valid session for your Jira instance. Update the Jira base URL and
   the epic-link custom field id in `JIRAApi.java` / `JsonGenerator.java` to match your server.
3. Build and run:

   ```bash
   cd app
   mvn compile
   mvn exec:java -Dexec.mainClass=com.wsrgen.App3
   ```

   (or run `App3` directly from your IDE). The report is written to `app/output.html`.

## Possible Improvements

- Read the Jira URL and credentials (an API token) from environment variables or a config file
  instead of source code.
- Query tickets with JQL (for example, resolved this week) instead of listing keys by hand.
- Export to e-mail or Confluence directly.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
