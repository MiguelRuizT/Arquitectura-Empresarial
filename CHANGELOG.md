# CHANGELOG · Repository Pre→H

## v0.8.1 Office · Formatos según el repositorio base T&G v6.0 (11 de diciembre de 2026)

- Conversión por script, sin cambios de contenido. Entregables `.md` → `.docx` (portada, índice, tablas con formato); catálogos y matrices `.csv` → `.xlsx` (un libro por familia `<libro>__<hoja>`); vistas PNG; modelo `.xml` intacto.
- Igual que la base: README, CHANGELOG, documentos de control (00) y de apoyo (11, 14/04) siguen en `.md`; MANIFEST, View Register, índice de vistas, inventarios del modelo, correspondencia de vistas, bitácora IA, mapa de plantillas y matrices G-M/H-M/RM-M siguen en `.csv`.
- MANIFEST con columnas Hoja, Bytes y SHA-256 (como MANIFEST_INTEGRAL de la base).
- Plantillas originales de The Open Group copiadas sin modificar desde la base (carpeta 13) a `11_Plantillas_Evidencias/Plantillas_TOGAF_Originales/` (atiende la parte de archivos de DEBT-B05).



## v0.8 · Un solo modelo y solo vistas vigentes (11 de diciembre de 2026)

- Modelo único `Beta_Modelo_Unico_Pre_H_v0.8.xml`: 174 vistas = 128 de trazabilidad − IA-V06 − F-V02 + 13 agénticas/escenario + 35 Baseline/Target de A, B, C y D integradas (carpeta 14_Baseline_Target_A_B_C_D; B-V01/B-V02 de B-06 → B-V08/B-V09). Se agregaron 19 elementos y 61 relaciones que solo existían en los modelos de A y B. XSD válido.
- Retirados: 08_ArchiMate_Modelos, 21_Modelo_Integrado_Final, 99_Superseded_v0.6, los XML parciales de 14, 15, 16, 18, 19 y 20 y el reporte de validación v0.4. El histórico queda en los ZIP v0.6 y v0.7.
- `Correspondencia_Vistas_Retiradas_v0.8.csv`: cada vista retirada y su reemplazo. Las referencias en los documentos se actualizaron (CHG-P19..P21).
- Referencias a vistas (CHG-P22): ningún documento vigente apunta ya a una vista retirada. Las que lo hacían (gates E-F y F-G, F-04, F-06, G-02, G-06, H-02, RM-02, RM-M02, AI-05, matriz ADM–informe, control de vistas E/F, catálogo IA y B-V01/B-V02 de B-06 en Pre, A, C y 07) apuntan a la vista vigente; en Correspondencia los IDs retirados llevan el sufijo «(v0.4, retirada)» para no confundirse con el ID vigente.
- View Register, índice, MANIFEST, matriz ADM–informe y README apuntan solo al modelo único. Nuevos inventarios de elementos y relaciones en la carpeta 23.

## v0.7 · PC3 → PC4: dictamen y Guía PC4 v1.1 (11 de diciembre de 2026)

Base: v0.6. Cada cambio está en `00_Control_Gobierno/Registro_Cambios_PC3_PC4_v0.7.csv` (CHG-P01..P18) y la comprobación de cada hallazgo en `Verificacion_Dictamen_v0.7.md`. Las copias anteriores de los archivos modificados o renombrados están en `99_Superseded_v0.6/`.

