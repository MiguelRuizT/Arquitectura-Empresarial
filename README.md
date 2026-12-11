# SI605 PC4 · Grupo 03 · Complejo Agroindustrial Beta (arándano) · Architecture Repository Pre→H v0.8

*Complejo Agroindustrial Beta S.A. · Grupo 03 · SI605 Arquitectura Empresarial · 2026-II · Repositorio Pre→H v0.7 · 11 de diciembre de 2026*

Repositorio del ciclo ADM completo (Preliminary, A, B, C, D, IA transversal, E, F, G, H y Requirements Management) alineado con la **Guía PC4 v1.1**. Formatos: narrativas `.md`, matrices `.csv` (una hoja por archivo, `<libro>__<hoja>.csv`) y modelos ArchiMate `.xml` (Open Exchange, validados contra el XSD). Todo lo nuevo es **propuesta académica [DE]/[SV]**: nada está implantado ni aprobado por el Architecture Board de Beta.

## Versión de presentación v0.8.1 Office (formatos según el repositorio base T&G v6.0)

Mismo contenido que v0.8; solo cambian los formatos, siguiendo al repositorio base del curso: entregables TOGAF en Word (`.docx`); catálogos y matrices en Excel (`.xlsx`; los CSV `<libro>__<hoja>.csv` de un mismo libro son hojas de un solo `<libro>.xlsx`); vistas en PNG; modelo ArchiMate en `.xml` (Open Exchange) sin cambios. Como en la base, se mantienen en `.md` este README, el CHANGELOG y los documentos de control y apoyo, y en `.csv` el MANIFEST (con columnas Hoja, Bytes y SHA-256), el registro e índice de vistas, los inventarios del modelo y las matrices G-M, H-M y RM-M. Las plantillas originales de The Open Group están en `11_Plantillas_Evidencias/Plantillas_TOGAF_Originales/`. IDs, carpetas y nombres no cambian; solo la extensión.



## Qué cambió en v0.8: un solo modelo y solo vistas vigentes

- **Un solo modelo ArchiMate:** `23_Trazabilidad_ADM_Vistas/Beta_Modelo_Unico_Pre_H_v0.8.xml` (174 vistas). Las vistas Baseline/Target de A, B, C y D se integraron en su carpeta 14 (B-V01/B-V02 de B-06 → B-V08/B-V09).
- **Retirado del ZIP:** los XML parciales v0.4 (IA 8 vistas, E, F, G, H, RM), el modelo 21 v0.4, los modelos de 08 y la carpeta de copias v0.6. También las vistas IA-V06 y F-V02, reemplazadas por F-V07. El histórico queda en los ZIP v0.6 y v0.7 de la carpeta del proyecto.
- **Cómo se referencia una vista:** ID de vista → `00_Control_Gobierno/View_Register_Pre_H_v0.8.csv` (archivo XML, PNG y figura del informe) → capítulo en `Matriz_ADM_Informe_Entregable_Ruta_v0.8.xlsx`. Si un documento cita una vista retirada, `Correspondencia_Vistas_Retiradas_v0.8.csv` da la vigente.

## Qué cambió en v0.7 (PC3 → PC4)

- **Capacidad agéntica acotada AI-AG01** (Guía PC4 sec. 4): un agente que investiga alertas de frío con herramientas de solo lectura (AI-M01..M03 incluidos) y entrega un expediente a Calidad, que conserva HOLD y liberación (PR-06). Comparado con la alternativa de reglas ALT-AG-R1. Ver `14_IA_Agentica_ML/01_Entregables_TOGAF/AI-01A_ADD_Agente_Investigacion_Frio_v0.7.docx`.
- **Decisiones DEC-65..72** (propuestas): agente (sustituye parcialmente DEC-39/44), RAG descartado, autonomía N2 y separación de funciones, SBB, priorización, costeo por WP (950 k USD), horizonte 2027–2030 y clasificación de datos.
- **Cadenas §5.1** completas (CAP-01 y agéntica), costos por WP, beneficios con fórmula y verificación, RM-M01 con 51 requisitos y 7 campos.
- **Escenario Target** reescrito con el agente y tres excepciones.
- **13 vistas nuevas sin cruces** (AG-V01..06, ESC-V01..04, E2E-CAP-01, E2E-AG-01, F-V07): el modelo vigente tiene 141 vistas.
- **Control PC4**: MANIFEST con 12 columnas, índice de vistas, matriz ADM–informe–entregable–ruta, registro de fuentes y supuestos, registro de cambios PC3→PC4 y carpeta `11_Plantillas_Evidencias`.
- Detalle: `CHANGELOG.md` y `00_Control_Gobierno/Verificacion_Dictamen_v0.7.md`.

## Por dónde empezar

1. `00_Control_Gobierno/Matriz_ADM_Informe_Entregable_Ruta_v0.8.xlsx`: qué entregable va en qué capítulo del informe y dónde está.
2. `07_Entregables_Integrados/ADD_ARS_Integrado_Pre_H_v0.7.docx`: la arquitectura completa en un documento.
3. `22_Estudio_de_Caso/Estudio_de_Caso_Beta_Pre_H_v0.7.docx`: el escenario Target de punta a punta.
4. `23_Trazabilidad_ADM_Vistas/Indice_Vistas_Trazabilidad_ADM.docx`: guion de vistas y modelo vigente.

