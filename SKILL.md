---
name: job-is-your-life
description: "Notion board status reporter + card management for 'Job is your life' database — queries MainData, reports status, creates cards, manages deadlines."
version: 1.6.0
author: DK
license: MIT
platforms: [linux, macos, windows]
prerequisites:
  env_vars: [NOTION_API_KEY]
metadata:
  hermes:
    tags: [Notion, Jobs, Status, Report, VFX]
    homepage: https://notion.so
---

# Job is your life — Status Reporter

Query the "Job is your life" Notion board and produce a concise status report.

## Setup

1. Get API key from https://notion.so/my-integrations
2. Share the database with your integration: open DB → `...` → `Connect to` → your integration
3. Store in `~/.hermes/.env`:
   ```
   NOTION_API_KEY=ntn_your_key_here
   ```

## Trigger

When user says any of these, run the report immediately — no confirmation needed:
- "Report" / "รีพอท" / "รีพอทสถานะงาน"
- "สถานะงาน" / "ดูงาน" / "อัพเดทงาน" / "update งาน"

## Run Status Report

Uses `NOTION_API_KEY` from env. Output is plain text bullets — no markdown tables (Telegram-friendly).

```python
import json, urllib.request, os

NOTION_KEY = os.environ.get("NOTION_API_KEY")
DATA_SOURCE_ID = "2b7a36ce-3bdb-8196-87a0-000b7f105469"

def safe_get(d, *keys, default=None):
    for k in keys:
        if isinstance(d, dict):
            d = d.get(k)
        else:
            return default
        if d is None:
            return default
    return d

url = f"https://api.notion.com/v1/data_sources/{DATA_SOURCE_ID}/query"
data = json.dumps({"page_size": 100}).encode()
req = urllib.request.Request(url, data=data, headers={
    "Authorization": f"Bearer {NOTION_KEY}",
    "Notion-Version": "2025-09-03",
    "Content-Type": "application/json"
})
res = urllib.request.urlopen(req)
raw = json.loads(res.read())
results = raw["results"]

by_status = {}
by_team = {}

for p in results:
    props = p.get("properties") or {}
    title = safe_get(props, "Name", "title", default=[])[0].get("text", {}).get("content", "?") if safe_get(props, "Name", "title", default=[]) else "?"
    status = safe_get(props, "สถานะ", "status", "name", default="?")
    team = safe_get(props, "กลุ่มงาน", "select", "name", default="No Team")
    emoji = title.split()[0] if title else ""
    by_status.setdefault(status, []).append(f"{emoji} {title}")
    by_team.setdefault(team, []).append(title)

# Output report
for s in ["Working", "In Progress", "To Do", "Done", "Backlog"]:
    if s in by_status:
        icon = "🔴" if s == "Working" else "🟡" if s == "In Progress" else "📋" if s == "To Do" else "✅" if s == "Done" else "📦"
        print(f"{icon} {s}: {len(by_status[s])} งาน")
        for t in by_status[s]:
            print(f"   • {t}")
        print()

for t in ["DK", "Hoop", "JJ"]:
    if t in by_team:
        icon = "🔥" if t == "DK" else "🎯" if t == "Hoop" else "🌟"
        working = sum(1 for p in results if safe_get(p.get("properties") or {}, "กลุ่มงาน", "select", "name") == t and safe_get(p.get("properties") or {}, "สถานะ", "status", "name") == "Working")
        print(f"{icon} {t}: {len(by_team[t])} งาน (Working: {working})")
```

## User Preferences

