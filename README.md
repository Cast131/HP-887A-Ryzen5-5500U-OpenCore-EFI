# HP 15-ef2xxx (HP 887A) — Ryzen 5 5500U OpenCore EFI

Configuración de **OpenCore 1.0.8** para portátil **HP 15-ef2xxx** (placa base **HP 887A**, AMD Ryzen 5 5500U) ejecutando **macOS Tahoe (`25G342`)**.

> [!IMPORTANT]
> Este repositorio **no incluye** identificadores personales de SMBIOS. Antes de arrancar con esta EFI, debes generar tu propio SMBIOS (`MacBookPro16,2`) con **GenSMBIOS** y reemplazar los marcadores en `EFI/OC/config.plist`.

---

## Versiones principales

| Componente | Versión / Valor |
| --- | --- |
| **OpenCore** | `1.0.8` |
| **macOS** | macOS Tahoe (`25G342`) |
| **SMBIOS** | `MacBookPro16,2` |

---

## Especificaciones del hardware

| Componente | Detalle | Kexts / Configuración |
| --- | --- | --- |
| **Equipo / Placa** | HP Laptop 15-ef2xxx (`HP 887A`) | SSDTs ACPI en `EFI/OC/ACPI/` |
| **CPU** | AMD Ryzen 5 5500U (Lucienne / Renoir) | `AMDRyzenCPUPowerManagement.kext`, `SMCAMDProcessor.kext`, `ForgedInvariant.kext` |
| **Gráficos (iGPU)** | AMD Radeon Vega 7 | `NootedRed.kext` |
| **Audio** | Realtek ALC236 | `SimpleHDA.kext` (`shdaid=11` en `boot-args`) |
| **Wi-Fi / Bluetooth** | Realtek RTL8822CE (`0bda:b00c`) | `AirportRTW.kext`, `RealtekRTL8822C.kext`, `RealtekBluetoothFirmware.kext`, `BlueToolFixup.kext`, `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, `AMFIPass.kext` |
| **Almacenamiento NVMe** | SSD NVMe SK hynix BC711 / PC711 | `PC711Probe.kext`, `NVMeFix.kext` |
| **Batería / Brillo / Input** | EC, teclado, touchpad I2C, USB | `ECEnabler.kext`, `SMCBatteryManager.kext`, `BrightnessKeys.kext`, `VoodooPS2Controller.kext`, `VoodooI2C.kext`, `VoodooI2CHID.kext`, `USBMap.kext` |

---

## Estado de funcionamiento

### Qué funciona
- Aceleración gráfica completa con Metal (AMD Radeon Vega 7 vía `NootedRed.kext`).
- Control de brillo de pantalla y teclas de brillo.
- Salida de audio por altavoces internos y conector jack 3.5 mm (`SimpleHDA.kext`, `shdaid=11`).
- Wi-Fi y Bluetooth (`Realtek RTL8822CE`).
- Gestión de energía AMD, sensores y lectura de batería.
- Touchpad I2C, teclado PS/2 y puertos USB mapeados (`USBMap.kext`).

### Limitaciones conocidas
- **Micrófono digital interno:** está conectado al **AMD Audio Coprocessor (`pci1022,15e2`)**, el cual no cuenta con soporte nativo en macOS. Se recomienda utilizar un micrófono USB, auriculares con conector jack TRRS o auriculares Bluetooth.

---

## Instrucciones obligatorias antes de usar (SMBIOS)

Antes de copiar esta carpeta `EFI` a tu pendrive o disco interno, genera tus propios identificadores para `MacBookPro16,2`:

1. Descarga y ejecuta [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Selecciona la opción **Generate SMBIOS**, escribe `MacBookPro16,2` y copia los valores generados (`Serial`, `Board Serial` / `MLB`, `SmUUID`).
3. Abre `EFI/OC/config.plist` con **ProperTree** (u otro editor de plist) y ve a `PlatformInfo → Generic`.
4. Reemplaza los siguientes 4 campos anonimizados:
   - `SystemSerialNumber`: sustituye `CAMBIAR_POR_TU_SERIAL` por tu **Serial** generado.
   - `MLB`: sustituye `CAMBIAR_POR_TU_MLB` por tu **Board Serial** generado.
   - `SystemUUID`: sustituye `CAMBIAR_POR_TU_UUID` por tu **SmUUID** generado.
   - `ROM`: sustituye los bytes en cero (`000000000000`) por la dirección MAC de tu interfaz de red en formato hexadecimal (6 bytes) o por un valor de 6 bytes generado para `ROM`.
5. Guarda `EFI/OC/config.plist`, valida la sintaxis y realiza una prueba de arranque desde un pendrive USB antes de actualizar la EFI interna.

---

### Opción automatizada con Antigravity o OpenCode

Si prefieres que un agente de IA configure tu SMBIOS y valide el `config.plist` automáticamente:

1. Clona o descarga este repositorio en tu equipo:
   ```bash
   git clone https://github.com/Cast131/HP-887A-Ryzen5-5500U-OpenCore-EFI.git
   ```
2. Abre la carpeta `HP-887A-Ryzen5-5500U-OpenCore-EFI` en **Antigravity** o **OpenCode**.
3. Copia y pega este **prompt** en el chat:

```text
Necesito preparar esta carpeta EFI (HP 15-ef2xxx / placa HP 887A, Ryzen 5 5500U, OpenCore 1.0.8) para probarla en mi equipo sin tocar el disco interno.

### Tareas
1. Descarga o usa GenSMBIOS / macserial para generar un SMBIOS único y válido para el modelo `MacBookPro16,2` (`SystemSerialNumber`, `MLB`, `SystemUUID` y un `ROM` de 6 bytes).
2. Edita únicamente `EFI/OC/config.plist` dentro de `PlatformInfo -> Generic` para reemplazar `CAMBIAR_POR_TU_SERIAL`, `CAMBIAR_POR_TU_MLB`, `CAMBIAR_POR_TU_UUID` y `ROM` (tipo `data`, 6 bytes), manteniendo intacto `SystemProductName` (`MacBookPro16,2`) y todo el resto de parches, SSDTs y kexts.
3. Valida la sintaxis XML de `EFI/OC/config.plist` con `plutil -lint` (y `ocvalidate` si está disponible).
4. Muéstrame los pasos para copiar la carpeta `EFI/` a un pendrive USB en FAT32 para hacer la primera prueba de arranque de forma segura.

### Restricciones
- No modifiques ni montes la partición EFI del disco interno sin mi confirmación explícita.
- No subas ni hagas `git push` de los nuevos identificadores SMBIOS a ningún repositorio público.
```
