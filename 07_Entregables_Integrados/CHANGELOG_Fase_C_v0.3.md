# CHANGELOG · Fase C del Grupo 03 (v0.1/v0.2 → v0.3)

Fecha: 8 de diciembre de 2026. Base: carpeta `04_Phase_C` del zip del grupo; referencia: Pre/A/B corregidos, Guía PC3 v1.0 y consolidado de la Fase C.

## Correcciones de trazabilidad e IDs

1. **Change Log CHG-C duplicado.** C-02 usaba CHG-C08/C09 para DO-09 e IF-04, y C3 usaba CHG-C08/C09/C10 para REQ-03, la evidencia externa y APP-05; C-03 los numeraba C10/C11. Se deja un registro único: C08 REQ-03, C09 evidencia externa, C10 APP-05 → CAP-04, C11 DO-09, C12 IF-04. Así coincide con GC-03 y GC-06 del Governance Log v1.1.
2. **D-RC01/D-RC02 invertidos en C3.** Se adopta la numeración de C-04 y C-02: D-RC01 = Gobierno, calidad y linaje (Ola 0, CRC-02); D-RC02 = Identidad y genealogía (Ola 1, CRC-01).
3. **«GAP-A07 de A-05» no existe** en A-05 v1.3 ni en B-04 v1.5. GAP-A02 traza REQ-03 (sin gap en Phase B, B-04 v1.5 §5.1.5).
4. **Versiones de Pre/A/B actualizadas:** PRE-04 v1.3 → v1.5; «PC2 v1.2 (B-01..B-09)» → B-01 v1.3, B-02 a B-05 v1.5, B-06 a B-08 v1.4, B-09 v1.4.
5. **Etapas tratadas como procesos.** Los XML v0.1 modelaban E1–E7 como Business Process, en contra de DEC-30 y B-06 v1.4. En el modelo v0.3 las etapas son Value Stream y los procesos P-01..P-12 acceden a los datos y usan las aplicaciones.
6. **Eventos y objetos de negocio:** EV1..EV7 → EV-P-01..EV-P-12; «Liberación», «Registro de temperatura» y «Envío (contenedor)» → objetos Target de B-V02 v1.4.
7. **DO-09 Reclamo** estaba en las matrices y en Data_Owner pero no en el catálogo ni en el diccionario: se añade (DEC-19).
8. **NV-C11, PD-07 y PD-08** se citaban en C-02 y C3 pero faltaban en C-00: se añaden. DEC-19 y DEC-20 se añaden a la hoja de decisiones de C-00.
9. **Prioridades de REQ:** REQ-05 figuraba como «complementario» y es prioridad 1; REQ-06 es prioridad 3 (B-07 v1.4).
10. **Claves:** se armoniza «seis pares sin equivalencia (K-01..K-06) y dos desajustes (K-07, K-08)» entre C-02 y C3.
11. **Traza de REQ-06:** C3 decía AR-D03 · GAP-D03 · X-V01; se iguala con C-03 (AR-D02 y AR-D03; GAP-D02 y GAP-D03).
12. **C-00 Aplicabilidad:** estados «Pendiente» actualizados para los artefactos que ya existen, y rutas a v0.3. Se anota qué artefactos son M en la Guía PC3 §4.4.
14. **Verificación final contra la Guía PC3 §4.4 y §4.6:** se añaden criticidad y estado al Data Entity Catalog; owner, estado y destino al Application Portfolio; dirección, frecuencia, datos y seguridad al Interface Catalog; los campos de ABB (dominio, por qué, servicios, interfaces, dependencias, NFR, Baseline/Target); y la hoja nueva Clasificacion_Retencion_Ciclo (D-ART07/D-ART09).
13. **ADD:** se quita el encabezado «3. Fase C1» que rompía la numeración y se añaden §4 Gap Analysis y §5 Vistas.

## Alineación con la Guía PC3