- Output: plain text bullets — no markdown pipe tables (DK's Telegram display preference)
- Status order: Working → In Progress → To Do → Done → Backlog
- Silent if no new work today (only report when there's something to show)
- Concise, directive style

## Team Emoji Convention

- 🔥 DK (owner)
- 🎯 Hoop
- 🌟 JJ

## Status Options

- Working (🔴) — กำลังทำ
- In Progress (🟡) — กำลังดำเนินการ
- To Do (📋) — รอทำ
- Done (✅) — เสร็จแล้ว
- Backlog (📦) — เก็บไว้ก่อน
- In Review (🟠) — รอตรวจสอบ

## Column IDs (reference)

- สถานะ: `%5BVqh` (status type, filter with `status:{equals}`)
- กลุ่มงาน: `Qz%3FK` (select type)
- วันครบกำหนด: `%60TqM` (date type)
- Name (title): `title`

## GitHub Sync (Portability)

Skill is synced to `https://github.com/Klaichit/dk-skill.git` on branch `master-skill`.

To set up on a new machine:
```bash
git clone -b master-skill https://github.com/Klaichit/dk-skill.git ~/.hermes/skills/productivity/job-is-your-life
```

`.env` (with NOTION_API_KEY) must be set up manually on each machine — do NOT commit API keys to git.

## Pitfalls

- Property `วันครบกำหนด` can be `None` — always guard with `safe_get()` before accessing `.get()`
- Status properties use `status:{name}` filter shape, NOT `select:{equals}` — the API returns 0 results silently if you get this wrong
- Date filter: use `on_or_before` / `on_or_after`, NOT `less_than_or_equal_to` (doesn't exist in this API version)

## Card Creation Command

When user says "CC/ชื่อCard/กลุ่มงาน" (e.g. "CC/VFX_Test/JJ"), create a new card:

```
CC/VFX StillBorn Tackle/JJ  →  Name: "VFX StillBorn Tackle", กลุ่มงาน: "JJ", สถานะ: "To Do"
```

Split by `/` — format: `CC/ชื่อCard/กลุ่มงาน`
- กลุ่มงาน must be one of: DK, Hoop, JJ, อื่นๆ

Database ID: `2b7a36ce-3bdb-81c4-905e-cea1ddef14a5`

```python
import json, urllib.request, urllib.error, os, pathlib

env_file = pathlib.Path("/home/dk/.hermes/.env")
for line in env_file.read_text().split("\n"):
    if "=" in line and not line.startswith("#"):
        k, v = line.strip().split("=", 1)
        os.environ[k] = v

NOTION_KEY = os.environ.get("NOTION_API_KEY")
DATABASE_ID = "2b7a36ce-3bdb-81c4-905e-cea1ddef14a5"

def create_card(name, team):
    url = "https://api.notion.com/v1/pages"
    payload = {
        "parent": {"database_id": DATABASE_ID},
        "properties": {
            "Name": {"title": [{"text": {"content": name}}]},
            "กลุ่มงาน": {"select": {"name": team}},
            "สถานะ": {"status": {"name": "To Do"}}
        }
    }
    data = json.dumps(payload).encode()
    req = urllib.request.Request(url, data=data, headers={
        "Authorization": f"Bearer {NOTION_KEY}",
        "Notion-Version": "2025-09-03",
        "Content-Type": "application/json"
    })
    res = urllib.request.urlopen(req)
    return json.loads(res.read())

# Usage
# parts = "CC/VFX_Test/JJ".split("/")  → ["CC", "VFX_Test", "JJ"]
# name = parts[1].strip()
# team = parts[2].strip()
# result = create_card(name, team)
```

## Workflow Rules (Card Status Transitions)

### Rule 1: Parent Card Must Be In Progress
ย้ายไป Working ได้ต่อเมื่อ card แม่ (parent) อยู่ใน In Progress แล้วเท่านั้น
- ถ้า parent เป็นสถานะอื่น → reject / แจ้ง error

### Rule 2: No Direct To Do → Working (with Auto-Move Exception)
ห้ามเลื่อน Card จาก To Do ไป Working โดยตรง — ต้องผ่าน In Progress ก่อนเท่านั้น
- **Exception:** ถ้ากำลังอยู่ใน In Progress และ `เวลาเริ่ม` ถึงแล้ว → ย้ายเป็น Working ได้เลย
- Valid path: To Do → In Progress → Working (manual or auto when start_time is due)

### Rule 3: No Auto-Move from In Review
ห้ามย้าย Card จาก In Review เป็น Working ทั้ง manual และ auto
- In Review รอ review อยู่ → ต้องรอ review เสร็จก่อนถึงจะย้ายได้

### Valid Status Flow
```
To Do → In Progress → Working → Done
         (optional, can go back)

Auto-move condition:
  In Progress + current_time >= เวลาเริ่ม → Working (automatic)
  [In Review: never auto-move, never manual direct to Working]
```

## Update Deadline and Start Time

To set `วันครบกำหนด` (deadline) and `เวลาเริ่ม` (start time) on a card:

```python
def update_card_time(page_id, deadline=None, start_time=None):
    url = f"https://api.notion.com/v1/pages/{page_id}"
    props = {}
    if deadline:
        props["วันครบกำหนด"] = {"date": {"start": deadline}}
    if start_time:
        props["เวลาเริ่ม"] = {"date": {"start": start_time}}
    payload = {"properties": props}
    data = json.dumps(payload).encode()
    req = urllib.request.Request(url, data=data, method="PATCH", headers={
        "Authorization": f"Bearer {NOTION_KEY}",
        "Notion-Version": "2025-09-03",
        "Content-Type": "application/json"
    })
    urllib.request.urlopen(req)

# deadline format: "2026-05-27"
# start_time format: "2026-05-27T10:30:00.000+07:00"
```

## Notion IDs (Reference)

| Object | ID |
|--------|-----|
| Data Source (MainData) | `2b7a36ce-3bdb-8196-87a0-000b7f105469` |
| Database (cards) | `2b7a36ce-3bdb-81c4-905e-cea1ddef14a5` |
| Parent Page | `2b7a36ce-3bdb-804b-85d8-eb8a4855f3aa` |"