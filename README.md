# RPG Mierder

Demo de juego de rol por terminal escrita en **Batch** para Windows. Es un
proyecto de prácticas de DAM para trastear con scripts `.bat`: incluye un
juego de decisiones, un modo de combate casero, arte ASCII/ANSI y música de
fondo.

> Práctica de DAM. El código es de aprendizaje y puede tener errores o partes
> sin pulir; se conserva como recuerdo.

## Qué incluye

- `Jugar_RPG_Mierder.bat`: punto de entrada del juego.
- `texto/`: escenas, textos de combate y mensajes del juego.
- `ansi/`: imágenes convertidas a ANSI para mostrar en la terminal.
- `music/`: pistas de audio que suenan durante la partida.
- `miplayer/`: pequeño reproductor de audio (código y ejecutable).
- `mipx2ansi/`: utilidad para convertir imágenes PNG a ANSI (código y ejecutable).
- `pruebas_combate.bat`: lanzador para probar el modo de combate.

## Requisitos

- Windows 10 u 11 (el script usa `chcp 65001`, colores ANSI y `start`).
- Consola compatible con colores ANSI (Windows Terminal o la consola moderna).
- No hace falta instalar nada más: los ejecutables auxiliares van incluidos.

## Cómo se juega

Desde la raíz del repositorio, en una terminal de Windows:

```bat
Jugar_RPG_Mierder.bat
```

El script abre el reproductor con la música de introducción, muestra el título
en ANSI y va pidiendo decisiones por teclado. Para probar solo el combate:

```bat
pruebas_combate.bat
```

## Notas

- El repositorio incluye binarios y varios megas de audio e imágenes; es
  normal que ocupe bastante para lo que es.
- Si la música no arranca, revisa que `miplayer.exe` y la carpeta `music/`
  estén junto al `.bat`.
- Para generar tus propias imágenes ANSI están los scripts de `mipx2ansi/`.

## Estado

Práctica de batch terminada como demo funcional, con código y recursos
orientados a aprender y experimentar. No está pensada para producción.
