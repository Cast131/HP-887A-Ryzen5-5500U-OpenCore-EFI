# HP 15-ef2xxx (HP 887A) — Ryzen 5 5500U OpenCore EFI

Carpeta `EFI` lista para usar con **OpenCore 1.0.8** en portátiles **HP 15-ef2xxx** (placa base **HP 887A**, AMD Ryzen 5 5500U) con **macOS Tahoe (`25G342`)**, pensada para que puedas preparar tu USB de arranque fácilmente **desde Windows o Linux** aunque tengas poca experiencia.

![macOS Tahoe en HP 15-ef2xxx - Acerca de este Mac](assets/about-this-mac.jpg)

> [!IMPORTANT]
> Por seguridad y privacidad, esta `EFI` **no incluye** un número de serie personal. Antes de arrancar con ella, sigue el **Paso 2** para generar tu propio SMBIOS (`MacBookPro16,2`) desde Windows o Linux.

---

## Versiones y compatibilidad

| Componente | Versión / Valor |
| --- | --- |
| **OpenCore** | `1.0.8` |
| **macOS** | macOS Tahoe (`25G342`) |
| **SMBIOS** | `MacBookPro16,2` |

### Especificaciones del hardware

| Componente | Detalle | Kexts / Configuración |
| --- | --- | --- |
| **Equipo / Placa** | HP Laptop 15-ef2xxx (`HP 887A`) | SSDTs ACPI en `EFI/OC/ACPI/` |
| **CPU** | AMD Ryzen 5 5500U (Lucienne / Renoir) | `AMDRyzenCPUPowerManagement.kext`, `SMCAMDProcessor.kext`, `ForgedInvariant.kext` |
| **Gráficos (iGPU)** | AMD Radeon Vega 7 | `NootedRed.kext` |
| **Audio** | Realtek ALC236 | `SimpleHDA.kext` (`shdaid=11` en `boot-args`) |
| **Wi-Fi / Bluetooth** | Realtek RTL8822CE (`0bda:b00c`) | `AirportRTW.kext`, `RealtekRTL8822C.kext`, `RealtekBluetoothFirmware.kext`, `BlueToolFixup.kext`, `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, `AMFIPass.kext` |
| **SSD NVMe** | SK hynix BC711 / PC711 | `PC711Probe.kext`, `NVMeFix.kext` |
| **Batería / Brillo / Input** | EC, teclado, touchpad I2C, USB | `ECEnabler.kext`, `SMCBatteryManager.kext`, `BrightnessKeys.kext`, `VoodooPS2Controller.kext`, `VoodooI2C.kext`, `VoodooI2CHID.kext`, `USBMap.kext` |

### Qué funciona y limitaciones
- **Funciona:** aceleración gráfica Metal (Vega 7), brillo y teclas de brillo, altavoces internos y jack 3.5 mm, Wi-Fi y Bluetooth, gestión de energía AMD, batería, touchpad I2C, teclado y puertos USB mapeados.
- **Limitación conocida:** el **micrófono digital interno** está conectado al *AMD Audio Coprocessor* (`pci1022,15e2`), que no tiene soporte nativo en macOS. Para llamadas o grabaciones usa un micrófono USB, auriculares con jack TRRS o auriculares Bluetooth.

---

## Guía paso a paso desde Windows o Linux (principiantes)

### Paso 1: Descargar este repositorio
- **Sin usar Git:** en GitHub pulsa el botón verde **Code → Download ZIP** y descomprime la carpeta en tu Escritorio.
- **Con Git:**
  ```bash
  git clone https://github.com/Cast131/HP-887A-Ryzen5-5500U-OpenCore-EFI.git
  ```

---

### Paso 2: Generar tu propio SMBIOS (obligatorio)

Cada Mac necesita un número de serie único para que funcionen servicios como App Store, iCloud o iMessage sin conflictos. Puedes hacerlo de forma automática con un agente de IA o manualmente:

#### Opción A — Automática con Antigravity o OpenCode (recomendada si tienes poca experiencia)
1. Abre la carpeta `HP-887A-Ryzen5-5500U-OpenCore-EFI` en **Antigravity** o **OpenCode** (en Windows o Linux).
2. Copia y pega este **prompt** en el chat:

```text
Estoy en Windows/Linux y tengo poca experiencia con Hackintosh. Necesito preparar esta carpeta EFI (HP 15-ef2xxx / placa HP 887A, Ryzen 5 5500U, OpenCore 1.0.8) en un pendrive USB sin tocar mi disco interno.

