# Escritura 1 — PR: Validación de contraseña y medidor de fortaleza

**Objetivo:** Primer borrador de Pull Request (PR) que introduce validación de contraseña y un medidor de fortaleza en el registro de usuarios. Incluye organizador gráfico tipo **Kanban**, issues sugeridos y pasos de trabajo colaborativo, tal como indica la consigna de la **Clase 6**.

---

## Organizador gráfico (Kanban) — Resumen en Markdown

> Puedes editar responsables según tu equipo (Integrante A/B/C).

| **To Do** | **In Progress** | **Review** | **Done** |
|---|---|---|---|
| **Documentar cambios en README**<br>**Responsable:** Integrante A<br>**Riesgos:** Documentación incompleta o confusa.<br>**Criterios de aceptación:** El README incluye sección clara de políticas de contraseñas y uso del medidor.| **Desarrollar componente de barra de fortaleza**<br>**Responsable:** Integrante B<br>**Riesgos:** Problemas de UX/compatibilidad.<br>**Criterios de aceptación:** Indicador en tiempo real y correcto según reglas.| **Integrar validación con Zod**<br>**Responsable:** Integrante C<br>**Riesgos:** Conflictos con validaciones existentes; mensajes poco claros.<br>**Criterios de aceptación:** Reglas en Zod; errores comprensibles; registro exitoso con contraseñas válidas.| **Definir criterios de fortaleza**<br>**Responsable:** Integrante D<br>**Riesgos:** Reglas laxas o demasiado estrictas.<br>**Criterios de aceptación:** Reglas acordadas por el equipo (longitud, clases de caracteres, etc.). |

---

## Organizador gráfico — Diagrama (Mermaid)

> GitHub renderiza Mermaid en Markdown. Este diagrama muestra el flujo típico Kanban de las tareas del PR.

```mermaid
flowchart LR
    subgraph TODO[To Do]
      A[Definir criterios de fortaleza]
      B[Documentar cambios en README]
      C[Escribir pruebas unitarias]
    end
    subgraph INP[In Progress]
      D[Desarrollar barra de fortaleza]
    end
    subgraph REV[Review]
      E[Integrar validación con Zod]
    end
    subgraph DONE[Done]
      F[Acuerdo de reglas de contraseña]
    end

    A --> D
    D --> E
    B --> E
    E --> F
    C --> E
```

---

## Issues sugeridos (crear en la pestaña *Issues* del repo)

1. **Definir criterios de fortaleza de contraseña** — responsable: Integrante D  
2. **Desarrollar componente `PasswordStrengthBar.tsx`** — responsable: Integrante B  
3. **Integrar validación con Zod en `registerSchema`** — responsable: Integrante C  
4. **Documentar en `README.md`** — responsable: Integrante A  
5. **Escribir pruebas unitarias** — responsable: Integrante A/QA

> Los detalles completos están en `docs/issues/` (copia/pega en cada issue).

---

## Cómo trabajar (según consigna)

- **Grupos**: trabajar de forma colaborativa (1er borrador esta semana).
- **Organizador gráfico**: este README + Mermaid funcionan como organizador visual dentro de GitHub.
- **Borrador de PR**: abre un PR con título sugerido `feat(auth): password strength validation + meter` y describe los 5 *movimientos retóricos*:
  1) Purpose, 2) Context, 3) Explanation of changes, 4) Tests/Verification, 5) Gratitude/Politeness.
- **Abreviaturas**: puedes incluir **PTAL**, **LGTM** u otras (evita duplicar las ya usadas por compañeros en el foro).

---

## Texto para Moodle — Actividad 1 (copiar/pegar)

**Escritura 1 — Borrador de PR (trabajo colaborativo + organizador gráfico en GitHub)**

- **Título del PR**: `feat(auth): add password strength validation and live strength meter on sign-up`  
- **Organizador gráfico**: Kanban en el README del repo (incluye Mermaid).  
- **Movimientos retóricos**: Purpose · Context · Explanation of Changes · Tests/Verification · Gratitude/Politeness.  
- **Abreviaturas**: PTAL, LGTM.  
- **Enlace al repositorio**: _[agregar URL del repo de GitHub aquí]_

> Primer borrador publicado esta semana; seguiremos con la versión 2 tras la devolución de la cátedra.

## Meta (Escritura 1)
- Abreviaturas: PTAL, LGTM.
- Kanban: To Do · In Progress · Review · Done.
