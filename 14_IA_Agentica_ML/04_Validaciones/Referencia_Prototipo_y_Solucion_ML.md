# Referencia: solución ML desplegada y prototipo de validación

Estos materiales están fuera del repositorio (no son entregables .md/.csv/.xml del ADM) y sirven como evidencia de diseño y para el oral:

| Material | Ubicación en los archivos del proyecto | Uso |
|---|---|---|
| Solución ML desplegada | `togaf-fases/12_Solucion_ML_Desplegada_Grupo03.md` y `12_solucion_ml/` (código de referencia, JSON Schema, pipeline CI/CD, XML de 4 vistas) | Detalle de SBB-08: SW-01..SW-11, T-COMP-11..17, OBS-ML-01..05 |
| Prototipo PROTO-01 | `togaf-fases/13_Producto_Trazabilidad_ML_Grupo03.md` y `13_producto_trazabilidad_ml/` (HTML offline, plantilla y Excel de ejemplo) | Validación de requisitos con datos simulados |
| Revisión de la app web del compañero | `togaf-fases/14_Revision_Interfaz_Web_Grupo03.md` y `15_Superprompt_Mejora_App_Grupo03.md` | Alineación de la interfaz con PR-06, DQ, GR y M01–M04 |

## Resultados verificados del prototipo con el Excel de ejemplo (datos simulados)

| Prueba | Resultado |
|---|---|
| DQ-02 / DQ-03 / DQ-04 / DQ-06 / DQ-07 | 1 / 2 / 1 / 1 / 1 hallazgos |
| DQ-05 (lecturas vacías) | 36 lecturas |
| GR-07 (HOLD heredado) | 1 hallazgo |
| AI-M02 vs regla en CAM-OLM-01 | Alerta ML 02:40; regla 04:25 (105 min antes) |
| Túnel TUN-OLM-01 | PREFRIO_LENTO detectado |
| AI-M01 | 111 lecturas marcadas; 1 silencio de 45 min |
| AI-M03 | Lote correcto primero en 6 de 7 códigos |
| KPI | Merma 14,9 %; rechazo 10,8 % (simulados) |

El prototipo respeta PR-06: muestra el estado de Calidad en solo lectura y nunca lo cambia.
