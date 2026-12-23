# Juegos 🎮

Sitio con dos juegos web para iPhone (Safari) y PC, cada uno en un solo `index.html` sin librerías externas.

- **`/`** — menú para elegir el juego (muestra versión, récord y nivel).
- **`/queso-feroz/`** — Queso Feroz: laberinto neón, un ratón junta quesos y escapa de los gatos.
- **`/cucharazo/`** — Cucharazo: frutas a cucharazos en pixel art.

## Cucharazo

**Modos**
- **Clásico:** 60 segundos, rachas, combos entre frutas distintas, corte perfecto, re-cortes y Picadito, burbuja de multiplicador reventable, Modo Glotón y bola 8.
- **3 Vidas:** sin reloj; si se te cae una fruta entera o cortás la bola 8, perdés una vida.
- **Diario:** las mismas frutas para todos ese día (azar con semilla de la fecha), récord del día y racha de días.
- **Relax:** sin reloj ni bombas, poca gravedad, cada fruta se pica hasta 5 veces.
- **Mutante (laboratorio):** una fruta flota en el centro; cada corte la divide en 2 criaturas nuevas o la hace explotar (no se sabe cuál). Cada corte: 50% se divide, 50% explota; con más de 6 en pantalla la chance de dividirse baja de a poco. Generación indefinida. Tiene un secreto.

**Sensación del corte**
- "Perfecto" se mide con la línea del trazo: si pasa por el centro de la fruta (25 % del radio), cuenta.
- Los pedazos destellan y gotean jugo, los cortes fuertes tienen una pausa mínima y los cortes seguidos arman una melodía.
- Una barrita debajo de RACHA muestra cuánto falta para perderla; la bola 8 avisa con un latido grave al salir.
- Al volver de la pausa hay una cuenta 3-2-1 (menos en Relax y Mutante).

**Economía (tu negocio)**
- Cada corte da **pepitas de oro**: el primer corte de una fruta da más y cada re-corte da la mitad que el anterior. Las pepitas van a la **bolsa** y nunca se pierden.
- La **caja registradora** vende pepitas por segundo y las convierte en **plata** (también mientras no jugás, hasta 8 h). Tiene un tope: hay que pasar a cobrar.
- Con plata se sube de nivel la caja (vende más rápido y guarda más) y las **frutas** (+50% de pepitas por nivel).
- El menú es "cortable": JUGAR abre tu negocio y los íconos (caja, mejorar, bolsa y ¡a cortar!) se eligen cortándolos.

**Progreso**
- Nivel de jugador con experiencia por partida y por misiones.
- 3 misiones activas (13 tipos, se hacen más difíciles con el nivel). Una misión se puede cambiar por día.
- Colección: 6 cucharas, 6 estelas y 5 fondos que se desbloquean subiendo de nivel.
- 22 logros (algunos secretos), rangos con título (de Aprendiz a Leyenda), ajustes (volumen, efectos, avisos, borrar progreso).
- Estadísticas con gráfico de las últimas partidas, cuenta regresiva 3-2-1, transiciones entre pantallas, avisos de primera vez, mecánicas que se suman de a una en las primeras partidas y desglose de puntos al final.

Todo se guarda en el teléfono (`localStorage`). Los valores ajustables están en el objeto `CFG` y en los catálogos `SPOONS`, `TRAILS`, `BGS` y `MISSIONS`, al principio del script.
