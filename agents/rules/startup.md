# Startup Rules

On every conversation startup:
1.  Read the localized operational rules in:
    - `.agents/rules/notion_rules.md`
    - `.agents/rules/parallelism.md`
    - `.agents/rules/code_style.md`
    - `.agents/rules/mvc_isolation.md`
2.  If `.agents/rules/notion_rules.md` is older than 24 hours, run the workflow `sync_notion_rules` to update it from Notion.