- **Vistas renombradas** según §4.5: D-V01 → D-V01-B, D-V02 → D-V01-T, D-V03 → D-V02-T, AP-V01 → AP-V01-B, AP-V03 → AP-V01-T, AP-V02 → AP-V02-T.
- **Vistas que faltaban:** D-V02-B (origen y recorrido actual del dato) y AP-V02-B (procesos que habilita hoy cada aplicación).
- **Vistas nuevas por artefacto:** X-V02 (parte C), D-ART03, D-ART04, D-ART07 (con AP-ART04), AP-ART03, AP-ART05, AP-ART13, C-TRZ, C-RC y C-ABB. En total son 19 vistas en un modelo único (Actividad J).
- **Gap Register** con todos los campos de la Actividad I: delta, severidad, rationale, evidencia, dependencia, candidato/CRC y vista.
- **Matriz `Trazabilidad_B_a_C_v0.3.xlsx`:** DRV → GOAL → OUT → REQ → GAP-B → CRC → PR → AR → GAP-C → vista → componente → ABB → candidato → prueba → DEC.
- **Estructura de carpetas** 00/04/05/07/08 de §4.1, con README, CHANGELOG y MANIFEST.

## Desviaciones respecto de la Guía PC3

- **MANIFEST:** la guía pide `MANIFEST.xlsx`; aquí va `MANIFEST.csv` porque se pidió entregar solo Markdown, CSV y XML. Pueden abrirlo en Excel y guardarlo como .xlsx.
- **Formato nativo de Archi (.archimate):** la guía lo pide junto con el XML. No se puede generar fuera de Archi: hay que importar el XML y guardar el .archimate.
- **Imágenes de las vistas:** las SVG/PNG se generaron por script y sirven de vista previa. Las imágenes finales se exportan desde Archi.
- **Gate C → D:** la guía solo exige el gate D → E (Actividad K). El gate C → D se mantiene como control interno del grupo.
- **Archivos de la Fase D, X-V02 completo, T-V01 y T-V02:** quedan fuera de este paquete, que cubre solo la Fase C.

## Registro por archivo

