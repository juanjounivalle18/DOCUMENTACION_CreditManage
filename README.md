# DOCUMENTACION_CreditManage
Aqui encontraras la documentacion del proyecto de desarrollo CreditManage, la funcion de este es implementar una solución unificada que automatiza la gestión de créditos, clientes, facturación y cobros, reduciendo errores, mejorando la eficiencia operativa y facilitando reportes oportunos para la toma de decisiones.
# PERT Logic Network

Based on the provided operational diagram and table, here is the PERT/CPM analysis for the project structure.

## Activity Table

| Actividad | Descripción | Predecesoras | Duración (semanas) |
| :---: | :--- | :---: | :---: |
| **A** | Fijar objetivos | - | 2 |
| **B** | Gestión de clientes | A | 5 |
| **C** | Adquisición de infraestructura | A | 10 |
| **D** | Preparación de la infraestructura | B | 6 |
| **E** | Pruebas de carga | B, C | 4 |
| **F** | Preparación de herramientas | D | 2 |
| **G** | Fase de Inicio | E, F | 2 |
| **H** | Sprint 1 | G | 3 |
| **I** | Sprint 2 | H | 3 |

## Diagrama de Red (Network Diagram)

```mermaid
graph LR
    Inicio((INICIO)) --> A
    A(A - 2 sem) --> B(B - 5 sem)
    A --> C(C - 10 sem)
    B --> D(D - 6 sem)
    B --> E(E - 4 sem)
    C --> E
    D --> F(F - 2 sem)
    E --> G(G - 2 sem)
    F --> G
    G --> H(H - Sprint 1 - 3 sem)
    H --> I(I - Sprint 2 - 3 sem)
    I --> Fin((FIN))

    classDef critical fill:#f9f,stroke:#333,stroke-width:2px;
    class A,C,E,G,H,I critical
```

## Structure of the PERT Nodes

As according to the standard used in the reference:
* **Top-Left**: Early Start (Fecha de inicio temprana)
* **Top-Right**: Early Finish (Fecha de finalización temprana)
* **Center**: Activity Name (Actividad)
* **Bottom-Left**: Late Start (Fecha de inicio tardía)
* **Bottom-Center**: Duration (Duración de la actividad)
* **Bottom-Right**: Late Finish (Fecha de finalización tardía)
* **Middle-Left/Right logic**: Slack (Holgura)

### Critical Path Analysis
Based on the earliest and latest possible starts/finishes:
1. **Ruta Crítica**: **A -> C -> E -> G -> H -> I**
2. **Duración estimada del trayecto crítico**: 2 + 10 + 4 + 2 + 3 + 3 = **24 semanas.**
3. **Holguras**:
   - Actividades en la ruta crítica (A, C, E, G, H, I) tienen **Holgura = 0**.
   - Actividad B: inicio temprano=2, fin temprano=7. Puede retrasarse para que D termine a la par de E.
  


# reporte del sprint — control de valor ganado (evm)

## 1. contexto del proyecto
- equipo: ___________________
- sprint #: ______   período: ____ / ____
- meta del sprint: __________________________________________________________

## 2. resumen ejecutivo (al corte)
- estado general: ☐ verde ☐ ámbar ☐ rojo — criterio: _________________________
- principales riesgos/bloqueos: _____________________________________________
- decisiones tomadas: _______________________________________________________

## 3. métricas clave
- BAC total: ________  |  PV: ________  |  EV: ________  |  AC: ________
- SV = EV - PV: ________  |  CV = EV - AC: ________
- SPI = EV/PV: ________  |  CPI = EV/AC: ________
- EAC = BAC/CPI: ________  |  ETC = EAC - AC: ________

> Fuente: archivo **Plantilla-EVM-Sprint.xlsx** (hojas *WBS*, *Costos*, *Métricas*).

## 4. WBS y definición de hecho (DoD)
- regla de ganancia por entregable: ☐ 0/100 ☐ 50/50 ☐ 20/80 ☐ por checklist
- evidencia mínima de DoD por tipo:
  - feature: código + pruebas + deploy a *staging* + validación funcional
  - bug: caso reproducible + test + fix + verificación
  - tech: tarea infra/config con validación funcional asociada

## 5. gráficos sugeridos (opcional)
- curva S (PV/EV/AC) al corte
- burnup/burndown de historias o puntos

## 6. enlaces de evidencia
- repositorio: ______________________
- ambiente staging/producción: ______________________
- tablero (jira/linear/openproject): ______________________

## 7. acuerdos para el siguiente sprint
- mejoras de proceso: ______________________________________________________
- cambios de alcance/prioridad: ____________________________________________

---
> complete primero la hoja **WBS** y la fecha de corte en **Costos**; luego lea la hoja **Métricas** para interpretar resultados.
