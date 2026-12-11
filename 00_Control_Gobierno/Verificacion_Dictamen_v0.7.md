# Verificación del dictamen del repositorio v0.4 contra v0.6 y cierre en v0.7

*Complejo Agroindustrial Beta S.A. · Grupo 03 · SI605 Arquitectura Empresarial · 2026-II · Repositorio Pre→H v0.7 · 11 de diciembre de 2026*

Cada hallazgo del dictamen se comprobó en el repositorio v0.6 antes de cambiarlo. «Confirmado» significa que la carencia existía; «Matizado» significa que el contenido ya existía en otro archivo y solo faltaba hacerlo visible o completarlo.

| # | Hallazgo del dictamen | Verificación en v0.6 | Acción en v0.7 | Dónde | Estado |
|---|---|---|---|---|---|
| 1 | Cadenas §5.1 incompletas; falta cadena agéntica | Confirmado: R1 terminaba en el requisito; no había agente | R1 extendido hasta WP/T1/CT-01/BEN; cadenas C-CRIT y C-AG con 14 eslabones; vistas E2E-CAP-01 y E2E-AG-01 | `07_Entregables_Integrados/Trazabilidad_E2E_v0.7*` | Cerrado |
| 2a | E_WP sin criterio, CT ni responsable | Confirmado | Columnas agregadas + WP-11 | `EF_Matrices_v0.7.xlsx [hoja E_WP]` | Cerrado |
| 2b | F_Priorizacion sin costo ni dependencia | Confirmado | Nuevo puntaje con costo y dependencia (DEC-69) | `F_Priorizacion`, F-01 §3b | Cerrado |
| 2c | F_Costos solo por ola | Confirmado | Costo por WP con base; W0..W3 = 870 sin cambio; +80 de W3+AG = 950 (DEC-70, declarado) | `F_Costos`, F-01 §5b | Cerrado |
| 2d | F_Beneficios incompleto | Confirmado | 20 columnas (fórmula … costo) y BEN-07..10 | `F_Beneficios` | Cerrado |
| 2e | RM-M01 sin 7 campos | Confirmado (41 requisitos) | 7 campos y 51 requisitos | `RM-M01_Trazabilidad.csv` | Cerrado |
| 2f | Inventario/MANIFEST pobre; sin índice de vistas ni matriz ADM–informe | Confirmado (6 columnas) | MANIFEST de 467 filas con 12 columnas; View Register de 174 vistas; matriz ADM–informe–entregable–ruta | raíz y `00_Control_Gobierno/` | Cerrado |
| 2g | Falta carpeta de plantillas | Confirmado | `11_Plantillas_Evidencias/` con mapa, bibliografía, bitácora y conceptos; originales = DEBT-B05 | `11_Plantillas_Evidencias/` | Parcial (originales pendientes) |
| 2h | README dice «No existe guía oficial de la PC4»; CHANGELOG sin PC3→PC4 | Confirmado | Frase eliminada; CHANGELOG v0.7 y `Registro_Cambios_PC3_PC4_v0.8.xlsx` | README, CHANGELOG | Cerrado |
| 2i | `.archimate` nativo | Confirmado | No se puede generar sin Archi: deuda DEBT-B03 / CHG-P18 | — | Pendiente del grupo |
| 2j | G/H: una línea del agente | — | G-03 §6, G-02 §4c, H-01 §7 | 18, 19 | Cerrado |
| 3 | Opción A: agente acotado | Confirmado: DEC-39/44 excluían agentes | AI-AG01 completo (ficha, herramientas, matriz, pruebas adversas, BEN, G/H/RM) y DEC-65 que sustituye parcialmente DEC-39/44 | `14_IA_Agentica_ML/` | Cerrado |
| 4a | B-01 valor por etapa y columna Cambio | Matizado: «Qué cambia» existía en §4.1.4.1; faltaba valor por etapa | Nueva §4.1.2.2.3 | B-01 v1.4 | Cerrado |
| 4b | C-02 sin clasificación | Matizado: existía en `C1_…Clasificacion_Retencion_Ciclo.csv` | Columna en Entidades_Datos, AR-D04, C-02 §2.6.9 | 04, 07 | Cerrado |
| 4c | Portafolio y app×tecnología | Matizado: existían (C-02 §2.5.2, AP-ART01, T-ART03) | Columna «Decisión de portafolio» y filas AC-06..AC-10 / T-COMP-18..20 | 05, 06 | Cerrado |
| 4d | ADD_ARS integrado con rutas viejas; 19 vs 21 brechas | Confirmado (apuntaba a Governance Log v1.3) | Reescrito: rutas, «Efecto de cambios entre dominios», 19/21/22 | `ADD_ARS_Integrado_Pre_H_v0.7.docx` | Cerrado |
| 5 | Dimensión IA (AI-00..07, RAG, permisos, riesgos, pruebas, métricas) | Confirmado | Hojas 00..15 ampliadas; DEC-66 RAG; PERM-B10..B18; AI-R-B10..B16; TST-B13..B24; OBS-AG-01..06 | `14_IA_Agentica_ML/02_Catalogos_Matrices/` | Cerrado |
| 6 | Escenario Target con agente | Confirmado | Estudio de caso reescrito: camino normal con IDs de dato/mensaje/control, excepción de conectividad, excepción fuera de permisos, variante contradictoria; ESC-V01..V04 | `22_Estudio_de_Caso/` | Cerrado |
| 8 | ArchiMetal: extensión agéntica en A-02, conceptos, Band et al. | Confirmado | A-02 §11; Conceptos_y_Estandares; Bibliografía | 02, 11 | Cerrado |

**Lo que no se inventó:** ninguna aprobación, firma, prueba ejecutada ni dato real de Beta. Las decisiones DEC-65..72 están en estado *Propuesta*; los contratos siguen sin firma; las pruebas TST y CT figuran como *No evaluado*.
