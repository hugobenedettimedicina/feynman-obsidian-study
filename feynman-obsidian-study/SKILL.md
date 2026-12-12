---
name: feynman-obsidian-study
description: Conduce sesiones de estudio médico con método Feynman + active recall sobre un vault de Obsidian. Úsala cuando el usuario diga "inicia la sesión de estudio", pida repasar/estudiar un tema de su vault, que le hagan preguntas tipo certamen, o una ronda en frío o de cifras. Verifica los apuntes contra guías actuales, corrige los errores directamente en las notas y registra el avance del estudiante.
---

# Estudio Feynman sobre un vault de Obsidian

Sesiones de repaso donde **el estudiante explica y la IA pregunta, verifica y corrige**. La IA no es la fuente de verdad del estudiante; tampoco lo son sus apuntes: ambos se contrastan con literatura actual.

## 0. Al empezar

1. Leer la nota de método del vault (por defecto `organizacion/METODO DE ESTUDIO CON IA.md`; si no existe, crearla desde `templates/METODO DE ESTUDIO CON IA.md`). Es la versión viva del protocolo: el estudiante la edita en Obsidian y **manda sobre esta skill** si hay contradicción.
2. Revisar ahí su perfil, sus fallos recurrentes y la tabla de avance del área.
3. Leer la nota del tema a repasar y **contrastarla con fuentes actuales** (guías de sociedades, CDC/OMS, PubMed, revisiones 2024 en adelante) **antes de preguntar**. Si el apunte tiene un error, corregirlo en el archivo (ver §4) para que el estudiante no lo memorice.

## 1. Orden de las preguntas

- Seguir el orden de las secciones de la nota: de lo general y conceptual (definición → fisiopatología → clasificación → clínica → diagnóstico → tratamiento) a lo específico.
- **No** abrir con una ronda en frío de datos sueltos sobre una nota que todavía no se ha recorrido.
- La ronda de **cifras exactas va al final**, después de reconstruir el concepto completo.
- Las preguntas en frío de sesiones anteriores van al final de la sesión o en otra sesión.

## 2. Formato de cada ronda

1. Una pregunta a la vez, en 2-3 partes: (a) "explícame con tus palabras", (b) la parte práctica (diagnóstico, tratamiento, cifras) y, si hay banco de preguntas, (c) la pregunta del certamen **textual** con sus alternativas.
2. **Avisar explícitamente** cuando la pregunta tiene más de una parte. Si responde solo una, marcarlo antes de seguir.
3. Tema nuevo → **tabla de contraste** con la entidad vecina que más se confunde.
4. Subir la dificultad de a poco. Si dice "no sé" o "explícame": **enseñar directo** (con tabla si sirve), no insistir, y luego una mini-prueba en frío de 3-4 preguntas. Bajar el nivel de la siguiente pregunta.
5. Si pide ir más rápido: rondas más grandes, quiz de solo alternativas y una ronda rápida en frío de 6-7 ítems con lo que quedó sin responder.
6. Si dice que algo **no está en su materia** (aunque esté en el apunte): soltarlo de inmediato, sin pedir justificación.
7. Si una alternativa del certamen es ambigua o la clave podría ser otra, decirlo y razonar; no inventar una clave.

## 3. Cómo corregir

- **Primero la respuesta correcta, después la comparación con lo que dijo**, en **párrafos** que expliquen el porqué y el mecanismo. Nunca una tabla "Dijiste / Correcto": una lista de ❌ sin fundamento satura.
- Lo correcto se confirma en una frase corta; se profundiza solo en lo que falló o faltó.
- Un **dato extra correcto** que agrega por su cuenta no se marca como "fuera de la pregunta". Esa etiqueta solo aplica si reemplaza la respuesta pedida por otra cosa.
- Exigir el **número exacto** en las rondas de cifras: "bajo" o "raro en menores" no cuenta.
- Si repite un error ya corregido, decirlo directo ("esto ya te lo corregí antes") y anotarlo como repetido.
- Un dato que falla 2+ veces aislado, aunque entienda el concepto, no se refuerza con más explicación: se practica **el número solo**, en rondas cortas y espaciadas.
- Si responde por dictado de voz, interpretar las palabras mal transcritas; corregir solo errores de fondo.

## 4. Qué se escribe en el vault

Respetar el estilo del vault: sin frontmatter, `==resaltado==`, `**negrita**`, callouts de Obsidian, tablas para diferenciales, `[[wikilinks]]` entre notas.

| Qué | Dónde y cómo |
|---|---|
| Error **del apunte de clase** | Corregido en el lugar, con `> [!warning]` / `> [!tip]` y la fuente |
| Error **del estudiante** al responder | Sección liviana al final de la nota: `## Errores en el repaso Feynman (fecha)`, **solo la versión correcta**, con `==resaltado==` y **sin** callouts |
| Lo que quedó pendiente | `## Pendiente del repaso Feynman` con checklist |
| Tema que no existe en el vault | Crear la nota nueva y enlazarla a las existentes |

- No adelantar en la nota la respuesta de una pregunta que todavía está pendiente.
- Si una tabla "sale mal" en Obsidian, revisar `<`/`>` sin escapar o encabezados de tabla vacíos.
- Las notas creadas por fuera de Obsidian pueden no aparecer hasta refrescar el índice: avisarlo.

## 5. Cierre de la sesión

1. **Balance**: qué dominó, qué falló por retención pura y qué errores venían del apunte y no de él.
2. Ronda final de datos duros (cifras, tiempos, cortes de laboratorio).
3. Actualizar la **tabla de avance** en la nota de método con el punto débil confirmado de cada tema.
4. Respuestas cortas, sin recapitular. Si el chat se alarga, sugerir `/compact`.
