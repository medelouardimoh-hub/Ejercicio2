# ENDES Ejercicio 02

Proyecto Java de Eclipse para el ejercicio de repositorio y depuración.
El código procede de [y0rg/ENDES](https://github.com/y0rg/ENDES/tree/43bce1994fc632f602fca7568b73acb4f301dc7a). Se han añadido comentarios explicativos.

## Ejecutar en Eclipse

1. En Eclipse, abre **File → Import → General → Existing Projects into Workspace**.
2. Selecciona la carpeta `ENDES-Ejercicio02` o el archivo ZIP y pulsa **Finish**.
3. En **Package Explorer**, selecciona `DeckCards.java` o `HolaMundo.java` y usa **Run As → Java Application**. El proyecto tiene configurado el entorno de ejecución `JavaSE-21`.

Para seguir la mezcla, pon un punto de ruptura en `Card tmp = deck.get(i)` y usa **Debug As → Java Application**. En **Variables** puedes consultar `i` y `j`. Usa **Step Over** (F6) para avanzar por el intercambio.