| Archivo | Cambio |
|---|---|
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Aplicabilidad_23 | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Concerns_Viewpoints | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Continuidad_B-C | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Convenciones_ID | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__NV | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Principios | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Supuestos_H | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C1_Data_Catalogos_Matrices_v0.3__Diseminacion | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C1_Data_Catalogos_Matrices_v0.3__Entidades_Datos | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__AP-ART01_Portafolio | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__AP-ART02_Interfaces | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__AP-ART06_Interaccion | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__Componentes_Target | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__Estado_AP-ART | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C2_Application_Catalogos_Matrices_v0.3__Servicios_Aplicacion | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__AR_Requisitos | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Gap_Register | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Gate_Checklist | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Interop_Restricciones | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Repositorio_C05 | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Roadmap_Candidatos | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Transicion | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Traza_REQ_AR | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Aplicabilidad_23 | Estados actualizados (ya no «Pendiente»), rutas a v0.3, nota de reglas M/S de la Guía PC3 §4.4 |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Convenciones_ID | Rangos y siguiente libre actualizados (DO-09, CHG-C13, NV-C12, PD-09); vistas con nomenclatura PC3; D-RC según C-04 |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Change_Log | Registro único: se añaden CHG-C08..C12 con la numeración resuelta (C-02 C08/C09 → C11/C12) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__NV | Se añade NV-C11, citado en C-03 y C3 pero ausente en C-00 |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Pendientes_PhaseD | Se añaden PD-07 y PD-08 (estaban en C-02 y C3, no en C-00) |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Decisiones_propuestas | Se añaden DEC-19 y DEC-20 (ya en Governance Log v1.1) para que C-00 tenga todas las DEC de C |
| C-00_Control_Aplicabilidad_Principios_Cambios_v0.3__Continuidad_B-C | Fila DEC-30: etapas vs procesos |
| C1_Data_Catalogos_Matrices_v0.3__Entidades_Datos | Se añade DO-09 Reclamo (estaba en matrices y en Data_Owner pero no en el catálogo) |
| C1_Data_Catalogos_Matrices_v0.3__Diccionario | Atributos de DO-09 |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Gap_Register | Columnas PC3 añadidas (delta, severidad, rationale, evidencia, dependencia, candidato/CRC, vista); «GAP-A07 de A-05» corregido; T0 con seis pares + dos desajustes |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Change_Log_C | CHG-C09 reescrito sin GAP-A07; se añaden CHG-C11 y CHG-C12; siguiente libre CHG-C13 |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Roadmap_Candidatos | D-RC01/D-RC02 intercambiados para coincidir con C-04 y C-02 (D-RC01 Gobierno, Ola 0; D-RC02 Identidad, Ola 1) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Dependencias_CRC | D-RC01/D-RC02 intercambiados para coincidir con C-04 y C-02 (D-RC01 Gobierno, Ola 0; D-RC02 Identidad, Ola 1) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Impactos | D-RC01/D-RC02 intercambiados para coincidir con C-04 y C-02 (D-RC01 Gobierno, Ola 0; D-RC02 Identidad, Ola 1) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Traza_REQ_AR | REQ-06 igual que C-03 (AR-D02 y AR-D03; GAP-D02 y GAP-D03); prioridades de REQ-05/06 según B-07 v1.4 |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Gate_Checklist | Criterio de vistas con nomenclatura PC3 y criterio de trazabilidad añadido |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__Repositorio_C05 | Rutas reescritas con la estructura de la Guía PC3 §4.1 |
| C1_Data_Catalogos_Matrices_v0.3__Entidades_Datos | Columnas Criticidad y Estado (Guía PC3 §4.4, Data Entity Catalog) |
| C1_Data_Catalogos_Matrices_v0.3__Clasificacion_Retencion_Ciclo | Hoja nueva: clasificación, acceso, retención y ciclo de vida (cubre D-ART07/D-ART09 que estaban «Después») |
| C2_Application_Catalogos_Matrices_v0.3__AP-ART01_Portafolio | Columnas Owner, Estado Baseline/Target y Obsolescencia/destino (Guía PC3 §4.4, Application Portfolio) |
| C2_Application_Catalogos_Matrices_v0.3__AP-ART02_Interfaces | Columnas Dirección/patrón, Frecuencia, Datos y Seguridad (Guía PC3 §4.4, Interface Catalog) |
| C3_Gaps_ARS_Roadmap_Gate_v0.3__ABB_C06 | Campos de ABB de la Guía PC3 §4.6 (dominio, por qué, servicios, interfaces, dependencias, NFR, Baseline/Target) |
| C-01_Registro_Artefactos_Concerns_Viewpoints_PhaseC_v0.3.docx | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-02_Architecture_Definition_Document_ADD_PhaseC_v0.3.md | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-02_Architecture_Definition_Document_ADD_PhaseC_v0.3.md | CHG-C08/C09 → CHG-C11/C12; Impactos cita CHG-C08; encabezado «3. Fase C1» que rompía la numeración sustituido; se añaden §4 Gap Analysis y §5 Vistas |
| C-03_Architecture_Requirements_Specification_ARS_PhaseC_v0.3.md | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-03_Architecture_Requirements_Specification_ARS_PhaseC_v0.3.md | Change Log alineado: REQ-03 = CHG-C08, aclaración REQ-03 = CHG-C09, APP-05 = CHG-C10 |
| C-04_Architecture_Roadmap_Candidates_PhaseC_v0.3.docx | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-05_Architecture_Repository_PhaseC_v0.3.docx | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
| C-06_Architecture_Building_Blocks_Candidatos_PhaseC_v0.3.docx | Reemplazos globales (rutas, versiones PC2 vigentes, IDs de vista PC3, eventos B-06 v1.4, prioridad REQ) |
