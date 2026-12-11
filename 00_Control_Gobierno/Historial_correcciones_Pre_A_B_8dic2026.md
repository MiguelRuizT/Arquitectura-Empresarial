> **Nota v0.8:** los IDs de vista de este documento histórico son los de su fecha (v0.4/v0.4.1 o B-06 v1.4). Su equivalente vigente está en `00_Control_Gobierno/Correspondencia_Vistas_Retiradas_v0.8.csv`.

> Documento histórico de la corrección de Pre/A/B del 8 de diciembre de 2026. Las rutas que menciona son las de aquel paquete; las vigentes están en `MANIFEST.csv`.

# Correcciones aplicadas a Preliminary, Phase A y Phase B · Grupo 03

*8 de diciembre de 2026 · basado en la revisión `Revision_Grupo3_Pre_A_B.md`*

Este paquete trae las versiones corregidas de los entregables de Preliminary, Phase A y Phase B. **No reemplaza el zip original**: los archivos originales siguen intactos y pasan a Superseded cuando el grupo suba estas versiones al Drive.

## Formatos

| Tipo | Formato | Archivos |
|---|---|---|
| Documentos narrativos | Markdown (.md) | PRE-01 a PRE-06, A-01 a A-06, B-01 a B-09, INF-1, explicación B-02 a B-05, README, reglas de evidencia |
| Registros y matrices | Excel (.xlsx) | Gap Register, Requirements, Decision Log, Risk Log, matriz de trazabilidad, CRC, Governance Log, inventario, dossier EVD, tabla de equivalencias |
| Modelos ArchiMate | XML (Open Group Exchange) | B-06_ArchiMate_Views_v1.4.xml, A-VIEW-05_06_ArchiMate_v1.0.xml |

Cada documento termina con un **Registro de correcciones** (qué cambió, por qué y con qué DEC) y una **tabla de revisión cruzada** en blanco para que la firmen.

## Qué se corrigió (por orden de impacto)

