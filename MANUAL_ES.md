# Manual · ENTROPÍA / 001 v0.2.0

## Los cuatro potenciómetros

| Control | Al bajar | Al subir |
|---|---|---|
| K1 MEM | Mira sobre todo lo más reciente. | Recupera fragmentos más antiguos y conserva durante más tiempo la memoria existente. |
| K2 MUT | Lecturas más largas y próximas a la velocidad original. | Fragmentos irregulares, más inversión y variación de velocidad/tono, reciclaje del material transformado. La velocidad teórica va de ¼× a 4× al extremo; el límite de lectura puede acortar el recorrido de granos largos. |
| K3 DIST | Imagen más estrecha y señal más definida. | Más dispersión estéreo, reflexiones cruzadas cortas y pérdida de extremos espectrales. |
| K4 MIX | 0% es solo la fuente elegida (LINE o INT). | 100% es solo memoria procesada. Entre medias se mezclan las dos ramas. |

El olvido sigue formando parte del instrumento. Depende de la combinación MEM/MUT y de la personalidad del preset: se omiten algunos granos y se borran realmente celdas antiguas. No se controla con MIX. Una mezcla seca no detiene la captura y puede usarse de referencia.

## AUX, pantalla y teclado

| Gesto | Qué ocurre |
|---|---|
| AUX corto, al soltar | Congela o reanuda la admisión de material nuevo. La memoria puede seguir reproduciéndose, reciclarse y olvidar. Con MIX por debajo de 100%, el directo sigue siendo audible. |
| AUX solo, mantenido 1,4 s | Funde el retorno y borra toda la RAM de audio. Mantiene fuente, preset, parámetros y estado Freeze. Si no está en Freeze, vuelve a admitir la señal entrante. No hay deshacer. |
| AUX + primer Do inferior | Alterna LINE / INT. Presiona la tecla antes del umbral de 1,4 s y suelta AUX. No borra memorias anteriores. INT usa un generador estéreo interno; LINE usa la entrada seleccionada por el hardware. |
| AUX + Re / Mi / Fa / Sol / La / Si / Do siguiente / Re siguiente | Carga ORIGEN / FÓSIL / AMNESIA / MUTANTE / ABISMO / ESPECTRO / COLAPSO / RESIDUO, respectivamente. Son teclas físicas de la fila inferior. |
| AUX + otra tecla física | No cambia nada y cancela el gesto solo de AUX si se pulsa antes del umbral largo. |
| Teclas sin AUX, también MIDI | Cada ataque dispara un fragmento afinado con relación a MIDI 60; ocho voces granulares compartidas con el motor automático. En INT se suma un generador de cuatro voces sostenidas. No hay reloj MIDI ni guardado de audio en disco. |

**Recogida del valor:** tras elegir un preset, el potenciómetro no salta al valor físico. Muévelo hacia el porcentaje de la OLED: retoma el control al cruzar el valor cargado o quedar a cuatro puntos. El nombre indica el último preset cargado, incluso si luego lo editas. No se requiere usar el ordenador para cargar ninguno.

| OLED | LED enviado | Significado |
|---|---|---|
| READY / EMPTY | 2, fijo | Espera señal; no hay una celda válida. |
| REC / EMPTY | 3, fijo | Primera celda en captura. |
| REC + MEMORY | 3, fijo | Capta y hay memoria disponible. |
| PLAY / STANDBY | 3, fijo | Sin captura de fuente en este instante, pero la memoria sigue sonando. |
| FROZEN / EMPTY o FROZEN / PLAY | 4, fijo | No admite entrada; puede evolucionar o estar vacía. |
| CLEARING MEMORY | 1, durante el borrado | Fundido y limpieza; luego vuelve al estado anterior de admisión con memoria vacía. |

La fuente LINE/INT se lee en la segunda línea. Los números son los mensajes enviados por Pd al LED; los colores visibles se deben comprobar en el S2. El patch no programa intermitencias. La OLED es la referencia para diferenciar captura y reproducción.

## Qué esperar

Ocho celdas de 32.768 muestras estéreo, alrededor de 5,46 s a 48 kHz o 5,94 s a 44,1 kHz; 2 MiB de memoria de audio. La memoria puede durar más que ese tiempo de ventana porque deja de sobrescribir con silencio y puede reciclar fragmentos. La captura arranca al detectar señal y conserva unos milisegundos previos; la primera celda tarda alrededor de 0,7 s en poder leerse. Con MIX al 100%, que no suene enseguida es normal. El límite digital no protege contra saturación analógica o acoples físicos. No almacena capturas al cambiar de patch.