- **IA agéntica (Opción A):** AI-01A ADD del agente AI-AG01; catálogos AI-00..07 ampliados (oportunidades AI-OP-B06/B07, permisos PERM-B10..B18, riesgos AI-R-B10..B16, requisitos AR-AI-B11..B19, pruebas TST-B13..B24, herramientas TOOL-B01..B11, matriz agente–requisito–riesgo–control–prueba–responsable, métricas OBS-AG-01..06). Carpeta 14 renombrada `14_IA_Agentica_ML`.
- **Decisiones:** DEC-65..72 (propuestas). DEC-39 y DEC-44 quedan sustituidas parcialmente por DEC-65.
- **E/F:** E_WP con criterio, CT, responsable y costo; WP-11, GAP-AI03 (22 brechas), SBB-10/11, T3+AG; F_Priorizacion con costo y dependencia (DEC-69); F_Costos por WP (870 → 950, DEC-70); F_Beneficios con 20 campos y BEN-07..10; W3+AG, GM-3+, horizonte 2027–2030 (DEC-71).
- **G/H/RM:** CT-AI-08..12, CP-06, CL-19..22 (CTR-03 ampliado; G-02 «propuesta, no firmada»); SEN-06, CR-04, DEBT-B05/B06; RM-M01 con 7 campos y 51 requisitos.
- **Pre..D:** A-02 §11 extensión agéntica; B-01 valor por etapa y enlace agéntico; B-05 roles; C-02 §2.6.9 y C-03 AR-D04 (clasificación); C1/C2/T1 con clasificación, decisión de portafolio, AC-10 y T-COMP-18..20.
- **Integración:** ADD_ARS integrado reescrito (rutas, efecto de cambios entre dominios, 19/21/22 brechas); cadenas §5.1; estudio de caso con agente y excepciones.
- **Modelo:** `Beta_Trazabilidad_ADM_v0.7.xml` = v0.6 + 113 elementos `ag-*` + 209 relaciones `ag-rel-*` + 13 vistas nuevas (141 en total) con ruteo ortogonal y **0 cruces**; XSD válido, 0 relaciones inválidas en ArchiMate 3.2, 0 referencias rotas. Extracto `Beta_IA_Agentica_Vistas_v0.7.xml`.
- **Control:** MANIFEST con 12 columnas; View Register de 174 vistas; matriz ADM–informe–entregable–ruta; registro de fuentes y supuestos; mapa de carpetas de la guía; verificación de integridad; carpeta `11_Plantillas_Evidencias`.
- README: se elimina «No existe guía oficial de la PC4».
- **Pendiente:** `.archimate` nativo (requiere Archi) y plantillas originales.

## v0.6 · Vistas más legibles: menos cruces de líneas (9 de diciembre de 2026)

- `23_Trazabilidad_ADM_Vistas/Beta_Trazabilidad_ADM_v0.6.xml` reemplaza a v0.5. Mismos 614 elementos y 2 353 relaciones; ahora 128 vistas. El XSD es válido, hay 0 relaciones inválidas y 0 referencias rotas.
- Nueva disposición automática:
  - el orden de cada columna se calcula para minimizar cruces (baricentro y ajuste por intercambio);
  - cada elemento se alinea con sus vecinos en una rejilla fija;
  - las secuencias P-01→P-12, E1→E7 y W0→W3 se mantienen en su orden natural.
- 10 vistas usan anidamiento en lugar de líneas (X-01, PRE-V05, C-V10, D-V01, D-V02, D-V07, D-V11, E-V07, F-V01, H-V06).
- Las relaciones que saltan una columna se dibujan con quiebres por los pasillos entre filas (692 bendpoints).
- Las vistas con más de 30 elementos se partieron en partes a/b/c: PRE-V03, B-V06, D-V08, E-V03, G-V06, G-V10, RM-V02, RM-V05 y E2E-REQ-02.
- Se reordenaron columnas y se acotaron elementos en D-V04, E-V08..11, F-V03, G-V02..05, H-V03 y RM-V01..03.
- `Vistas_PNG/` e índice regenerados; el índice agrega la sección «Cómo se ordenaron las vistas».

## v0.5 · Vistas de trazabilidad del ciclo ADM completo (9 de diciembre de 2026)

- Nueva carpeta `23_Trazabilidad_ADM_Vistas`. Contiene `Beta_Trazabilidad_ADM_v0.5.xml`: 614 elementos, 2 353 relaciones y 117 vistas. El XSD es válido y hay 0 relaciones inválidas en ArchiMate 3.2.
- Reutiliza todos los IDs del modelo único v0.4.1 y agrega lo siguiente:
  - las fases ADM (`adm-PH-*`), 8 gates (`adm-GT-*`), los concerns C01..C06 (`adm-CN-*`) y 57 entregables (`adm-D-*`);
  - 854 relaciones entre fases (`tr-rel-*`).
- Las vistas están organizadas en 13 carpetas: mapa del ADM, Preliminary, A, B, C, D, IA, E, F, G, H, RM y recorridos de punta a punta. Los recorridos son 6 por requisito, 10 por WP y 4 por driver.
- `Vistas_PNG/<carpeta>/` tiene una imagen por vista.
- `Indice_Vistas_Trazabilidad_ADM.docx` y `.csv` traen el guion de presentación y el catálogo de vistas.

Consolidación de las versiones corregidas de Pre/A/B (PC2) con la Fase C v0.3 (PC3) en un único repositorio. El detalle de los cambios de Phase C está en `07_Entregables_Integrados/CHANGELOG_Fase_C_v0.3.md`; el de Pre/A/B, en `00_Control_Gobierno/Historial_correcciones_Pre_A_B_8dic2026.md`.

