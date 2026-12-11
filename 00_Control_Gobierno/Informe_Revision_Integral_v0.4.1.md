> **Nota v0.8:** los IDs de vista de este documento histórico son los de su fecha (v0.4/v0.4.1 o B-06 v1.4). Su equivalente vigente está en `00_Control_Gobierno/Correspondencia_Vistas_Retiradas_v0.8.csv`.

# Informe de revisión integral · Repositorio Pre→H v0.4.1

*Complejo Agroindustrial Beta S.A. · Grupo 03 · SI605 Arquitectura Empresarial · 2026-II · 9 de diciembre de 2026*

| Campo | Valor |
|---|---|
| Objeto revisado | `SI605_PC4_Grupo03_Beta_Arandano_Repository_Pre_H_v0.4` (Preliminary, A, B, C, D, IA transversal ML, E, F, G, H y Requirements Management) |
| Criterios | TOGAF Standard 10: propósito, objetivos, pasos y entregables de cada fase, según el texto del curso *Enterprise Architecture Foundation* (Palladio Consulting). Repositorio modelo T&G v6.0. Semana 10 (IATC, AI-00..AI-07). Guías PC2 y PC3. Sesiones E/F y G/H/RM del curso. |
| Resultado | **Conforme con observaciones.** Se encontraron 7 grupos de hallazgos y todos se corrigieron en v0.4.1 (CHG-R01..CHG-R07). Lo que queda pendiente no lo puede cerrar el equipo de arquitectura: aprobaciones del Board, firmas y datos reales. |

## 1. Cómo se revisó

1. **Entregables por fase.** Se compararon los entregables que TOGAF pide en cada fase con los archivos del repositorio. El resultado está en `Matriz_Conformidad_TOGAF_v0.4.1.xlsx`. Para E, F, G, H y RM se revisó cada paso del ADM; cada documento principal tiene ahora un *Anexo R* que indica dónde queda evidenciado cada paso.
2. **Repositorio modelo v6.0.** Se comparó carpeta por carpeta y hoja por hoja (E_*, F_*, G-M*, H-M*, RM-M* y AI-00..07).
3. **Trazabilidad automática.** Un script leyó los 425 archivos .md y .csv. Hizo tres cosas:
   - Comprobó que cada ID citado en 00, 14 a 22 tenga una definición.
   - Recorrió la cadena DRV → REQ → GAP → WP → Contrato → CT → BEN → SEN/CR.
   - Comparó las cláusulas de F-06 con las de G-02.
4. **Modelos ArchiMate.** Los 10 XML se validaron de cuatro formas:
   - contra el XSD de Open Exchange 3.1;
   - contra la tabla de relaciones permitidas de ArchiMate 3.2;
   - buscando IDs duplicados;
   - buscando nodos y conexiones rotos.

## 2. Resultado por fase

| Fase | Entregables TOGAF | Estado | Hallazgo y corrección |
|---|---|---|---|
| Preliminary | Organizational Model, Tailored Framework, Principles, Request for Architecture Work, Architecture Repository | Conforme | Ya corregido en PC2. Sin cambios. |
| A | Architecture Vision, Statement of Architecture Work, Communications Plan, Capability Assessment | Conforme | El Business Transformation Readiness Assessment se completa en F_Readiness (RD-01..08). Es válido porque TOGAF lo retoma en E y F. |
| B | Baseline y Target, gap analysis, requisitos, componentes de roadmap | Conforme | Sin cambios. |
| C | Catálogos, matrices y diagramas de datos y aplicaciones; ARS; roadmap candidates | Conforme | Sin cambios. |
| D | Tecnología baseline y target, NFR, gaps, roadmap candidates | Conforme | Los NFR-T01..T11 no estaban en el catálogo único de requisitos → **CHG-R03**. |
| IA (ML) | AI-00..AI-07 (IATC) | Corregido | Faltaba **AI-02 Data lineage** → hoja 12_Linaje_Datos_ML (LIN-01..08) → **CHG-R04**. |
| E | Architecture Roadmap: WP, implementation factors, gaps-soluciones-dependencias, Transition Architectures; borrador del IMP | Corregido | Faltaban tres matrices TOGAF: E_Factores_Implementacion, E_Interoperabilidad y E_Consolidado_Gaps_Soluciones_Dependencias. Faltaban también la estrategia de implementación y migración (E-03) y la tabla de 11 pasos (E-01) → **CHG-R05**. |
| F | IMP final, valor de negocio, costos, riesgo, Implementation Governance Model, contratos y lecciones | Corregido | Faltaban el riesgo inicial y residual con la escala de TOGAF (efecto × frecuencia), las lecciones aprendidas (paso 7) y los marcos de gestión (paso 1) → **CHG-R05**. Cinco WP no tenían contrato → **CHG-R01**. |
| G | Contratos, Compliance Assessment, checkpoints, PIR | Corregido | WP-10 no tenía prueba de conformidad → CT-AI-07 (**CHG-R02**). Faltaba el *Business Users' Architecture Contract* → CTR-04 (**CHG-R01**). Se agregaron las tres salidas de una revisión de cumplimiento (cumplir, dispensa, cambio) y las checklists (**CHG-R06**). |
| H | Realización de valor, monitoreo, riesgos, CR, gobierno del cambio | Corregido | Se agregaron la tabla de 7 pasos y el criterio de TOGAF para decidir entre actualizar la arquitectura o abrir un nuevo ciclo ADM (simplificación, incremental o re-arquitectura) → **CHG-R06**. |
| RM | Architecture Requirements Repository y Requirements Impact Assessment/Statement | Corregido | Se agregó el RIS con número de repositorio y versión (RIS-CR-01 v1), las fases a revisitar y la tabla de 10 pasos. El catálogo pasa de 30 a **41 requisitos** → **CHG-R03** y **CHG-R06**. |

