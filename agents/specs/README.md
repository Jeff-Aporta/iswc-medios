---
title: agents/specs/ — Jeff-Aporta/iswc-medios
description: "Las specs (el QUÉ): el comportamiento observable, los contratos y los criterios de aceptación de la LIB."
Estado: vigente
Autor: Jeff Aporta
tags: [agents, specs, iswc-medios]
aliases: [specs, readme]
---

# agents/specs/ — Jeff-Aporta/iswc-medios

Las **specs** describen el QUÉ: el comportamiento observable, los contratos y los criterios de aceptación. Sobreviven a los refactors.

**Normativo**: [`FOUNDATION.md`](FOUNDATION.md), [`W2H.md`](W2H.md) y [`foundation/`](foundation/README.md).
Si algo en otra parte contradice a `foundation/`, gana `foundation/`.

| Ruta | Para qué |
| --- | --- |
| [`FOUNDATION.md`](FOUNDATION.md) | Cómo reconstruir la app SOLO desde las specs (prompt para agentes) |
| [`W2H.md`](W2H.md) | Cómo mantener las specs al día en cada cambio (What → How) |
| [`especificar-what.md`](especificar-what.md) | Cómo se escriben specs y pruebas WHAT en esta app (estándar ISWC) |
| [`foundation/`](foundation/README.md) | Specs fundación numeradas (`NN-tema.md`), con requisitos `[W-]`, `[HW-]`, `[HS-]` |
| [`iswc/`](iswc/README.md) | Skills operativas del kit iswc-base (componente, demo, vista, pin) y, en `iswc/kit/`, la skill general con el índice de todos los componentes |

El paso 0 del agente que arregla tests rojos (el protocolo de triaje de refactor) **no está en este repo**: vive en el
kit, en `skills/iswc-foundation/TRIAJE-REFACTOR.md`.

Orden de lectura para un agente: este README → `especificar-what.md` → `iswc/kit/catalog.md`
(qué componentes del kit existen) → la spec fundación del área → la skill de `iswc/` de la tarea.