## v0.4.1 · Revisión integral contra TOGAF, el repositorio v6.0 y la trazabilidad (9 de diciembre de 2026)

Cambios CHG-R01..CHG-R07 del Change_Log v1.4. Detalle y resultados de las verificaciones en `00_Control_Gobierno/Informe_Revision_Integral_v0.4.1.md`.

## v0.4 · Integración de IA transversal (ML), E, F, G, H y RM (9 de diciembre de 2026)

| ID | Ámbito | Cambio | Estado | Responsable | Fuente |
|---|---|---|---|---|---|
| CHG-AI01 | IA transversal | El mecanismo de IA es ML (no RAG); AI-V02, AI-V03 y AI-V06 se renombran a datos y linaje ML, permisos ML y auditoría de alerta | Aplicado (DEC-39, DEC-44) | Pablo · Lead Architect | AI-01 v0.4 |
| CHG-AI02 | IA transversal | Nuevos AC-06..AC-09, AS-06..AS-09, T-ABB-07, c-AI-DO01..06, GAP-AI01/02 y AR-AI-B01..B10 (prefijo ai- en el modelo) | Propuesta | Pablo | AI-01/AI-05 v0.4 |
| CHG-E01 | Fase E | Transiciones T0 → T1 → T2 → T2+ML → T3; no se usa TA-1/TA-2 (TA-1..5 son servicios de A-05) | Propuesta (DEC-50) | Miguel | E-03 v0.4 |
| CHG-E02 | Fase E | WP-01..WP-10 (WP-07..10 desde AI-RC01..04); causas CAU-01..06; SBB-01..09 con Make/Buy/Reuse | Propuesta (DEC-45..49) | Miguel | E-01..E-04 v0.4 |
| CHG-F01 | Fase F | Waves W0, W1, W2, W2+ML, W3; gates GM-0..GM-4 (no G1..G7, ya usados en el gate B → C); BEN-01..06; RD-01..08 | Propuesta (DEC-51..54) | Rubén | F-01..F-05 v0.4 |
| CHG-F02 | Fase F / G | Cláusulas de contrato en una sola tabla (F_Clausulas): F-06 es la plantilla y G-02 firma las mismas cláusulas | Aplicado (DEC-55) | Rubén · Jesús | F-06 = G-02 |
| CHG-G01 | Fase G | Hallazgos NC-B01/NC-B02 y dispensas DSP-01/DSP-02 (no EX-0x, ya usados en DO-08); CT-01..10 y CT-AI-01..07 | Propuesta (DEC-56..59) | Jesús | G-03, G-04 v0.4 |
| CHG-H01 | Fase H / RM | Un solo CR-01 (lecturas CABSA cada 1 min) registrado en H-M01 y evaluado en RM-02; CR-02 mantenimiento; CR-03 rechazado | Propuesta (DEC-60..62) | Cristian · Jens | H-02, RM-02 v0.4 |
| CHG-RM01 | RM | Catálogo único de requisitos con estado de especificación y de realización separados | Propuesta (DEC-63, DEC-64) | Jens | RM-01 v0.4 |
| CHG-X01 | Modelo | Modelo único Pre→H v0.4 (C + D + IA + E + F + G + H + RM, 56 vistas); extractos por fase con los mismos IDs | Aplicado | Grupo 03 | 21_Modelo_Integrado_Final |
| CHG-X02 | Modelo (B-06 heredado) | id-r014 VS E7 → STK-08 era Serving (inválido en ArchiMate 3.2); en v0.4 pasa a Association. Corregir también en B-06 v1.4 | Aplicado en v0.4; pendiente en B-06 | Integrante B-06 | Reporte_Validacion_Modelo_v0.4 |
| CHG-X03 | Reparto | La carpeta 17 del modelo T&G (44 vistas E/F) no se replica: el modelo único de 21 la reemplaza | Aplicado | Grupo 03 | README v0.4 |
| CHG-R01 | Revisión integral (F/G) | WP-01, WP-02, WP-03, WP-06 y WP-10 no tenían contrato: CTR-01 cubre WP-02..04; CTR-03 cubre WP-07..10; nuevo CTR-04 Business Users' Architecture Contract (WP-01, WP-06) con CL-15..CL-18 | Aplicado v0.4.1 | Rubén · Jesús | F-06 = G-02 · F_Clausulas · G-M06 |
| CHG-R02 | Revisión integral (G) | WP-10 no tenía prueba de conformidad: CT-AI-07 (AR-AI-B10, AUC ≥0,75, TST-B12) | Aplicado v0.4.1 | Jesús · Pablo | G-M02 · G-03 |
| CHG-R03 | Revisión integral (RM) | NFR-T01..T11 entran al catálogo único RM-M01 (30 → 41 requisitos) con gap, WP, contrato y CT | Aplicado v0.4.1 | Jens | RM-M01 · RM-01 |
| CHG-R04 | Revisión integral (IA) | Faltaba el artefacto IATC AI-02 Data lineage: hoja 12_Linaje_Datos_ML (LIN-01..08) | Aplicado v0.4.1 | Pablo | AI-01 Anexo R |
| CHG-R05 | Revisión integral (E/F) | Artefactos TOGAF agregados: Implementation Factor Assessment (E), interoperabilidad (E), Consolidated Gaps-Solutions-Dependencies (E), riesgo inicial/residual con escala TOGAF (F), lecciones aprendidas (F), estrategia de implementación (E-03) y marcos de gestión (F-03) | Aplicado v0.4.1 | Miguel · Rubén | E-01, E-03, F-03 Anexo R |
| CHG-R06 | Revisión integral (G/H/RM) | Tablas de conformidad con los pasos TOGAF; salidas de compliance (cumplir / dispensa / cambio); criterio actualización vs nuevo ciclo; Requirements Impact Statement con número y versión | Aplicado v0.4.1 | Jesús · Cristian · Jens | G-01, H-01, RM-01, RM-02 Anexo R |
| CHG-R07 | Revisión integral (00) | Matriz_Conformidad_TOGAF_v0.4.1 e Informe_Revision_Integral_v0.4.1 | Aplicado v0.4.1 | Lead Architect | 00_Control_Gobierno |

