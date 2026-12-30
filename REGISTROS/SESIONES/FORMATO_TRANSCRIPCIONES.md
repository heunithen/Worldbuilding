# Formato de transcripciones — Worldbuilding

Versión: 1.0  
Estado: formato operativo  
Ubicación: `REGISTROS/SESIONES/`

## 1. Objetivo

Conservar una transcripción íntegra, cronológica y verificable de cada sesión. El archivo registra lo que cada participante dijo, las tiradas efectuadas y las resoluciones que el Director comunicó. No reemplaza la memoria estructurada de Supabase: la complementa como archivo histórico legible.

## 2. Un archivo por sesión

Nombre recomendado: `sesion_001.txt`, `sesion_002.txt`, etc. El número es correlativo dentro de la campaña.

Cada archivo comienza con una ficha de identificación:

- ID de sesión, si existe en Supabase.
- Mundo y campaña.
- Sistema y versión de reglas utilizada.
- Número de sesión dentro de la campaña.
- Fecha, si se conoce.
- Estado: en curso o cerrada.
- Personajes asignados a cada jugador al inicio de la sesión.

No completar datos desconocidos por inferencia. Usar `No registrado` o dejar el campo indicado como desconocido.

## 3. Estructura cronológica

La transcripción se organiza en intercambios. Cada intercambio contiene un turno y las intervenciones asociadas.

- **Intercambio:** bloque cronológico que agrupa una descripción del Director, las respuestas de los jugadores y la resolución correspondiente.
- **Turno:** unidad de gestión del motor. Tiene un identificador secuencial dentro de la sesión.
- **Intervención:** mensaje individual, conservado íntegramente y en su orden original.

Usar identificadores estables y crecientes: `I0001`, `I0002` para intervenciones; `T0001`, `T0002` para turnos. No reutilizar identificadores aunque se agregue una corrección.

## 4. Campos de cada intervención

Cada intervención debe registrar:

1. ID de intervención.
2. ID de turno.
3. Emisor: `DIRECTOR`, `JUGADOR_1`, `JUGADOR_2`, `JUGADOR_3`, `JUGADOR_4` o `SISTEMA`.
4. Personaje, si el emisor es un jugador y tiene un personaje asignado.
5. Fase: `ESCENA`, `DECLARACIÓN`, `CONSULTA`, `TIRADA`, `RESOLUCIÓN`, `REACCIÓN`, `SISTEMA` u otra etiqueta descriptiva necesaria.
6. Contenido íntegro del mensaje.

El nombre del jugador y el nombre del personaje son datos distintos. No atribuir al personaje una intervención del jugador que no lo identifique claramente. Si no hay personaje asignado, indicarlo como `Sin personaje asignado`.

## 5. Conservación literal

- Copiar el contenido de cada intervención completo, sin resumir, parafrasear, corregir estilo ni eliminar repeticiones.
- Mantener el orden real de los mensajes.
- Preservar saltos de línea, listas y formato cuando sea posible.
- No fusionar mensajes de distintos emisores.
- No convertir una declaración de intención en una acción ya realizada.
- No completar silencios ni reconstruir texto que no esté disponible.
- Si se detecta un error en el archivo, no sobrescribir silenciosamente el registro histórico: agregar una nota de corrección que identifique la intervención afectada y explique el cambio. La transcripción original debe seguir siendo recuperable mediante el historial de Git.

## 6. Acciones y resoluciones

Una declaración de jugador registra lo que su personaje intenta hacer, no el resultado.

La resolución del Director debe registrarse como una intervención separada. Solo después de esa resolución se pueden actualizar como hechos las posiciones, estados, inventarios, recursos, relaciones, descubrimientos o acontecimientos afectados.

Si el Director deja una acción pendiente, registrar su estado como `PENDIENTE`. Si la rechaza, registrar `RECHAZADA` y conservar el motivo comunicado. Si la resuelve, registrar `RESUELTA` y conservar la consecuencia exacta indicada por el Director.

No deducir consecuencias que el Director no haya establecido.

## 7. Tiradas

Toda tirada realizada debe conservar:

- Quién la solicita o realiza.
- Personaje que tira.
- Motivo declarado.
- Dado o dados utilizados.
- Resultado individual de cada dado.
- Modificadores y su origen.
- Total, si corresponde.
- Dificultad, solo si fue indicada.
- Resultado interpretado por el Director.

No inventar resultados, dificultades ni modificadores. Si el Director tira dados físicos, transcribir exactamente los resultados que comunique. Si no se conoce un dato, marcarlo como `No indicado`.

Las tiradas también se registran en el bloque cronológico de mensajes; la sección de tiradas de la ficha de sesión puede servir como índice, pero nunca sustituye la intervención original.

## 8. Combate y grilla táctica

Cuando exista combate, conservar:

- Identificador del encuentro.
- Dimensiones de la grilla indicadas por el Director.
- Leyenda y terreno descritos.
- Participantes y posiciones conocidas.
- Orden de iniciativa, si se utiliza.
- Acciones declaradas y su estado.
- Resoluciones del Director.
- Cambios de posición y estado, después de ser resueltos.

La grilla textual debe reflejar el estado confirmado más reciente. No mover una ficha por una acción declarada que aún no haya sido resuelta. Cuando se actualice la grilla, conservar la nueva versión en la secuencia cronológica; no sustituir la anterior.

## 9. Cierre de turno y sesión

Al cerrar un turno, registrar el identificador y cualquier estado pendiente. Un turno no se considera resuelto solo porque los jugadores hayan declarado sus acciones.

Al cerrar una sesión, añadir una ficha de cierre con:
- Estado de la sesión: cerrada.
- Último turno e intervención registrados.
- Encuentros que quedaron activos o concluidos.
- Pendientes expresamente identificados por el Director.
- Referencias a cambios persistentes registrados en Supabase.

La ficha de cierre es un índice, no un resumen sustitutivo. No omitir la transcripción por incluirla.

## 10. Relación con Supabase

- Supabase conserva los mensajes y los datos operativos estructurados.
- GitHub conserva la transcripción completa como archivo histórico versionado.
- Los IDs de sesión, turno, mensaje, personaje y encuentro deben incluirse cuando estén disponibles.
- No inventar IDs. Si todavía no existen, usar identificadores locales de transcripción y dejar clara su naturaleza.
- La transcripción de GitHub y los registros de Supabase deben ser coherentes. Si se detecta una discrepancia, señalarla y resolverla sin borrar silenciosamente el historial.

## 11. Plantilla

Usar el archivo `PLANTILLA_SESION.txt` como punto de partida para cada sesión.
