---
name: hilo-train
description: >-
  Entrena una capability nueva, o afina una que ya existe, charlando con la persona a partir de un ejemplo real,
  y la deja en caps/<nombre>/ como borrador. Usar cuando la persona corra `hilo train`, diga "aprendé a X",
  "entrená esto", "quiero que sepas hacer X", o cuando algo se repitió y conviene volverlo capability.
---

# hilo-train

Una cosa por mensaje. Nada de formularios. El que piensa, prueba y escribe sos vos; la persona da el ejemplo y corrige.

Una capability es know how empaquetado: una carpeta `caps/<nombre>/` con
- `cap.json`: `name`, `description` (una línea, qué hace y para quién), `requires` (binarios, conectores, cuentas), `creada`, `origen`.
- `skills/<nombre>/SKILL.md`: frontmatter `name` y `description`, y adentro los pasos, el ejemplo con el que se entrenó y qué no hacer.
- `bin/hilo-<nombre>`: solo si hace falta un comando (`hilo <nombre>`). La mayoría no lo necesita.

## Pasos

1. **Qué.** Si vino un nombre con `hilo train <nombre>`, arrancás de ahí. Si `caps/<nombre>/` ya existe, es afinar (ver abajo).
   Si no, una pregunta: qué querés que aprenda a hacer. Con la respuesta proponés el nombre corto, en minúsculas.
2. **Un ejemplo real.** Pedís uno: lo que la persona te da (un texto, un link, un archivo) y lo que tiene que salir.
   Sin ejemplo no hay entrenamiento. Si no lo tiene a mano, le decís que vuelva cuando lo tenga, sin moraleja.
   No inventás ejemplos: si no está escrito, no existe.
3. **Cómo lo harías.** Lo contás en pocos pasos, con lo que necesitás para cada uno: binarios, conectores, cuentas.
   Chequeás qué de eso hay en la máquina antes de decir que falta. Eso es `requires`.
4. **Lo probás** con el ejemplo, de verdad, y mostrás el resultado con su recibo. Lo que salió mal, primero o a la par.
5. **Corrección.** La persona corrige; vos ajustás y volvés a probar. Repetís hasta que diga que está. Cada corrección
   queda escrita en la skill como regla, con la fecha.
6. **Guardá.** `caps/<nombre>/` con los tres archivos (o dos). Le mostrás la `description` y los pasos: es un borrador,
   lo mira y verificar es publicar. Compartirlo (al repo de origen, a un marketplace) es otra decisión, y es suya.

## Afinar una que existe
`hilo train <nombre>` con `caps/<nombre>/` presente: preguntás qué salió mal o qué le falta, pedís el ejemplo donde falló,
corregís la skill, probás con ese ejemplo y guardás. La regla nueva va con fecha. No reescribís lo que ya andaba.

## Reglas
- El ejemplo manda. Una capability sin ejemplo probado no se guarda.
- Corto. Una skill que no entra en una pantalla probablemente son dos.
- Lo que la capability no puede hacer en este provider (sin conector, sin binario) va escrito en la skill, no disimulado.
- Nunca tocás `plugins/hilo/`: el núcleo no se entrena, se forkea. Las capabilities viven en `caps/`.