Governance Log v1.3 → v1.4; View_Register_C_D_v0.3 → View_Register_Pre_H_v0.4 (60 vistas); MANIFEST regenerado.

## Integración de Phase D (v0.3) (9 de diciembre de 2026)

La Fase D del grupo (T-00..T-09 v0.1 en .docx, T1 v0.3 y T2 v0.2 en .xlsx y 11 XML sueltos) se reconstruyó en `.md` / `.csv` / `.xml`, revisada contra la guía PC3 (actividades G a K, T-ART01..08, vistas T-V01/T-V02 Baseline y Target, X-V01/X-V02, gate D → E) y alineada con los IDs vigentes de B v1.4–1.5 y C v0.3. La tabla completa de equivalencias v0.1 → v0.3 está en `06_Phase_D_Technology/T1_Technology_Catalogos_Matrices_v0.3.xlsx [hoja Equivalencias_D]` (28 filas).

| # | Cambio | Motivo |
|---|---|---|
| 1 | Nueva carpeta 06_Phase_D_Technology: T-00..T-09 v0.3 (.md) y libros T1 (33 hojas) y T2 (5 hojas) en .csv | Formato pedido y estructura §4.1 |
| 2 | El modelo de C se amplía con D en un único `Beta_PC3_Modelo_ArchiMate_C_D_v0.3.xml` (300 elementos, 882 relaciones, 31 vistas; prefijo `d-`) y se retira `Beta_PC3_Fase_C_Modelo_ArchiMate_v0.3.xml` | Actividad J: un solo modelo; los 11 XML del grupo tenían T-V01 mal formado y relaciones de ArchiMate 2 (UsedBy) |
| 3 | Vistas renombradas según la guía: T-V01 = despliegue y T-V02 = redes (cada una B y T); las demás pasan a T-ART04..07, T-CONT, T-RC, T-TRZ, T-STD | T-V02 del grupo era ISA-95 y faltaban T-V01-T y T-V02-B |
| 4 | X-V01 llega hasta tecnología; X-V02-C y la X-V02 de 4 capas se unen en una sola X-V02 de impacto | Guía PC3 §4.5 |
| 5 | Zonas y conduits: un solo esquema ZT-01..07 y CD-01..11 (DEC-26); CD-11 externos nuevo y diferido | T-07 y T-08 usaban dos esquemas Z0..Z5 en conflicto y el mismo CD con dos significados |
| 6 | Escenarios E1..E4 → ESC-01..04; T-ABB01/02 → T-ABB-02/03; NFR-T únicos (01..11); N-T13 RFID integrado en N-T03 | Choques con etapas E1..E7, formato del catálogo y DEC-29 |
| 7 | Nombres de AC-01..05, APP-05/APP-10, etapas E2/E4/E5/E6 y DO-02 alineados con C2 v0.3 y B-06 v1.4; ubicaciones como LOC-T, no como DO | D usaba nombres de C v0.1 y confundía objetos de datos con ubicaciones |
| 8 | Requisitos tecnológicos AR-T01..08 (= REQ-T) y GAP-T con los campos de la guía; T-ABB-01..06 con servicio, interfaces, NFR, SBB candidato, GAP y AR; alternativas ALT-T01/02 con trade-off | Actividades H e I |
| 9 | Trazabilidad B → C → D por AR-T (T2), Gap Register consolidado B/C/D (19 gaps) y 3 recorridos E2E driver → tecnología | Mínimo 2 recorridos E2E y GAP/REQ trazables |
| 10 | Governance Log v1.2 → v1.3: Change Log con CHG-D01..08, Gate D → E con evidencia y condiciones GD-01..05, fila D → E en Gates, Cumplimiento T-ART, fuentes de DEC-21..29 y RSK-T | Gate D → E de la guía |
| 11 | View Register único A/B/C/D (`View_Register_C_D_v0.3.csv`, 35 vistas) reemplaza al de C | Una sola versión vigente |
| 12 | Pendientes PD-01..PD-08 de C indican cómo los atiende D (C-00 y C3); T-00 §7 sin el PD-09 inexistente | Continuidad C → D |
| 13 | PRE-06 §7 y README describen Phase D; Industry Solutions apunta al Portafolio T-ART02 | El repositorio ya no excluye D |

