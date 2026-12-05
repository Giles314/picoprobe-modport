# Debugprobe

Firmware source for the Raspberry Pi Debug Probe SWD/UART accessory. Can also be run on a Raspberry Pi Pico or Pico 2.

> **Usage dans ce projet** : firmware de la **sonde de debug** (Picoprobe)
> basée sur un Pico, utilisée avec OpenOCD pour déboguer la cible RP2040
> (Compometer). Voir [Configuration de ce fork](#configuration-de-ce-fork)
> et [Compilation (ce projet)](#compilation-ce-projet) ci-dessous.

[Raspberry Pi Debug Probe product page](https://www.raspberrypi.com/products/debug-probe/)

[Raspberry Pi Pico product page](https://www.raspberrypi.com/products/raspberry-pi-pico/)

[Raspberry Pi Pico 2 product page](https://www.raspberrypi.com/products/raspberry-pi-pico-2/)

## Configuration de ce fork

Le Pico utilisé comme sonde a des **GPIO GP3, GP4 et GP5 détruits**
(transistors de descente grillés, chute ~300 µs — voir `../gp_test`).
Le pinout par défaut de `board_pico_config.h` a donc été modifié :

| Signal | Pin originale (défaut) | Pin utilisée (ce fork) | Statut |
|--------|------------------------|------------------------|--------|
| SWCLK  | GP2 | **GP6** | OK |
| SWDIO  | GP3 | **GP7** | GP3 HS |
| UART TX | GP4 | **GP8** | GP4 HS |
| UART RX | GP5 | **GP9** | GP5 HS |
| nRESET | GP1 | **GP1** | OK |
| LED USB | GP25 | GP25 | OK |

Les defines sont dans `include/board_pico_config.h`.

## Compilation (ce projet)

Prérequis : Pico SDK ≥ 2.3.0 (`PICO_SDK_PATH`), cmake, ninja, toolchain
`arm-none-eabi-gcc` (fournis par l'installation VS Code pico-sdk).

```powershell
cd debugprobe
git submodule update --init --recursive   # FreeRTOS (une fois)

mkdir build-pico
cd build-pico
cmake -G Ninja -DPICO_BOARD=pico ..      # -DPICO_BOARD=pico OBLIGATOIRE
ninja
```

> **Important** : sans `-DPICO_BOARD=pico`, CMake utilise `debug_probe`
> par défaut (pins GP12/13/14) et le binaire ne fonctionne pas sur un
> Pico câblé en GP6–GP9.

### Binaire produit

```
debugprobe/build-pico/debugprobe_on_pico.uf2
```

Vérification du pinout intégré :

```powershell
picotool info -a build-pico/debugprobe_on_pico.uf2
# Doit afficher : 6 PROBE SWCLK, 7 PROBE SWDIO, 8 PROBE UART TX, 9 PROBE UART RX
```

### Flash

1. Maintenir **BOOTSEL** enfoncé, brancher le USB de la sonde
2. Copier `debugprobe_on_pico.uf2` sur le lecteur **RPI-RP2**
   — ou : `picotool load -f build-pico/debugprobe_on_pico.uf2`

### Câblage sonde → cible

| Sonde (Pico) | Cible (Compometer) |
|--------------|--------------------|
| GP6 (SWCLK)  | SWCLK              |
| GP7 (SWDIO)  | SWDIO              |
| GP1 (RESET)  | RUN / nRESET       |
| GND          | GND commun         |
| 3V3 (option) | 3V3 cible si besoin d'alim |

---

## Documentation

Debug Probe documentation can be found at the [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html#about-the-debug-probe) and in the [Getting Started with Pico PDF](https://pip.raspberrypi.com/documents/RP-008276-DS).

## Hacking (upstream)

For the purpose of making changes or studying of the code, you may want to compile the code yourself.

First, clone the repository:
```bash
git clone https://github.com/raspberrypi/debugprobe
cd debugprobe
```

Initialize and update the submodules:
```bash
 git submodule update --init --recursive
```

Then create and switch to the build directory:
```bash
 mkdir build
 cd build
```

If your environment doesn't contain `PICO_SDK_PATH`, then either add it to your environment variables with `export PICO_SDK_PATH=/path/to/sdk` or add `-DPICO_SDK_PATH=/path/to/sdk` to the arguments to CMake below. `PICO_SDK_PATH` must point to a version 2.3.0 or greater install.

Run cmake and build the code:
```bash
 cmake ..
 make
```

Done! You should now have a `debugprobe.uf2` that you can upload to your Debug Probe via the UF2 bootloader.

## Building for the Pico 1

If you want to create the version that runs on the Pico, then you need to invoke `cmake` in the sequence above with the `-DPICO_BOARD=pico` option:
```bash
cmake -DPICO_BOARD=pico ..
```

This will build with the configuration for the Pico and call the output program `debugprobe_on_pico.uf2`, as opposed to `debugprobe.uf2` for the accessory hardware.

Note that if you first ran through the whole sequence to compile for the Debug Probe, then you don't need to start back at the top. You can just go back to the `cmake` step and start from there.

## Building for the Pico 2

If using an existing debugprobe clone:
- You must completely regenerate your build directory, or use a different one.
- You must also sync and update submodules.

```bash
git submodule sync
git submodule update --init --recursive
mkdir build-pico2
cd build-pico2
cmake -DPICO_BOARD=pico2 ../
```

This will build with the configuration for the Pico 2 and call the output program `debugprobe_on_pico2.uf2`.

## AutoBaud Mode

Mode which automatically detects and sets the UART baud rate as data arrives.

To enable AutoBaud, configure the USB CDC port to the following custom baud rate:
```
9728 (0x2600)
```
> **Note:** Some Linux serial tools cannot set custom baud values. PuTTY on Windows and any terminal that supports arbitrary baud rates works.

Changing the baud rate to any other value disables AutoBaud.

