![ENTROPÍA / 001 · EH KOM · Fragmental Labs](ENTROPIA_Banner.jpg)

# ENTROPÍA / 001

**Una máquina que recuerda el sonido, pero olvida cómo era.**  
*A machine that remembers sound but forgets what it sounded like.*

[Instalar / Install](#instalar--install) · [Guía ES](MANUAL_ES.md) · [English manual](MANUAL_EN.md) · [PDF ilustrado](ENTROPIA.pdf) · [Patchstorage](https://patchstorage.com/entropia-001-%C2%B7-eh-kom/) · [Changelog](CHANGELOG.md)

Procesador estéreo de memoria sonora para el **Critter & Guitari Organelle S2**. Captura sonido, lo reconstruye a partir de granos y guarda parte de lo que acaba de reconstruir. Con el tiempo unos fragmentos mutan y otros desaparecen. No es un looper ni un delay de repeticiones fijas.

ENTROPÍA is a stereo sound-memory processor. It captures sound, reassembles it in grains, feeds part of that reconstruction back into memory and deletes some fragments. Leave one note hanging and listen to what it becomes.

## Instalar / Install

1. Download the named **ENTROPIA-001_v0.2.0_EHKOM.zip** from [Releases](../../releases) or [Patchstorage](https://patchstorage.com/entropia-001-%C2%B7-eh-kom/). GitHub's automatic source archives are not the install package.
2. Extract it and copy **ENTROPIA-001-02** into the Organelle's **Patches** folder. Start with low hardware volume. LINE is selected by default.
3. Hold **AUX + G** for MUTANTE and play a note. Allow the first memory cell to fill, then tap AUX to freeze new input and listen. Compare with **AUX + D** (ORIGEN) and **AUX + E** (FÓSIL).

En español: copia la carpeta completa **ENTROPIA-001-02** a **Patches**. Mantén AUX y toca **Sol** para MUTANTE. Toca una nota, espera a que se llene la primera celda y pulsa AUX para congelar la entrada. Compara con **Re** (ORIGEN) y **Mi** (FÓSIL).

## Controles / Controls

![Mapa de potenciómetros, AUX y teclas del Organelle](CONTROLS.png)

- **MEM / Memory:** cuánto dura la memoria y qué tan atrás lee.
- **MUT / Mutation:** cambios de tiempo, velocidad, tono y dirección.
- **DIST / Distance:** filtro, dispersión estéreo y profundidad.
- **MIX:** 0% direct only, 100% memory only.
- **AUX:** tap to freeze/resume new input; hold alone for **1.4 seconds** to fade and clear working memory. No files are deleted. **AUX + lowest C** switches LINE / INT. In INT, play the keys to generate material.

## Presets

![Banco integrado de ocho presets con sus atajos](PRESETS.png)

Hold **AUX** and tap the indicated lower-row key. These eight presets are built in. Turn each knob through its displayed value after recalling a preset to regain manual control. Values are also available as [JSON](PRESETS.json).

## Validación / Validation

**v0.2.0 is a public preview.** Tested in Pure Data at 44.1/48 kHz. We do not claim physical validation of this revision on the Organelle S2. The eight-preset audio comparison is a Pure Data render, not a hardware recording. See the [test report](PRUEBAS.md). Suggestions, settings and recordings are welcome.

[Usage terms](LICENSE.txt) · EH KOM · Fragmental Labs
