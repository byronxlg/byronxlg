---
project: byronxlg
reviewed: 2026-12-19
---

# How to tell it's working

| id | check | healthy | where |
| --- | --- | --- | --- |
| H1 | `curl -s -o /dev/null -w '%{http_code}\n' https://github.com/byronxlg` | `200` | anywhere |
| H2 | both markers are in the README on `main` (command below) | `2` | anywhere |
| H3 | the block on `main` is the block the registry renders (command below) | `same` | management host |
| H4 | every poster in the block loads (command below) | every line `200 image/jpeg` | anywhere |
| H5 | `git -C ~/repos/byronxlg status -sb` | one line, `## main...origin/main`, nothing ahead, behind or changed | management host |
| H6 | `gh api 'repos/byronxlg/byronxlg/commits?path=README.md&per_page=1' --jq '.[0].commit.message'` | the last push to the README is one you can explain: "Update projects block from the fleet registry" or a merged PR | GitHub |

```sh
RAW=https://raw.githubusercontent.com/byronxlg/byronxlg/main/README.md

# H2
curl -s $RAW | grep -c 'projects:\(start\|end\)'

# H3 (bin/fleet page writes to /tmp/p and pushes nothing)
cd ~/repos/management && bin/fleet page /tmp/p >/dev/null
curl -s $RAW | sed -n '/projects:start/,/projects:end/p' | sed '1d;$d' | diff - /tmp/p/profile-block.md && echo same

# H4
curl -s $RAW | grep -o 'img src="[^"]*"' | cut -d'"' -f2 |
  xargs -n1 curl -s -o /dev/null -w '%{http_code} %{content_type} %{url_effective}\n'
```

Healthy is silent. Nothing off-host watches this; the weekly fleet review in `management` runs
these. H3 can differ for up to one tick (20 min) after a registry change, and
raw.githubusercontent.com can lag a push by about five minutes; neither is a fault.
