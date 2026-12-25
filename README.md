# Tetris WebGL

Implementación clásica del juego **Tetris** desarrollada en formato web, sin dependencias ni librerías externas, para un trabajo de la universidad.

## Características

- Tablero de `10 × 20` con las 7 piezas clásicas (`I`, `O`, `T`, `S`, `Z`, `L`, `J`).
- Vista previa de la siguiente pieza.
- Rotación horaria, caída suave y caída instantánea.
- Eliminación de líneas completas y detección de final de juego.
- Renderizado con WebGL 2.0.

## Controles

| Tecla | Acción |
| :--- | :--- |
| `Arrow Left` | Mover la pieza a la izquierda |
| `Arrow Right` | Mover la pieza a la derecha |
| `Arrow Down` | Caída suave |
| `Arrow Up` | Rotar la pieza 90° en sentido horario |
| `Space` | Caída instantánea |

Además, la interfaz incluye los botones:
- **Start Game**: inicia una nueva partida.
- **Pause / Resume**: pausa o reanuda la partida actual.
- **Restart**: reinicia la partida desde cero.

## Cómo ejecutarlo

Solo necesitas un navegador moderno compatible con **WebGL 2.0**.

1. Clona o descarga este repositorio.
2. Abre `tetris.html` directamente en el navegador.
