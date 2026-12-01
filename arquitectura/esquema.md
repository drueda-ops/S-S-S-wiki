---
title: esquema
description: 
published: true
date: 2026-12-01T23:05:00.607Z
tags: 
editor: markdown
dateCreated: 2026-12-01T23:02:46.967Z
---

# Estructura
```mermaid
flowchart LR
  PC[Cliente Windows] -->|:6875| BS[BookStack]
  PC -->|:3000| WJ[Wiki.js]
  BS --> MDB[(MariaDB)]
  WJ --> PG[(PostgreSQL)]
  WJ -.->|Git sync| GH[(GitHub)]
  subgraph VM Debian 13 - VMware
    BS
    WJ
    MDB
    PG
  end
```