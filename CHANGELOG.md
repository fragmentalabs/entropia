# Changelog

## 0.2.0 · Revisión privada
- K4 pasa de Olvido a MIX (100% procesado sin paso directo). K1 queda dedicado a persistencia y antigüedad.
- Alta MUT: más contraste en duración, velocidad, dirección y densidad; más recorrido estéreo y espectral de DIST.
- Captura a partir de señal, con preentrada breve. Las pausas dejan tocar la memoria sin sustituirla continuamente por silencio.
- Corregida la lectura del último banco cuando no hay escritura activa; una toma corta ya se puede recuperar aunque se congele antes de llenar el segundo banco.
- Ocho presets con recogida suave de potenciómetros. Los acordes con AUX se leen desde las teclas físicas, no desde MIDI; no disparan Freeze/Clear antes del umbral.
- OLED separa origen, preset, parámetros y estados. Borrado con fundido y umbral de 1,4 segundos.
- Guías ES/EN, diagramas, archivo de presets y pruebas comparables.

## 0.1.0 · Revisión anterior
Primera versión del motor: memoria circular estéreo, granos, generador interno, Freeze, Clear y borrado probabilístico. Conservada en un ZIP aparte.
