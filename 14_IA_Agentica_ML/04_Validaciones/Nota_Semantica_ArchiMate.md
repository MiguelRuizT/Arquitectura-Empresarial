# Nota semántica ArchiMate de las vistas AI, E, F, G, H y RM (v0.4)

- `Serving`: proveedor → consumidor (servicio de aplicación → proceso; servicio tecnológico → componente).
- `Assignment`: actor o rol → proceso o work package; componente → función de aplicación (AI-M01..M04 son funciones asignadas a AC-07/08/09).
- `Access`: componente, función o servicio de aplicación → objeto de datos (lectura o escritura); proceso de negocio → contrato.
- `Realization`: work package → entregable; componente → servicio; elemento → requisito que satisface.
- `Influence`: entre elementos de motivación (riesgo → requisito, sensor → change request, permiso → requisito).
- `Triggering`: entre work packages, plateaus, eventos de implementación y procesos.
- `Association`: relación conceptual donde no hay una estructural más defendible (gap → WP, SBB → ABB, CT → requisito); siempre con nombre.

Todas las relaciones nuevas se verificaron contra la tabla de relaciones válidas de Archi (`relationships.xml`, ArchiMate 3.2). La única relación inválida encontrada (`id-r014` ValueStream → BusinessActor con Serving, heredada de B-06 v1.4) se cambió a Association en el modelo integrado.
