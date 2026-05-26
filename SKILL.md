---
name: job-is-your-life
description: "Notion board status reporter for 'Job is your life' database — queries MainData, reports Working/To Do/Done counts by team and status."
version: 1.3.0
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