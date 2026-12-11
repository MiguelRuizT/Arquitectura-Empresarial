# Verificación de integridad del ZIP v0.8

*Grupo 03 · Beta (arándano) · Repositorio Pre→H v0.8 · 11 de diciembre de 2026*

Registro pedido por la Guía PC4 §7 («Integridad del ZIP»). Comprobaciones automáticas hechas al armar el ZIP; la importación en Archi la debe confirmar el grupo.

| Comprobación | Resultado |
|---|---|
| Descompresión (prueba CRC de todos los archivos) | Sin errores · 481 archivos |
| Matrices `.csv` que se leen sin error | 211 de 211 |
| Narrativas `.md` que se abren (UTF-8) | 83 |
| Modelos `.xml` contra el XSD Open Exchange (archimate3_Diagram.xsd) | 2 válidos de 2 |
| Relaciones del modelo vigente contra la tabla de ArchiMate 3.2 (relationships.xml de Archi) | 0 inválidas (comprobado al generar) |
| Referencias del modelo vigente (nodos → elementos, conexiones → relaciones y nodos) | 0 rotas |
| Vistas del modelo vigente con imagen PNG | 174 imágenes para 174 vistas |
| Cruces de líneas en las 13 vistas nuevas | 0 (comprobado por el generador; también 0 líneas sobre otros elementos) |
| Enlaces a archivos dentro de los `.md` | Todos resuelven salvo 15 referencias históricas o externas listadas abajo |
| Importación en Archi (*File › Import › Open Exchange XML Model*) | **Pendiente de confirmar por el grupo** |
| Modelo nativo `.archimate` | **Pendiente** (DEBT-B03 / CHG-P18) |

## Modelos XML

| Archivo | XSD |
|---|---|
| `23_Trazabilidad_ADM_Vistas/Beta_Modelo_Unico_Pre_H_v0.8.xml` | VÁLIDO |
| `14_IA_Agentica_ML/03_Modelos_ArchiMate/Beta_IA_Agentica_Vistas_v0.7.xml` | VÁLIDO |

## Referencias que no están en el ZIP (a propósito)

Son menciones a versiones históricas o a material de estudio fuera del repositorio; no son enlaces rotos de contenido vigente.

| Documento | Referencia |
|---|---|
| `CHANGELOG.md` | `Beta_Modelo_Unico_Pre_H_v0.8.xml` |
| `CHANGELOG.md` | `23_Trazabilidad_ADM_Vistas/Beta_Trazabilidad_ADM_v0.6.xml` |
| `CHANGELOG.md` | `Beta_Trazabilidad_ADM_v0.5.xml` |
| `CHANGELOG.md` | `Beta_PC3_Modelo_ArchiMate_C_D_v0.3.xml` |
| `CHANGELOG.md` | `Beta_PC3_Fase_C_Modelo_ArchiMate_v0.3.xml` |
| `CHANGELOG.md` | `View_Register_C_D_v0.3.csv` |
| `18_Phase_G_Implementation_Governance/G-06_Solution_Building_Blocks_v0.4.docx` | `12_Solucion_ML_Desplegada_Grupo03.md` |
| `07_Entregables_Integrados/ADD_ARS_Integrado_Pre_H_v0.7.docx` | `ADD_ARS_Integrado_Pre_A_B_C_D_v0.3.md` |
| `14_IA_Agentica_ML/01_Entregables_TOGAF/AI-01_ADD_Arquitectura_IA_Transversal_v0.7.docx` | `12_Solucion_ML_Desplegada_Grupo03.md` |
| `14_IA_Agentica_ML/04_Validaciones/Referencia_Prototipo_y_Solucion_ML.md` | `togaf-fases/12_Solucion_ML_Desplegada_Grupo03.md` |
| `14_IA_Agentica_ML/04_Validaciones/Referencia_Prototipo_y_Solucion_ML.md` | `togaf-fases/13_Producto_Trazabilidad_ML_Grupo03.md` |
| `14_IA_Agentica_ML/04_Validaciones/Referencia_Prototipo_y_Solucion_ML.md` | `togaf-fases/14_Revision_Interfaz_Web_Grupo03.md` |
| `14_IA_Agentica_ML/04_Validaciones/Referencia_Prototipo_y_Solucion_ML.md` | `15_Superprompt_Mejora_App_Grupo03.md` |
| `14_IA_Agentica_ML/04_Validaciones/Nota_Semantica_ArchiMate.md` | `relationships.xml` |
| `00_Control_Gobierno/Historial_correcciones_Pre_A_B_8dic2026.md` | `Revision_Grupo3_Pre_A_B.md` |
