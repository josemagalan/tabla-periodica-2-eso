# Los elementos químicos · 2º ESO

Aplicación web interactiva para aprender los **nombres y símbolos de los elementos químicos** en 2º de la ESO.

Incluye los **73 elementos** que entran en el curso: del hidrógeno (1) al bario (56) y del hafnio (72) al radio (88).
No incluye los lantanoides (57–71), los actinoides (89–103) ni los elementos a partir del rutherfordio (104).

## Qué se puede hacer

### 📖 Estudiar
- Tabla periódica con los colores del libro: no metales, semimetales, metales y gases nobles.
- Al tocar un elemento aparece su ficha: número atómico, grupo y familia, periodo y tipo.
- Curiosidades sobre los símbolos «raros» (Na, K, Fe, Cu, Ag, Au, Hg, Pb, Sn, Sb, S, W).
- Modo repaso: se ocultan los símbolos, los nombres o ambos, y el alumno toca cada casilla para comprobar.
- **🚦 Mi semáforo:** colorea la tabla en verde («me lo sé»), amarillo («más o menos») y rojo («no me lo sé»).
  - El color sale solo de las respuestas en la práctica.
  - El alumno también puede **pintar cada elemento a mano**, o un grupo o un periodo entero tocando su número. La marca a mano manda sobre el color automático.
  - Después puede **practicar solo los elementos de los colores que elija**, por ejemplo solo los rojos, o los rojos y los amarillos.

### 🎯 Practicar
- Se ve un **símbolo** y hay que **escribir el nombre** (Fe → Hierro), o se ve un **nombre** y hay que **escribir el símbolo** (Hierro → Fe).
  Por defecto, los dos tipos de pregunta salen mezclados, pero también se puede practicar solo uno de ellos.
- Por defecto se responde **escribiendo**. Se puede exigir o no la tilde y el uso correcto de mayúsculas en el símbolo (Na, no NA).
- Para empezar hay una opción más fácil: **elegir entre 4 opciones**. Las opciones incorrectas son confusiones típicas, como So para el sodio o Nitrógeno para Na.
- Para practicar solo unos elementos hay tres formas:
  - **Por colores del semáforo** (rojos, amarillos, verdes o sin practicar).
  - **Por grupos y periodos**, con filtros para ir por partes.
  - **Eligiéndolos en la tabla periódica**: se toca cada elemento para añadirlo o quitarlo. Si se toca el número de un grupo o de un periodo, se marca o se desmarca entero.
- **Enlace con una selección:** desde «Elegirlos en la tabla periódica» se puede copiar un enlace que abre la app con esos elementos ya marcados. Sirve para pasar a los alumnos la lista de cada tema. Por ejemplo:
  `https://josemagalan.github.io/tabla-periodica-2-eso/?elementos=H,He,Li,Be,B,C,N,O,F,Ne`
- Pistas, rachas, corrección explicada y, al final, repaso de los fallos.
- Se puede usar con el teclado: las teclas 1–4 eligen una opción e Intro pasa a la siguiente pregunta.

El progreso se guarda en el navegador del alumno (`localStorage`). No hay registro ni se envían datos a ningún sitio.

## Publicarla con GitHub Pages

1. En el repositorio, ve a **Settings → Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. Elige la rama **main**, la carpeta **/ (root)** y pulsa **Save**.
4. En uno o dos minutos estará disponible en:
   **https://josemagalan.github.io/tabla-periodica-2-eso/**

## Personalizar

Todo está en un único archivo, `index.html`, sin dependencias externas, así que también funciona sin conexión.

- Los elementos están en la lista `RAW`, con el formato `[número atómico, símbolo, nombre, grupo, periodo, tipo]`.
- Las formas alternativas aceptadas (Zinc, Criptón, Tungsteno, Iodo…) están en `ALT`.
- Las curiosidades que aparecen en la ficha y en las correcciones están en `NOTA`.
