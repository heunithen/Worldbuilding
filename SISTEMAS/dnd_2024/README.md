# Dungeons & Dragons 2024

Biblioteca de referencia de Worldbuilding para D&D 2024.

## Fuentes principales

El contenido de referencia procede de estos tres libros, alojados en el repositorio Compendio:

- [Manual del Jugador (2024)](https://github.com/heunithen/Compendio-de-reglas-/blob/main/DND_2024_Reglas_del_Manual_del_Jugador.txt)
- [Guía del Dungeon Master (2024)](https://github.com/heunithen/Compendio-de-reglas-/blob/main/Guia_Dungeon_Master_REGLAS_Y_HERRAMIENTAS.txt)
- [Manual de Monstruos (2025)](https://github.com/heunithen/Compendio-de-reglas-/blob/main/Manual_de_Monstruos_REGLAS_Y_CRIATURAS.txt)

## Índice estructurado

[INDICE_REGLAS_DND_2024.json](./INDICE_REGLAS_DND_2024.json) contiene nombres, categorías, datos de clasificación y referencias de página para localizar entradas en sus fuentes.

El índice no copia descripciones, reglas completas ni bloques de estadísticas. Para consultar el contenido completo se debe abrir la fuente enlazada y comprobar el libro, capítulo, sección y página.

## Cobertura importada

- 960 entradas de reglas y equipo.
- 391 conjuros.
- 201 objetos y armas.
- 498 criaturas.
- 417 rasgos.

Total: 2.467 entradas indexadas. Los datos se mantienen limitados a D&D 2024 y al Manual de Monstruos 2025 que completa la línea de reglas revisada.

## Supabase

La biblioteca operativa se registra en el proyecto Supabase de Worldbuilding. Se guardan los metadatos y referencias de origen, no el texto íntegro de los manuales. La consulta debe filtrar siempre por el sistema D&D y citar la fuente exacta.

## Procedencia

Repositorio de origen: https://github.com/heunithen/Compendio-de-reglas-


## Erratas oficiales verificadas

[ERRATAS_OFICIALES.json](./ERRATAS_OFICIALES.json) registra 46 correcciones oficiales vigentes consultadas el 30 de diciembre de 2026:

- Player's Handbook (2024): 20 correcciones, errata versión 2.0, actualizada el 7 de octubre de 2026.
- Dungeon Master's Guide (2024): 2 correcciones, errata versión 1.0, actualizada el 16 de abril de 2025.
- Monster Manual (2025): 24 correcciones, errata versión 1.0, actualizada el 16 de abril de 2025.

Las erratas se guardan como una capa independiente en Supabase (tabla system_errata) y prevalecen sobre el texto base cuando afectan una regla. El texto original no se sobrescribe. Cada registro conserva el enlace a la página oficial y al PDF de erratas.

Fuentes oficiales:
- [Índice Sage Advice & Errata](https://www.dndbeyond.com/sources/dnd/sae)
- [Errata Player's Handbook](https://www.dndbeyond.com/sources/dnd/sae/players-handbook)
- [Errata Dungeon Master's Guide](https://www.dndbeyond.com/sources/dnd/sae/dungeon-masters-guide)
- [Errata Monster Manual](https://www.dndbeyond.com/sources/dnd/sae/monster-manual)
