# Duelo Deco 🛋️

Juego para dos en el móvil: **Winner 👑 vs Loser 💅**. ¿Quién decora mejor?

- 7 casas base a elegir (loft industrial, piso nórdico, ático mediterráneo, casa de pueblo, estudio japandi, piso señorial, casita boho).
- 5 niveles: salón, dormitorio, cocina-comedor, baño y terraza.
- Presupuesto por nivel que crece según la nota y lo que ahorres.
- Eventos sorpresa (rebajas, regalo de la suegra, contrarreloj…), retos por nivel y catálogo con reseñas.
- Cada diseño lo puntúa la pareja (60 pts) y **Don Cojín**, un crítico automático basado en reglas de interiorismo y tendencias 2026 (40 pts).
- Sincronización en tiempo real entre los dos móviles vía [ntfy.sh](https://ntfy.sh) (sin registro).

Todo está en `index.html`. Para probarlo en un solo navegador: `index.html?local=1&p=a` y `?local=1&p=b` en dos pestañas.

## Muebles

Los muebles son renders de modelos 3D: la mayoría son muebles reales escaneados/modelados por [Poly Haven](https://polyhaven.com) (licencia CC0) y el resto se han modelado a medida. Cada pieza se muestra a su tamaño real (`assets.json` guarda el ancho en metros) y con perspectiva: cuanto más cerca de la cámara, más grande.
