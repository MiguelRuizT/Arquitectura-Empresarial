# CTL-06 · Reglas de evidencia v1.0

*Grupo 03 · SI605 · Complejo Agroindustrial Beta · PC2 · 8 de diciembre de 2026*  
*Owner: Lead Architect (STK-07) · Estado: Review · Fuente: Guía PC2 §1.4 y PRE-02 v1.4 §2.3–2.4*

## 1. Códigos de evidencia

| Código | Tipo | Uso en el expediente | Ejemplo en Beta |
|---|---|---|---|
| HP | Hecho público / verificable | Fuente corporativa, institucional, técnica o académica con ID EVD del dossier | +2 040 ha de arándano \[EVD-02\] |
| IA | Información generada por IA | Estimación o escenario creado para explorar una decisión; siempre con plan de validación | Línea base de rechazo 3–6 % (IA-01) |
| SV | Supuesto por validar | Hipótesis humana necesaria para avanzar; indica cómo se confirma o refuta | Valor del descarte US$1,5/kg |
| DE | Decisión del equipo | Principio, scope, Target, gap, prioridad, tratamiento o decisión arquitectónica justificada | Prioridad de GAP-B03 (DEC-37) |
| NV | No verificado / faltante | Dato necesario pero no disponible; open issue con owner y acción | Conectividad real en Olmos y Jayanca |

## 2. Reglas

1. Toda cifra lleva su código. Ninguna cifra IA o SV se presenta como hecho de Beta.
2. Toda fuente HP se cita con su ID del dossier único (09_Evidencia_Fuentes/Dossier_EVD_v1.0.xlsx [hoja Dossier_EVD], DEC-34). No se crean numeraciones locales en un documento.
3. No se atribuye a Beta un baseline interno, aplicación, integración, madurez, SLA o KPI generado por IA o inferido sin fuente.
4. Cada cifra IA/SV explica su plausibilidad, la decisión que permite explorar y cómo se valida (owner y momento).
5. Un dato NV se registra con owner y momento de validación; no se afirma una brecha sin línea base (discovery antes de concluir).
6. Una contradicción entre documentos se registra con impacto, acción, owner y fecha, y si cambia un ID entra en la Tabla de equivalencia.
7. Un cambio que afecte alcance, principio o requisito entra al Decision Log único y sube la versión de los documentos afectados.
8. Todo uso de IA generativa se declara en el anexo del documento y en el Registro_IA consolidado.

## 3. Tratamiento de la incertidumbre (PRE-02 §2.4)

| Situación | Regla |
|---|---|
| Dato no publicado de Beta | NV con owner y momento de validación |
| Estimación con IA (IA-01, IA-02) | Referencia rotulada «IA, no verificado», con plan de validación |
| Supuesto sectorial | SV; el beneficio se expresa como «hasta» y se recalcula con datos reales |
| Contradicción entre fuentes | Registro de inconsistencias con impacto, acción, owner y fecha |
| Cambio de supuesto que afecta alcance | Decision Log, nueva versión y vuelta al gate si cambia scope, plazo o presupuesto |
