# Actas de los eventos del Sprint 1

**Duración:** 1 semana · 25 de septiembre – 1 de octubre de 2026
**Capacidad:** 13 puntos · **Comprometido:** 8 puntos

## Sprint Planning — 25 de septiembre de 2026

**Sprint Goal:** Al finalizar el Sprint, el reclutador podrá analizar una oferta laboral, identificar frases o requisitos con sesgo de género y visualizar el reporte con las recomendaciones de redacción.

**Historias seleccionadas**

| Historia | Puntos |
|---|---|
| HU-01 · Analizar una oferta laboral para detectar sesgo de género | 5 |
| HU-02 · Consultar el índice de riesgo de equidad y el resumen de hallazgos | 3 |
| **Total** | **8 de 13** |

**Justificación de la selección:** al ser el primer Sprint, el equipo reservó margen para configurar el repositorio, el pipeline y las librerías NLP, y para absorber la incertidumbre del motor de análisis. No se llenó el Sprint solo para completar la capacidad teórica.

**Riesgos identificados**

| Riesgo | Estrategia |
|---|---|
| Falsos positivos del motor de detección | Catálogo inicial acotado y casos de prueba etiquetados |
| Tiempo de respuesta superior a 5 segundos | Revisión temprana de las librerías NLP |
| Retrasos en la integración frontend–backend | Definir primero el contrato del endpoint |
| Menor disponibilidad por compromisos académicos | Capacidad calculada con margen |

## Daily Scrum

| Avance hacia el Sprint Goal | Obstáculo / riesgo | Adaptación del plan |
|---|---|---|
| Quedó lista la estructura base de la API para recibir el texto de las vacantes y su integración con el módulo NLP. | Sin bloqueos críticos. Riesgo: dependencia de librerías NLP y tiempo de respuesta. | Conectar la interfaz con el endpoint de análisis y dar formato a las sugerencias; verificar respuesta menor a 5 segundos. |

## Sprint Review — 1 de octubre de 2026

- **Sprint Goal:** alcanzado.
- **Incremento demostrado:** el reclutador ingresa el texto de una vacante y la plataforma detecta términos sesgados (por ejemplo, "señorita para atención"), explica el sesgo, propone una alternativa inclusiva y muestra el índice de riesgo.
- **Estado:** HU-01 y HU-02 cumplen la Definition of Done y se aceptan para despliegue.
- **Feedback de los interesados:** el flujo cumple las expectativas del MVP; se solicita exportar los resultados del análisis a PDF.
- **Cambio en el Product Backlog:** se crea HU-16 · Exportar el reporte del análisis en PDF (Alta, 2 puntos), en la posición 3.

## Sprint Retrospective — 1 de octubre de 2026

| Mantener | Empezar | Dejar de hacer |
|---|---|---|
| Comunicación directa entre Frontend y Backend | Refinar criterios de aceptación desde la planificación | Tener varias tareas abiertas a la vez por integrante |
| Revisar temprano las dependencias técnicas en la Daily | Aplicar un límite WIP explícito en el tablero | Dejar las pruebas para el final del Sprint |

**Acción de mejora**

| Acción | Responsable | Fecha | Señal de éxito |
|---|---|---|---|
| Aplicar WIP = 1 tarea activa por Developer durante el Sprint 2 | Alejandro Borja (Scrum Master) | 2 de octubre de 2026 | El 100 % de las historias seleccionadas cumple la DoD y ninguna tarea permanece más de un día en Review/Test |

## Métricas del Sprint 1

| Métrica | Resultado |
|---|---|
| Sprint Goal | Alcanzado |
| Velocidad | 8 puntos |
| Cumplimiento del compromiso | 8 de 8 puntos (100 %) |
| Uso de la capacidad | 62 % (8 de 13) |
| Defectos críticos | 0 conocidos |