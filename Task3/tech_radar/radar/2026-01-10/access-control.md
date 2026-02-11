---
title: "RBAC: Keycloak + роли в Superset/Power BI"
ring: assess
quadrant: tools
tags: [security, compliance, new]
---

**Что используем:**
- **Keycloak** для единой авторизации (SSO) и выдачи ролей.
- Роли и права на отчёты на стороне **Superset/Metabase** и/или **Power BI**.

**Пример ролей:**
- clinic_operator (видит только клинику)
- finance_analyst (видит финпоказатели)
- head_office_manager (видит агрегированные KPI)

**Какие бизнес-сценарии поддерживает:**
- Безопасная работа с данными по уровню доступа.
- Отделение мед/фин контуров и выполнение требований регуляторов.