## 3. Trazabilidad de punta a punta

| Eslabón | Resultado tras la corrección |
|---|---|
| Driver → requisito | DRV-01..DRV-04 llegan todos a RM-M01 (por origen directo o a través de REQ y AR). |
| Requisito → gap | 41 de 41. REQ-03 está diferido con dispensa DSP-02 (CD-11) y no tiene gap activo. |
| Gap B/C/D → E | 19 de 19 gaps de los registros B, C y D están consolidados en E_Gaps. GAP-AI01 y GAP-AI02 nacen en IA. Total: 21. |
| Gap → WP | 21 de 21. E_Gaps y E_WP coinciden en ambos sentidos. |
| WP → priorización, roadmap y plateau | 10 de 10. |
| WP → contrato | **10 de 10** (antes 5 de 10): CTR-01 cubre WP-02..04, CTR-02 cubre WP-05, CTR-03 cubre WP-07..10 y CTR-04 cubre WP-01 y WP-06. |
| WP → prueba de conformidad CT | **10 de 10** (antes 9 de 10): CT-01..10 y CT-AI-01..07. |
| Cláusulas F-06 = G-02 | Idénticas: CL-01..CL-18 en F_Clausulas y G-M06. |
| SBB de E → SBB de G | 9 de 9, más PROTO-01, que es el prototipo y no un SBB de producción. |
| Beneficio → owner y WP | 6 de 6. Se vigilan en H con SEN-01..05. |
| CR → requisitos e impacto | Un solo CR-01 en H-M01 y en RM-02/RM-M02, con RIS-CR-01 v1. |
| DEC y RSK citados | 0 referencias rotas. DEC-01..64 y 31 riesgos en el Governance Log v1.4. |

**Ejemplo de recorrido (REQ-02, eventos auditables).** El recorrido completo, de punta a punta:

1. DRV-01 → GOAL-01
2. REQ-02 → AR-A01 / AR-D02
3. AR-T01, AR-T04, AR-T06, NFR-T01
4. GAP-B02 → WP-04 / WP-05
5. SBB-01..03 → CTR-01 / CTR-02 (CL-01..CL-08)
6. CT-02, CT-05 → BEN-01, BEN-03
7. SEN-01, SEN-02 → CR-01 (si cambia la frecuencia de lectura)

**Referencias no resueltas que se aceptan.** Todas son históricas y están explicadas en el mismo archivo donde aparecen:

- DEC-C01..C03 son alias de la Fase C (hoja Decision_Alias).
- GAP-1 y GAP-2 son equivalencias del PC1.
- GAP-A07 se registra a propósito como un ID «que no existe».
- CT-1 es una etiqueta de un caso ilustrativo de C.

## 4. Modelos ArchiMate

| Archivo | Elementos / relaciones / vistas | XSD | Relaciones válidas (ArchiMate 3.2) |
|---|---|---|---|
| 21/Beta_PC4_Modelo_ArchiMate_Pre_H_v0.4.xml | 530 / 1 499 / 56 | Válido | 0 inválidas |
| Extractos 14, 15, 16, 18, 19 y 20 | Mismos IDs que el modelo único | Válidos | 0 inválidas |
| 08/A-VIEW-05_06 v1.0 | 31 / 63 / 2 | Válido | 0 inválidas |
| 08/B-06 v1.4 y 08/C_D v0.3 (históricos) | — | Válidos | 1 heredada: id-r014 (Serving de ValueStream a BusinessActor), corregida solo en el modelo único (CHG-X02) |

Las vistas F-V04 y G-V01 muestran ahora CTR-04, el Data Steward como firmante y los 10 WP con su contrato.

## 5. Comparación con el repositorio modelo v6.0

- **Misma estructura de carpetas**: 00 a 09 heredadas, y 14, 15, 16, 18, 19, 20, 21 y 22. La carpeta 17 de T&G (modelo E/F aparte) no se replica porque el modelo único de la carpeta 21 la contiene.
- **Formatos.** v6.0 entrega .docx y .xlsx. El Grupo 03 entrega .md y .csv, una hoja por archivo, como pidió el equipo.
- **Hojas de v6.0 que están todas.** E_Gaps, E_ABB_SBB, E_WP, E_Dependencias, E_Transition, F_Priorizacion, F_Readiness, F_Roadmap, F_Beneficios, F_RAID, F_Costos, G-M01..M03, H-M01..M02, RM-M01..M02 y AI-00..07.
- **Lo que Beta agrega sobre v6.0**: G-M04..M06, H-M03..M04, RM-M03 y las 5 matrices de la revisión.
- **La carpeta 03 de v6.0** (Architecture Repository: Decision/Risk Log, requisitos, trazabilidad) equivale en Beta a 00_Control_Gobierno (Governance Log v1.4, Architecture_Repository_Clases_v0.4) más 20_Requirements_Management.

## 6. Pendientes que no puede cerrar la arquitectura

1. Aprobación del Architecture Board de DEC-15..29, DEC-32/37/38, PR-06 y DEC-39..64.
2. Firmas de CTR-01..04 (G-02): Sponsor, Lead Architect, STK-04, Data Steward y responsable de la entrega.
3. Formato de evidencia para importadores (REQ-03, DSP-02), datos reales de merma y rechazo (RSK-09), NV-T01..07 y cotizaciones para reemplazar los costos simulados.
4. Corregir id-r014 en B-06 v1.4. Importar el modelo único en Archi y reordenar las vistas.
5. Ninguna prueba (PT, TST, CT) se ha ejecutado. Los estados «No evaluado» y las no conformidades NC-B01/NC-B02 son simulados para la evaluación.