## Cambios de la consolidación Pre/A/B/C (8 de diciembre de 2026)

| # | Cambio | Motivo |
|---|---|---|
| 1 | Los libros Excel de Pre/A/B pasan a CSV, una hoja por archivo | Formato pedido (.md / .csv / .xml) |
| 2 | Se eliminan las réplicas `B-07_Decision_Log` y `B-07_Risk_Log` y la hoja vigente de `Inventario_artefactos` | Duplicaban el Decision/Risk Log único; el inventario vigente es MANIFEST.csv |
| 3 | Risk Log: se agregan RSK-12 y RSK-13 | Solo existían en la réplica de B-07 y los citan B-06, B-08 y B-09 |
| 4 | Governance Log v1.1 → v1.2 | Change Log con CHG-C09 sin «GAP-A07» y CHG-C11/C12; gate C → D con nomenclatura de vistas PC3, CK-11 de trazabilidad y GC-06 cerrada; Cumplimiento con estados de C-00 v0.3 (antes citaba un «modelo v0.5» inexistente) |
| 5 | Rutas reescritas en 34 archivos (docx/xlsx antiguos → .md/.csv vigentes; carpetas del Drive → estructura PC3) | Ninguna referencia apunta a un archivo inexistente |
| 6 | PRE-05: check 6 del gate apunta a `Reglas_de_evidencia_v1.0.md`; PRE-06 §7 describe el repositorio PC3 | Ruta real del archivo |
| 7 | B-06 y B-09: las figuras B-V01/B-V02 apuntan a `08_ArchiMate_Modelos/Vistas_PNG/` | Los PNG v1.3/v1.4 citados no existían |
| 8 | Nuevas imágenes de VIEW-05, VIEW-06, B-V01 y B-V02 generadas desde los XML | Las vistas de A y B no tenían imagen con notación ArchiMate |
| 9 | Dossier EVD movido a 09_Evidencia_Fuentes; Reglas de evidencia y el LEEME de correcciones a 00_Control_Gobierno | Estructura §4.1 de la guía PC3 |

## Desviaciones conocidas respecto a las guías

- MANIFEST en `.csv` (no `.xlsx`), por el formato pedido; tiene todos los campos de la guía PC3.
- No se incluye el `.archimate` nativo: los modelos están en Open Exchange XML, que Archi importa.
- Los PNG/SVG son previsualizaciones generadas del XML, no exportaciones de Archi.
- Las carpetas 10_Plantillas y 11_Sustentacion de la guía PC3 §4.1 no se incluyen (las prepara el grupo para la defensa).
- Las pruebas PT-01..PT-07 de Phase D están diseñadas, no ejecutadas; las decisiones DEC-21..29 siguen como propuesta hasta que el Board las apruebe.
