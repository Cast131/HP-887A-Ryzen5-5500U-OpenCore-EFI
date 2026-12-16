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

## Guía paso a paso (solo copia y pega el prompt)

No necesitas conocimientos avanzados de Hackintosh. Deja que **Antigravity** o **OpenCode** se encarguen de todo desde **Windows** o **Linux**:

1. Descarga este repositorio (**Code → Download ZIP** y descomprime, o usa `git clone https://github.com/Cast131/HP-887A-Ryzen5-5500U-OpenCore-EFI.git`).
2. Abre la carpeta `HP-887A-Ryzen5-5500U-OpenCore-EFI` en **Antigravity** o **OpenCode**.
3. Copia y pega este **prompt** completo en el chat:

```text
Estoy en Windows/Linux y tengo poca experiencia con Hackintosh. Encárgate de todo para preparar esta carpeta EFI (HP 15-ef2xxx / placa HP 887A, Ryzen 5 5500U, OpenCore 1.0.8, macOS Tahoe) en un pendrive USB lista para arrancar, sin tocar mi disco interno.

### Ejecuta estas tareas en orden
1. Detecta mi sistema operativo (Windows o Linux) y verifica si Python 3 está disponible (si falta, indícame cómo instalarlo rápido).
2. Descarga o usa GenSMBIOS para generar un SMBIOS único y válido para el modelo `MacBookPro16,2` (`SystemSerialNumber`, `MLB`, `SystemUUID` y un `ROM` de 6 bytes).
3. Edita únicamente `EFI/OC/config.plist` dentro de `PlatformInfo -> Generic` para reemplazar `CAMBIAR_POR_TU_SERIAL`, `CAMBIAR_POR_TU_MLB`, `CAMBIAR_POR_TU_UUID` y `ROM` (tipo `data`, 6 bytes), manteniendo intacto `SystemProductName` (`MacBookPro16,2`) y todo el resto de parches, SSDTs y kexts.
4. Valida con Python (`plistlib`) que `EFI/OC/config.plist` siga siendo un XML/plist válido sin errores de sintaxis.
5. Pregúntame qué unidad/ruta corresponde a mi pendrive USB (mínimo 16 GB) y encárgate de prepararlo:
   - Ayúdame a formatearlo en FAT32 (GPT) de forma segura confirmando antes la unidad exacta para no borrar otro disco.
   - Descarga la recuperación de macOS usando `macrecovery.py` de OpenCorePkg para crear `com.apple.recovery.boot` en la raíz del USB (si aún no está).
   - Copia la carpeta `EFI/` completa a la raíz del USB.
6. Al terminar, recuérdame los ajustes de BIOS en HP 887A: pulsar `F10` al encender para desactivar **Secure Boot** y luego `F9` para elegir el pendrive USB en el menú de arranque.

### Restricciones estrictas
- NUNCA modifiques, formatees ni borres particiones de mi disco interno (Windows/Linux).
- Pide mi confirmación explícita antes de formatear o escribir en cualquier unidad USB.
- NUNCA subas ni hagas `git push` de los nuevos identificadores SMBIOS a ningún repositorio público.
```

---

## Adaptar esta EFI a otro portátil o PC AMD (solo copia y pega el prompt)

¿Tienes otro modelo de portátil HP u otro equipo **AMD Ryzen** (distinto número de núcleos, otra tarjeta Wi-Fi/Bluetooth, otro códec de audio o distinto SSD)? Abre esta carpeta en **Antigravity** o **OpenCode** desde Windows o Linux y pega este prompt para que la IA detecte tu hardware y adapte la `EFI` por ti:

```text
Tengo otro equipo distinto al HP 15-ef2xxx (887A) y quiero adaptar esta carpeta EFI (OpenCore 1.0.8) a mi hardware actual desde Windows/Linux, sin tocar mi disco interno.

### Ejecuta estas tareas en orden
1. Inspecciona el hardware de mi equipo (en Windows usando PowerShell/WMI/Administrador de dispositivos o en Linux usando `lscpu`, `lspci -nn`, `lsusb` y `/proc/asound`) para identificar:
   - Modelo exacto de CPU y número de núcleos físicos (core count).
   - Gráfica integrada/dedicada (PCI ID).
   - Tarjeta Wi-Fi y Bluetooth (PCI/USB ID).
   - Códec de audio (PCI/HDA ID).
   - Modelo de SSD NVMe y controlador de touchpad (I2C/PS2/SMBus).
2. Adapta `EFI/OC/config.plist` y `EFI/OC/Kexts/` según mi hardware real:
   - **Parches AMD de Kernel (`Kernel -> Patch`):** ajusta los parches de conteo de núcleos si mi CPU no tiene 6 núcleos físicos, y verifica compatibilidad de gráficos (`NootedRed.kext` para Vega integrada o los kexts/boot-args necesarios).
   - **Red y Bluetooth:** mantén los kexts de Realtek RTL8822CE solo si coinciden con mi tarjeta; si uso Intel, Broadcom u otro chipset, sustitúyelos y actualiza `Kernel -> Add` en `config.plist`.
   - **Audio:** ajusta `SimpleHDA.kext` (`shdaid=`) o cambia a `AppleALC.kext` (`alcid=`) según mi códec real.
   - **Almacenamiento e Input:** conserva `PC711Probe.kext` únicamente si mi SSD es SK hynix PC711/BC711, y verifica `VoodooI2C` / `VoodooPS2Controller` / `USBMap.kext` (indicándome cómo remapear USB si es necesario).
3. Genera un SMBIOS único y válido acorde a mi equipo (por ejemplo `MacBookPro16,2` o el modelo recomendado), reemplaza los marcadores en `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` de 6 bytes) y valida la sintaxis de `EFI/OC/config.plist` con Python (`plistlib`).
4. Pregúntame qué unidad corresponde a mi pendrive USB (mínimo 16 GB, FAT32/GPT), descarga la recuperación de macOS con `macrecovery.py` si hace falta, copia la `EFI/` adaptada al USB y recuérdame desactivar **Secure Boot** en BIOS antes de arrancar desde el USB.

### Restricciones estrictas
- NUNCA modifiques, formatees ni borres particiones de mi disco interno (Windows/Linux).
- Pide mi confirmación explícita antes de formatear o escribir en cualquier unidad USB.
- NUNCA subas ni hagas `git push` de mis identificadores SMBIOS a ningún repositorio público.
```