## Estructura

| Carpeta | Contenido | Responsable | Carpeta de la Guía PC4 |
|---|---|---|---|
| 00_Control_Gobierno | Governance Log **v1.5** (DEC-01..72, riesgos, cambios, gates), índice de vistas, matriz ADM–informe, fuentes y supuestos, cambios PC3→PC4, verificación del dictamen e integridad del ZIP | Lead Architect | 00_Control |
| 01_Preliminary · 02_Phase_A | PRE-01..06; A-01..06 (A-02 v1.5 con §11 extensión agéntica) | Lead Architect | 01_Preliminary_A |
| 03_Phase_B_Business | B-01..B-09 (B-01 v1.4 con valor por etapa; B-05 v1.6 con roles frente al agente) | Equipo B | 02_Business |
| 04_Phase_C_Data · 05_Phase_C_Application | Catálogos y matrices C1 y C2 (clasificación AR-D04, decisión de portafolio) | Equipo C | 03_Data · 04_Applications |
| 06_Phase_D_Technology | T-00..T-09 (T-02 v0.7 §12 componentes del agente) y catálogos T1 | Equipo D | 05_Technology |
| 07_Entregables_Integrados | C-01..C-06, ADD/ARS integrado v0.7, cadenas E2E v0.7, gap register consolidado (22) | Lead Architect | 03/04/09 |
| 09_Evidencia_Fuentes | Dossier EVD-01..15 | Lead Architect | 11_Plantillas_Evidencias |
| 11_Plantillas_Evidencias | Mapa plantilla→entregable, bibliografía, conceptos y estándares, bitácora IA, originales (pendiente) | Lead Architect | 11_Plantillas_Evidencias |
| 14_IA_Agentica_ML | AI-01 (ML), **AI-01A (agente)**, AI-05; catálogos AI-00..07 (16 hojas); extractos XML (ML v0.4 y agente v0.7) | Pablo | 06_IA_Agentica |
| 15_Phase_E · 16_Phase_F | E-01..04, F-01..06 y matrices EF v0.7 | Miguel · Rubén | 07_E_F |
| 18_Phase_G · 19_Phase_H | G-01..06, G-M01..06; H-01..04, H-M01..04 | Jesús · Cristian | 08_G_H |
| 20_Requirements_Management | RM-01, RM-02, RM-M01 (51 requisitos), RM-M02, RM-M03 | Jens | 09_Requirements |
| 22_Estudio_de_Caso | Escenario Target con agente | Lead Architect | informe cap. 6 |
| **23_Trazabilidad_ADM_Vistas** | **Modelo único `Beta_Modelo_Unico_Pre_H_v0.8.xml` (174 vistas en 15 carpetas)**, PNG por carpeta, índice e inventarios de elementos y relaciones | Lead Architect | 10_Modelos |

La numeración sigue el reparto del grupo; la equivalencia con las carpetas sugeridas por la guía está en `00_Control_Gobierno/Mapa_Estructura_Guia_PC4_v0.8.xlsx`.

## Modelos ArchiMate

| Archivo | Contenido | Uso |
|---|---|---|
| `23_Trazabilidad_ADM_Vistas/Beta_Modelo_Unico_Pre_H_v0.8.xml` | 746 elementos, 2623 relaciones, 174 vistas en 15 carpetas | **Único modelo vigente.** Abrir en Archi: *File › Import › Open Exchange XML Model* |
| `14_IA_Agentica_ML/03_Modelos_ArchiMate/Beta_IA_Agentica_Vistas_v0.7.xml` | Extracto de solo lectura con las 13 vistas agénticas y de escenario (mismos IDs) | Revisión rápida; si difiere, manda el modelo único |

Prefijos: `id-` (A/B), `c-` (C), `d-` (D), `ai-` (IA ML), `ag-` (agente, v0.7), `e-`/`f-`/`g-`/`h-`/`rm-` (E–H, RM), `adm-` (fases, gates, entregables); relaciones `x-rel-`, `tr-rel-`, `ag-rel-`.

## Pendientes del grupo

1. Aprobación del Board de DEC-15..29, DEC-32/37/38, PR-06 y DEC-39..72; designar Data Steward y owner del modelo y del agente.
2. Firmas de contratos CTR-01..04 (G-02 es propuesta, no firmada) y revisión cruzada.
3. Exportar el `.archimate` nativo desde Archi (DEBT-B03 / CHG-P18) y colocar las plantillas TOGAF originales (DEBT-B05).
4. Ninguna prueba (PT, TST, CT) está ejecutada; BEN-09/10 son supuestos hasta un shadow con alertas reales (DEBT-B06).
5. NV-T01..07, línea base de merma y de tiempo de investigación, fechas de olas con STK-02/STK-03.
6. Renombrar el ZIP final según la guía: `PC4_Grupo03_Beta_Architecture_Repository_v1.0.zip`, junto con el informe `.docx` de la misma versión.
