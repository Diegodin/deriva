# Deriva

Juego arcade de disparos espaciales con estética neón synthwave. Pilotas una pequeña nave que gira, acelera y dispara a rocas que se parten en trozos más pequeños, oleada tras oleada.

**Juega aquí:** https://diegodin.github.io/deriva/

- Un solo archivo HTML, **sin dependencias**: Canvas 2D, JavaScript puro y sonido sintetizado con Web Audio.
- Lienzo de **800×600 px**, que se adapta a pantallas más pequeñas.
- Controles táctiles en móviles.

## Controles

| Acción | Teclado |
| --- | --- |
| Girar | `←` `→` o `A` `D` |
| Acelerar | `↑` o `W` |
| Disparar | `Espacio` o `J` |
| Escudo | `Shift` o `K` |
| Pausa | `P` o `Esc` |
| Sonido | `M` |

## Reglas

- **Rocas:** las grandes (moradas) se parten en medianas (rosas), y estas en pequeñas (cian). Valen 20, 50 y 100 puntos.
- **Oleadas:** cada una trae más rocas y más rápidas.
- **Vidas:** empiezas con 3 y ganas una extra cada 10.000 puntos.
- **Escudo:** dura 1,8 s, destruye las rocas que toca y se recarga en 7 s.
- **Cristal amarillo:** a veces lo sueltan las rocas grandes y da triple disparo durante 10 s.
- **Récord:** se guarda en tu navegador.

## Ejecutar en local

Abre `index.html` en cualquier navegador moderno. No hace falta instalar nada.

## Licencia

[MIT](LICENSE)
