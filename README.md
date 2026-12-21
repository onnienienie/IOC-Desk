# IOC Desk

A SOC investigation workspace for searching many indicators across public sources with one click.

**Live page:** https://YOUR-USERNAME.github.io/ioc-desk/

## Features

- Bulk search of IPs, domains, URLs and file hashes, one tab per indicator per selected source
- Accepts defanged input (`hxxp`, `[.]`), removes duplicates and skips common internal IP ranges
- Sources include VirusTotal, CyberGordon, MetaDefender, AbuseIPDB, Cisco Talos and more
- Add your own tools, or edit search links under **Tool settings**
- Verdict and findings for each indicator, with **Copy summary** and **Download Excel report**
- Formal mode and cute mode

## How to use

1. Open the live page and allow pop-ups for it in your browser.
2. Paste your indicators, one per line.
3. Tick the sources and click **Search**.
4. Fill in verdicts and findings.
5. Copy the summary or download the Excel report before closing the page.

## Good to know

- Verdicts and findings are **not saved** after a refresh.
- Custom tools and edited links are saved only in your own browser.
- Public tools may record or share what you search. Do not submit customer-sensitive indicators unless your team allows it.
- Search links can change. If one breaks, fix it under **Tool settings**.
- Verdicts are your own judgement. The page does not check results for you.