### Tareas
1. Descarga o usa GenSMBIOS (Python) para generar un SMBIOS único y válido para el modelo `MacBookPro16,2` (`SystemSerialNumber`, `MLB`, `SystemUUID` y un `ROM` de 6 bytes).
2. Edita únicamente `EFI/OC/config.plist` dentro de `PlatformInfo -> Generic` para reemplazar `CAMBIAR_POR_TU_SERIAL`, `CAMBIAR_POR_TU_MLB`, `CAMBIAR_POR_TU_UUID` y `ROM` (tipo `data`, 6 bytes), manteniendo intacto `SystemProductName` (`MacBookPro16,2`) y todo el resto de parches, SSDTs y kexts.
3. Valida con Python (`plistlib`) que `EFI/OC/config.plist` siga siendo un XML/plist válido sin errores de sintaxis.
4. Guíame paso a paso en mi sistema operativo (Windows o Linux) para formatear un pendrive USB en FAT32, descargar el instalador de recuperación de macOS si hace falta (`macrecovery.py`) y copiar la carpeta `EFI/` al USB para arrancar por primera vez.

### Restricciones
- No modifiques ni borres las particiones de mi disco interno (Windows/Linux).
- No subas ni hagas `git push` de los nuevos identificadores SMBIOS a ningún repositorio público.
```

#### Opción B — Manual con GenSMBIOS + ProperTree (Windows o Linux)
1. Asegúrate de tener **Python 3** instalado (en Windows desde [python.org](https://www.python.org/downloads/) marcando *Add Python to PATH*; en Linux suele venir preinstalado).
2. Descarga [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS):
   - En **Windows:** ejecuta `GenSMBIOS.bat`.
   - En **Linux:** ejecuta `python3 GenSMBIOS.py`.
3. Elige la opción **3 (Generate SMBIOS)**, escribe `MacBookPro16,2` y copia los valores (`Serial`, `Board Serial` / `MLB`, `SmUUID`).
4. Descarga [ProperTree](https://github.com/corpnewt/ProperTree) (`ProperTree.bat` en Windows o `python3 ProperTree.py` en Linux), abre `EFI/OC/config.plist` y entra en `PlatformInfo → Generic`:
   - `SystemSerialNumber`: sustituye `CAMBIAR_POR_TU_SERIAL` por tu **Serial**.
   - `MLB`: sustituye `CAMBIAR_POR_TU_MLB` por tu **Board Serial**.
   - `SystemUUID`: sustituye `CAMBIAR_POR_TU_UUID` por tu **SmUUID**.
   - `ROM`: sustituye `000000000000` por 6 bytes en hexadecimal (por ejemplo, la dirección MAC de tu tarjeta de red sin `:`).
5. Guarda `EFI/OC/config.plist` (**Ctrl + S**).

---

### Paso 3: Preparar el pendrive USB de arranque (Windows / Linux)

1. Usa un pendrive USB de al menos **16 GB** formateado en **FAT32** (tabla de particiones GPT).
2. Copia la carpeta `EFI/` completa a la **raíz** del pendrive (debe quedar `X:\EFI\` en Windows o `/media/<usuario>/<USB>/EFI/` en Linux).
3. Si aún no tienes el instalador de macOS en el USB, descarga [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) y usa su herramienta `Utilities/macrecovery/macrecovery.py` siguiendo la [guía oficial de Dortania para Windows/Linux](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) para generar la carpeta `com.apple.recovery.boot` junto a `EFI/` en la raíz del USB.

---

### Paso 4: Ajustes de BIOS (HP 887A) y primer arranque

1. Al encender el portátil, pulsa **F10** para entrar en la BIOS de HP y desactiva **Secure Boot** (en *Configuración del sistema / Seguridad*). Guarda y sal.
2. Enciende de nuevo el portátil y pulsa **F9** varias veces para abrir el **Menú de arranque (Boot Menu)**.
3. Selecciona tu **pendrive USB** para iniciar **OpenCore**.
4. Una vez que hayas instalado macOS y comprobado que todo arranca correctamente desde el USB, podrás copiar tu carpeta `EFI/` a la partición EFI interna del SSD.
