---
title: "Контракты данных: OpenAPI + JSON Schema, Avro/Protobuf + Schema Registry"
ring: assess
quadrant: methods-and-patterns
tags: [integration, partners, new]
---

**Что используем:**
- Для REST API: **OpenAPI** + схемы (**JSON Schema**) — чтобы партнёры и домены понимали формат данных.
- Для событий: **Avro** или **Protobuf** + **Schema Registry** — чтобы менять формат безопасно (версионность).

**Какие бизнес-сценарии поддерживает:**
- Быстро подключать партнёров (фарма/электроника) без “ручных согласований”.
- Независимо развивать домены: формат фиксируется контрактом, а не кодом в DWH.
