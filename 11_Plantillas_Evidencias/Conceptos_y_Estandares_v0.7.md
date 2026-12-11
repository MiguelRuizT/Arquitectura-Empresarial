# Conceptos y estándares específicos

*Complejo Agroindustrial Beta S.A. · Grupo 03 · SI605 Arquitectura Empresarial · 2026-II · Repositorio Pre→H v0.7 · 11 de diciembre de 2026*

| Estándar o concepto | Cómo se usa en Beta | Dónde |
|---|---|---|
| **TOGAF 10 (ADM)** | Ciclo Preliminary → A..H con Requirements Management al centro; entregables ADD, ARS, Roadmap, IMP, Contract, Compliance, Change Request | Todas las carpetas; `X-00..X-07` |
| **ArchiMate 3.2** | Lenguaje de todas las vistas; el modelo se intercambia en Open Exchange (XSD 3.1) y se validan las relaciones con la tabla de ArchiMate 3.2 | `23_Trazabilidad_ADM_Vistas/` |
| **ISO/IEC/IEEE 42010** | Cada vista declara pregunta (viewpoint), concern y lectores (stakeholders); el índice de vistas registra esos campos | `00_Control_Gobierno/View_Register_Pre_H_v0.8.csv` |
| **ISA-95 / IEC 62264** | Niveles L0–L4 para separar campo, control, supervisión, DMZ, empresa y nube (ZT-01..ZT-07) | T-02 · D-V01/D-V02 |
| **IEC 62443** | Zonas y conduits (CD-01..CD-12), rutas prohibidas PX-01..04; el agente vive en ZT-06 sin ruta a OT | T-02 §12 · AG-V04 |
| **MLOps** | Ciclo de vida de AI-M01..M04: datos versionados, registro de modelos, shadow, monitoreo de drift, rollback | AI-01 · AI-05 · IA-V05 |
| **Agente de IA acotado** | Componente que planifica y llama herramientas (TOOL-B01..B11) con permisos explícitos, presupuesto y traza; no decide | AI-01A · AG-V01..V06 |
| **Niveles de autonomía (N0..N4)** | Beta adopta N2: consulta y propone; N3/N4 (actuar) descartados por PR-06 | DEC-67 |
| **HITL / HOTL** | Calidad decide en el ciclo (HITL); el supervisor vigila y puede detener (HOTL) | ESC-V01 |
| **Separación de funciones** | Opera STK-03, decide STK-04, administra STK-07; nadie tiene dos de esos roles | AR-AI-B18 · TST-B24 |
| **Prompt injection, agencia excesiva, fuga** | Riesgos AI-R-B10..B12 con controles y pruebas adversas (referencia OWASP LLM Top 10) | AG-V05 |
| **RAG** | Evaluado y descartado: el agente lee un POE versionado por ID, no un corpus | DEC-66 |
| **Etiquetas de evidencia** | [HP] hecho del caso · [SV] supuesto · [DE] decisión del equipo · [NV] no verificado · [IA] asistido por IA | `00_Control_Gobierno/Reglas_de_evidencia_v1.0.md` |