| # | Problema | Corrección | Dónde |
|---|---|---|---|
| 1 | Los DEC-15/16/17 de B-07 chocaban con el Governance Log; el gate A→B citaba DEC-07; DEC-30 decía P-01..P-10 | Decision Log único DEC-01 a DEC-38. Las decisiones de B se renumeran DEC-30, DEC-31, DEC-32; el gate A→B/C/D es DEC-33; DEC-30 dice P-01..P-12 | 06_Governance_Log v1.1, B-07_Decision_Log v1.4 (réplica), Tabla_equivalencia_IDs |
| 1 | Dossier EVD con dos numeraciones; URL faltantes | Numeración canónica EVD-01 a EVD-15; PRE-03 renumerado; URL de EVD-04, EVD-11 y EVD-12 (candidata) completadas | Dossier_EVD_v1.0.xlsx, PRE-03 v1.5, PRE-06 v1.4 |
| 1 | PRE-04 trazaba a GAP-1/GAP-2; PRE-06 citaba «DRV-04 Gestión fragmentada» | Trazas a GAP-B01..B05; PR-04 → REQ-04; ejemplo de recuperación desde DRV-03 | PRE-04 v1.5, PRE-06 v1.4 |
| 2 | GAP-B04 Accept y GAP-B05 Defer con REQ y CRC | Ambos en Resolve (B04 por etapas; B05 con la meta ≤2 % condicionada a la línea base). Propuesta DEC-32 para el Board (D7) | B-04 v1.5, B-07 v1.4, B-08 v1.4 |
| 3 | Documentos en Draft con gate A→B aprobado | Estados en Review; el gate queda «aprobado con condiciones» y la condición 4 es firmar la revisión cruzada de A-02 a A-06 | Todos los .md, Governance Log hoja Gates |
| 4 | Repository vacío y 00_Control incompleto | README, Reglas_de_evidencia, Dossier_EVD, Tabla_equivalencia_IDs, Inventario v1.1 con hoja Superseded | 00_Control |
| 5 | PR-01 y PR-02 redactados como requisitos | Statements como reglas generales; las metas pasan a REQ-01/REQ-02 (DEC-38) | PRE-04 v1.5 |
| 6 | Unidades comparables mezcladas; P-11 New; P-06/P-08 Retain | Una unidad principal por gap (objeto, evento, rol, proceso); P-11 Modify; P-06/P-08 Modify menor | B-01 v1.3, B-04 v1.5 |
| 7 | Prioridad circular por Δ | Puntaje con 5 criterios (V·R·D·U·E); GAP-B03 pasa a prioridad 1; readiness de A-01 por owner, datos y dependencias | B-04 v1.5 (hoja Criterio_prioridad), A-01 v1.4 (DEC-37) |
| 8 | Dos escalas de capability | Equivalencia explícita con la escala del curso (DEC-35) | A-01 v1.4, PRE-01 v1.4, B-02 v1.5 |
| 9 | VIEW-05 «Driver realiza Goal»; sin XML de Phase A; XML de B-06 con coordenadas relativas | Relaciones Influence/Realization; nuevo XML de VIEW-05 y VIEW-06; B-06 v1.4 con coordenadas absolutas y CAP-02 → E1 | A-02 v1.4, A-VIEW-05_06 v1.0, B-06 v1.4 |
| 10 | Horizonte distinto en PRE-03, PRE-05 y A-02 | Campaña 2026/2027 + Target 2029 (DEC-36) | PRE-03, PRE-05, A-02 |
| 11 | PRE-05 decía que el Grupo 03 era Lead Architect | Alineado con PRE-01 (STK-07; domain leads STK-03, 04, 07) | PRE-05 v1.3 |
| 12 | Sin mapa poder/interés | Nuevo §6 con cuadrantes y compromiso actual → deseado | A-03 v1.4 |
| 13 | Tabla PC1→PC2 incompleta; sin ficha del value stream | Columnas Evidencia y Artefactos afectados; ficha con trigger, inicio, fin, receptor, outcome e IN/OUT | A-02 v1.4 §3.1 y §10 |
| — | Bajo impacto | E1×CAP-02 en VIEW-06 y B-06; concerns C01–C06 en todo el expediente; A-04 aclara que el gate A→B/C/D autoriza hoy solo Phase B | A-02, B-03, B-06, PRE-02, A-04 |

## Lo que el grupo todavía tiene que hacer

Esto no se puede resolver editando archivos, porque requiere personas o herramientas:

1. **Firmar la revisión cruzada** de cada documento y pasar el estado a Final. No se registró ninguna aprobación que no exista.
2. **Aprobar en el Board** DEC-32 (tratamiento de gaps), DEC-37 (prioridad) y DEC-38 (statements de PR-01/PR-02). Si el grupo prefiere mantener GAP-B04 en Accept, entonces hay que retirar REQ-04 y CRC-03 o marcarlos como condicionados; no pueden quedar las dos cosas a la vez.
3. **Asignar revisores cruzados** donde decía «Por asignar» (A-05, A-06, B-01 a B-05) y el owner de INF-1.
4. **Completar URL** de EVD-07 (UNPRG), EVD-08, EVD-09 y EVD-15 (PROMPERÚ), y confirmar que EVD-12 es la fuente de SENASA que usaron en el PC1.
5. **Abrir los XML en Archi** (File > Import > Open Exchange XML Model), revisar la disposición y exportar las PNG de B-V01, B-V02, VIEW-05 y VIEW-06 (RSK-12). Las figuras viejas siguen embebidas en A-02 y B-06 y no usan notación ArchiMate completa.
6. **Subir a 00_Control** el Anexo H y el Registro_IA consolidado; mover las versiones antiguas a `_Superseded`.
7. **Corregir el informe integrado** (no venía en el zip): REQ-03 «umbral» y «2 h sin red» (G6).
8. Si el docente exige .docx, convertir los .md con `pandoc archivo.md -o archivo.docx`.
