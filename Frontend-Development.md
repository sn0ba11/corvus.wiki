# Frontend development

Corvus uses FastAPI, server-rendered Jinja templates and local static assets.

- [Routes](https://github.com/sn0ba11/corvus/blob/main/app/api/routes.py): case views and explicit actions.
- [Templates](https://github.com/sn0ba11/corvus/tree/main/app/templates): dashboard, investigation, graph, report and settings.
- [Static assets](https://github.com/sn0ba11/corvus/tree/main/app/static): local CSS and JavaScript.
- [Services](https://github.com/sn0ba11/corvus/tree/main/app/services): shared evidence projections and analytical logic.

Keep shared evidence calculations in services rather than duplicating them in templates or JavaScript. Preserve CSRF protections, escaping, local assets and content security policy. Use case-bound explicit actions for new collection or state changes. Test empty, failed and partially completed cases, and ensure the UI and exports use consistent evidence semantics.
