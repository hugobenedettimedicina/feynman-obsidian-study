# Feynman Obsidian Study — skill de Claude para estudiar medicina

Una [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) para Claude Code que convierte un vault de Obsidian en un compañero de estudio con **método Feynman + active recall**. El estudiante explica con sus palabras; Claude pregunta, verifica contra literatura actual, corrige y deja todo escrito en las notas.

> **EN:** A Claude Code skill that runs Feynman-technique / active-recall study sessions over an Obsidian vault of medical notes. Claude checks the notes against current guidelines, fixes errors in the files themselves, logs the student's mistakes and tracks progress per topic.

## Por qué existe

Nació de varios meses de estudio real en la carrera de medicina (pediatría, neurología, urología, ginecología y obstetricia, urgencias, ECOE). Lo que aprendí en ese tiempo:

- **Los apuntes de clase tienen errores.** Si la IA usa tus notas como fuente de verdad, refuerza el error. La skill contrasta cada nota con guías actuales antes de preguntar y la corrige en el archivo.
- **Entender no es recuperar.** Se puede explicar un concepto bien y fallar el número en frío. Por eso las cifras exactas tienen su propia ronda, al final, y los datos que fallan dos veces se practican solos y espaciados.
- **El orden importa.** Primero se reconstruye el mapa conceptual siguiendo la nota; después se exigen los datos duros.
- **La forma de corregir importa.** Primero la respuesta correcta y el porqué, en párrafos; nada de listas de incorrectos que terminan desmotivando.

## Qué hace

1. Lee una **nota de método** en el vault: tu perfil, tus fallos recurrentes y la tabla de avance. Tú la editas en Obsidian y la skill la obedece.
2. Verifica la nota del tema contra fuentes actuales y corrige los errores del apunte con callouts (`> [!warning]`).
3. Pregunta de lo general a lo específico, avisa cuando la pregunta tiene dos partes y usa tablas de contraste entre entidades que se confunden.
4. Registra tus errores al final de cada nota (solo la versión correcta) y lo pendiente como checklist.
5. Cierra con un balance y actualiza la tabla de avance.

## Instalación

```bash
git clone https://github.com/hugobenedettimedicina/feynman-obsidian-study.git
cp -r feynman-obsidian-study/feynman-obsidian-study ~/.claude/skills/
```

Luego copia `templates/METODO DE ESTUDIO CON IA.md` a una carpeta `organizacion/` de tu vault y complétala.

## Uso

Abre Claude Code en la carpeta de tu vault y escribe:

```
inicia la sesión de estudio — tema: síndrome nefrítico
```

También funciona con "hazme solo las preguntas", "ronda en frío" o "ronda de cifras".

## Estructura

```
feynman-obsidian-study/
├── SKILL.md                              # el protocolo
└── templates/
    └── METODO DE ESTUDIO CON IA.md       # nota de método para el vault
```

## Aviso

Herramienta de estudio, no de decisión clínica. Las correcciones de la IA también pueden equivocarse: revisa las fuentes que cita.

## Licencia

MIT
