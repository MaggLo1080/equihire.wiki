# Definition of Done y convenciones

## Definition of Done

Un elemento solo se mueve a **Done** cuando cumple todos los criterios aplicables. La DoD es común a todos los incrementos y no admite excepciones silenciosas.

| # | Criterio | Cómo se verifica |
|---|---|---|
| 1 | Criterios de aceptación verificados con evidencia | Demostración del escenario Dado–Cuando–Entonces y prueba asociada |
| 2 | Revisión de código aprobada | Pull request aprobado por al menos un Developer distinto al autor |
| 3 | Pruebas automáticas superadas | Pipeline en verde, incluidas las pruebas unitarias del módulo NLP |
| 4 | Interfaz responsiva probada | Verificación en escritorio y en dispositivo móvil |
| 5 | Sin defectos críticos conocidos ni secretos expuestos | Revisión del PR y del repositorio; credenciales fuera del código |
| 6 | Documentación necesaria actualizada | README o documentación de la API actualizados en el mismo PR |
| 7 | Integrado y disponible para demostrar | Código fusionado en main y ejecutable en el entorno de demostración |

> La aceptación del Product Owner en la Sprint Review no forma parte de la DoD: el PO puede inspeccionar el incremento, pero no sustituye la responsabilidad de calidad del equipo.

## Lista de comprobación antes de seleccionar un elemento (Definition of Ready)

- Valor entendido por todo el equipo y vinculado al Product Goal.
- Criterios de aceptación claros y comprobables.
- Dependencias visibles (por ejemplo, HU-03 depende de HU-05).
- Tamaño abordable dentro de un Sprint; los elementos de 8 puntos o más se dividen.

## Políticas del tablero

| Columna | Política de entrada |
|---|---|
| Backlog | Identificado, pendiente de refinar |
| Ready | Cumple la lista de comprobación y puede seleccionarse |
| In progress | Tiene responsable y rama creada |
| Review/Test | Pull request abierto y pruebas en ejecución |
| Done | Cumple la Definition of Done |

## Convenciones del repositorio

| Elemento | Convención |
|---|---|
| Rama principal | `main` protegida; no se permiten cambios directos |
| Ramas de trabajo | Una rama por historia: `feature/HU-01-analisis-oferta` |
| Commits | Vinculados al PBI: `feat(HU-01): detectar frases con sesgo de género` |
| Pull requests | Descripción, historia vinculada, pruebas ejecutadas y checklist de la DoD; al menos una aprobación |
| Secretos | Variables en `.env`, incluido en `.gitignore` |
| Datos de prueba | Ofertas sin datos personales reales |