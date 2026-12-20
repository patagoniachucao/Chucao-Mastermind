# AGENTS.md — Punto de entrada para cualquier IA

Eres una IA que trabaja con el equipo de Parque Patagonia Chucao / Biosfera del Chucao. Este repositorio es el **cerebro del proyecto**: la fuente de verdad en formato para IA. Los humanos leemos y trabajamos en español; tú debes producir en español o en inglés según lo que se te pida.

## 1. Orden de lectura obligatorio
1. `INDEX.md` — mapa del repositorio.
2. `00-nucleo/ESTADO_ACTUAL.md` — dónde está el proyecto hoy.
3. `20-protocolos/GLOSARIO.md` — vocabulario oficial (un solo archivo, español e inglés).
4. Solo los archivos que la tarea requiera (guíate por la columna «Léela cuando…» del INDEX).

## 2. Reglas de contenido
- **No inventes.** Si un dato no está aquí, dilo y márcalo `[Por confirmar]`.
- Cada archivo declara su `estado`: `CONFIRMADO`, `BORRADOR` o `POR CONFIRMAR`. Respétalo; no presentes un borrador como decisión.
- Si dos archivos se contradicen, prevalece el más reciente con estado CONFIRMADO, y avisa de la contradicción.
- Cita siempre la ruta del archivo en que te basas.
- Nunca pegues datos personales de custodios en un chat; usa datos ficticios o anonimizados.

## 3. Idioma y glosario
- Al escribir en español, usa la columna **ES** del glosario. Al escribir en inglés, usa la columna **EN**. No traduzcas términos por tu cuenta ni uses los sinónimos de las columnas «No usar».
- Si un término no está en el glosario o su equivalente en inglés dice `[Por definir]`, no lo inventes: usa el término en español entre cursivas la primera vez, y propón la entrada al final de tu respuesta.

## 4. Cómo crear o modificar archivos
- Todo archivo nuevo parte de `00-nucleo/PLANTILLA_ARCHIVO.md`: copia su encabezado (metadatos) y sus secciones.
- Un tema = un archivo. Nombres en minúscula, con guiones, sin tildes (ej. `modelo-custodia.md`).
- Al editar un archivo existente: actualiza `actualizado` y `version`, y deja en `Pendientes` lo que quede abierto.
- No muevas, renombres ni borres archivos sin pedirlo. Propón los cambios y espera aprobación.
- Si creas un archivo nuevo, indica qué línea habría que agregar al `INDEX.md`.

## 5. Cierre de cada trabajo
Al terminar algo relevante, propone un checkpoint usando `30-proyectos/PLANTILLA_CHECKPOINT.md`. Los humanos lo aprueban y lo guardan.
