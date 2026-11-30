---
description: Weekly health report for one Chameleon project
argument-hint: "[project name or id]"
---

Write the weekly health report for the Chameleon project "$ARGUMENTS". If no project was given, call `list_projects` and ask which one.

Resolve the project id, call `get_project_overview` and `find_issues` (also with `resolvedDays` 7 and 30, and with `minSeverity` low), check `get_controller_status` for the three most severe controllers, then write a short report: overall status, what is broken (by building and apartment, building-wide facts first), what was fixed this week, getting worse (problems that came back after being resolved, or affect more apartments than a week ago), likely to fail soon (low sensor batteries with their expected empty date, worn relays, controllers whose memory use keeps rising, rooms that warm up more slowly than before), and the next three actions. Cite the evidence for every problem.
