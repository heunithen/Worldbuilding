# Worldbuilding

Repositorio de apoyo para el proyecto Worldbuilding: partidas de rol dirigidas por una persona, con ChatGPT interpretando cuatro jugadores permanentes.

## Responsabilidades

- **GitHub:** archivo histórico, documentos de referencia y transcripciones completas de sesiones.
- **Supabase:** memoria operativa estructurada (mundos, campañas, personajes, estados, inventarios, eventos, turnos y mensajes).
- **ChatGPT:** consulta el contexto necesario antes de intervenir y registra las intervenciones y consecuencias después de cada intercambio.

## Principios de conservación

1. Las transcripciones se conservan completas y en orden cronológico; no se sustituyen por resúmenes.
2. Las acciones propuestas no se consideran hechos hasta que el Director resuelva sus consecuencias.
3. Los acontecimientos ocurridos durante la partida forman parte de la continuidad del mundo.
4. Se distingue entre hechos, rumores, sospechas y conocimientos particulares de cada personaje.
5. No se inventan resultados de tiradas ni resoluciones del Director.
6. Los cambios en documentos históricos se realizan de forma trazable mediante commits.

## Estructura

- `PROMPT_MAESTRO/`: instrucciones vigentes del motor y criterios de continuidad.
- `JUGADORES/`: perfiles permanentes y personalidades de los cuatro jugadores.
- `SISTEMAS/`: reglas y referencias organizadas por sistema de juego.
- `MUNDOS/`: información persistente de cada mundo.
- `CAMPAÑAS/`: configuración, personajes y material de cada campaña.
- `REGISTROS/SESIONES/`: transcripciones íntegras de las sesiones.

## Seguridad y visibilidad

Este repositorio es público por decisión del propietario. No guardar aquí contraseñas, tokens, claves API, claves de Supabase, datos personales sensibles ni secretos de autenticación. Las transcripciones y documentos incorporados serán visibles públicamente.

## Estado

Estructura inicial. No se han creado campañas, mundos ni personajes ficticios en este repositorio.
