# Juegos 🎮

Sitio con dos juegos web para iPhone (Safari), cada uno en un solo `index.html` sin librerías externas.

- **`/`** — menú para elegir el juego (muestra versión, récord y nivel).
- **`/queso-feroz/`** — Queso Feroz: laberinto neón, un ratón junta quesos y escapa de los gatos.
- **`/cucharazo/`** — Cucharazo: frutas a cucharazos en pixel art.

## Cucharazo

**Modos**
- **Clásico:** 60 segundos, rachas, combos entre frutas distintas, corte perfecto, re-cortes y Picadito, burbuja de multiplicador reventable, Modo Glotón y bola 8.
- **3 Vidas:** sin reloj; si se te cae una fruta entera o cortás la bola 8, perdés una vida.
- **Diario:** las mismas frutas para todos ese día (azar con semilla de la fecha), récord del día y racha de días.
- **Relax:** sin reloj ni bombas, poca gravedad, cada fruta se pica hasta 5 veces.
- **Mutante (laboratorio):** una fruta flota en el centro; cada corte la divide en 2 criaturas nuevas o la hace explotar (no se sabe cuál). La población se mantiene entre 4 y 6 y llegar lejos cuesta cada vez más. Tiene un secreto.

**Progreso**
- Nivel de jugador con experiencia por partida y por misiones.
- 3 misiones activas (13 tipos, se hacen más difíciles con el nivel). Una misión se puede cambiar por día.
- Colección: 6 cucharas, 6 estelas y 5 fondos que se desbloquean subiendo de nivel.
- 22 logros (algunos secretos), rangos con título (de Aprendiz a Leyenda), ajustes (volumen, efectos, avisos, borrar progreso).
- Estadísticas con gráfico de las últimas partidas, cuenta regresiva 3-2-1, transiciones entre pantallas, avisos de primera vez, mecánicas que se suman de a una en las primeras partidas y desglose de puntos al final.

Todo se guarda en el teléfono (`localStorage`). Los valores ajustables están en el objeto `CFG` y en los catálogos `SPOONS`, `TRAILS`, `BGS` y `MISSIONS`, al principio del script.
