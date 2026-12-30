# open-my-nac

**Solo necesitas una placa ESP32-S3 de 10€ para liberar tu NAC.**

<img src="assets/ESP32.gif" alt="Placa ESP32-S3 conectada al puerto USB del coche" width="480">

El **NAC** (*Navigation Audio Connectée*) es la unidad de infoentretenimiento
integrada en muchos vehículos Peugeot / Citroën / DS / Fiat: navegación, CarPlay/Android Auto
cableado, punto de acceso Wi-Fi y servicios conectados, todo ejecutándose en un bloqueado
Linux (i.MX6). Esa unidad sigue ejecutando el BSP Linux 3.10 de cuando nació
alrededor de 2014 - compilaciones nunca actualizadas desde las primeras unidades NAC (Wave 1)
en 2015, abarcando al menos dos series de kernel (3.10.53-rt56 y 3.10.17-rt12,
véase [Cómo funciona el exploit](#cómo-funciona-el-exploit)). La corrección de usb-serial de upstream
que cerró este fallo en 2014 (d979e9f9ecab) nunca llegó a ninguno de ellos, así que
el fallo sigue vivo en todas partes. Este proyecto convierte un
barato ESP32-S3 en un dispositivo USB que lo explota, obtiene **acceso root**, instala un
servidor SSH y te da una terminal de navegador en tu propia unidad de cabecera del coche. Sin soldadura, 
sin Raspberry Pi, sin línea de comandos para el caso feliz, pero lee 
**[Lee esto primero](#-lee-esto-primero-responsabilidad--seguridad)**
antes de conectar nada.

---

## Qué necesitas

| elemento | notas |
|---|---|
| una placa de desarrollo **ESP32-S3** con **flash de 16 MB**, ~8-15 € | debe ser **S3** (no un ESP32 simple, no C3/C6). Recomendado: **DevKitC-1 N16R8** o cualquier NodeMCU/AlienWire S3 con 16 MB - las imágenes `prebuilt/` están particionadas para ello (dos espacios OTA de ~7.9 MB llegando a 15.5 MB). Las placas con menos flash pueden funcionar pero necesitan una compilación desde fuente con un `partitions.csv` ajustado. |
| un **cable de datos USB** | micro-USB o USB-C según la placa. Un cable solo de carga es la causa #1 de "no funciona". |
| una PC (Windows/Mac/Linux) | para flashear la placa, una sola vez, siempre. |

Las futuras actualizaciones de firmware se realizan por Wi-Fi (OTA). Sin cable nunca más.

---

## Paso 1 - Instala Python (2 minutos)

1. Ve a **https://www.python.org/downloads/** y haz clic en *Download Python*.
2. Ejecuta el instalador. En la PRIMERA pantalla marca ✅ **"Add python.exe to PATH"**,
   luego *Install Now*.
3. Verifica: presiona la tecla Windows, escribe `cmd`, Enter, luego:

       python --version

   Deberías ver `Python 3.x.y`. Si no, vuelve a ejecutar el instalador y marca esa casilla.

## Paso 2 - Instala el flasher (30 segundos)

    python -m pip install esptool

## Paso 3 - Encuentra tu puerto COM

Conecta la placa, luego haz clic derecho en Inicio, abre **Administrador de dispositivos**, 
expande **Puertos (COM y LTP)** y busca por ejemplo *Silicon Labs CP210x (COM5)* o
*USB-JTAG/Serial (COM3)*. Lo llamaremos `COM5` abajo. ¿Nada listado? Intenta otro 
cable (¡de datos!), luego busca un controlador para "CP210x" o "CH340".

## Paso 4 - Modo de descarga (solo si es necesario)

Muchas placas S3 lo saltan, así que intenta el Paso 5 primero. Si esptool dice "Connecting…"
y falla: **mantén presionado BOOT, presiona RESET, suelta BOOT**. Eso es todo.

## Paso 5 - Flashea (un solo copy-paste)

Descomprime / clona `open-my-nac`, entra en el directorio, luego:

    python -m esptool --chip esp32s3 -p COM3 -b 460800 --before default_reset --after watchdog_reset write_flash 0x0 prebuilt/bootloader.bin 0x8000 prebuilt/partition-table.bin 0xf000 prebuilt/ota_data_initial.bin 0x20000 prebuilt/open-my-nac.bin

Éxito = cuatro líneas `Hash of data verified.` y un reinicio.
(`--after watchdog_reset` importa en placas flasheadas sobre USB nativo: el reinicio RTS clásico
es una no-op allí, así que la placa se quedaría en su ROM.)

## Paso 6 - Libera el NAC

1. Conecta el ESP32-S3 flasheado en un **puerto USB del coche** (se alimenta de él;
   después de ~10 s aparece la red Wi-Fi).
2. En la configuración de Internet/Wi-Fi de el carro selecciona la red OPEN-MY-NAC y te conectas, asi:
   Red **`OPEN-MY-NAC`**, contraseña **`openmynac`**.
3. Eso es todo. La placa detecta que el NAC se ha unido y ejecuta
   toda la instalación por sí sola: fuego, carga, configuración sshd, reinicio. 
   
   El LED de estado cuenta la historia, (parpadeo naranja = instalando, verde sólido = hecho).

   Para conocer el progreso de la instalacion desde un PC, debes conectar un dispositivo
   (computador) al wifi del Nac Red **`OPEN-MY-NAC`**, contraseña **`openmynac`**.
   una vez ya conectado al wifi, abres un navegador y te diriges a la siguiente direccion ip
   **http://192.168.4.1** ademas desde cualquier dispositivoconectado a esta red es posible
   ver el progreso en vivo, al final de la instalacion vas ver una pantalla tipo terminal de comandos:
   - (pantalla negra, texto verde, root).

   La tarjeta programada funciona en Wave 2, Wave 3 y Wave 4 sin configuración
   (sirve 3.10.17 primero - inerte en unidades 3.10.53 - luego reintenta 3.10.53
   en el mismo contacto); AIO Wave 2 y Wave 1 vienen con preajustes dedicados con
   sus direcciones de asistente. Después de instalar, la página de estado también muestra
   la versión del kernel del NAC.

Futuras actualizaciones: **⬆ UPDATE FW** en la misma página. Sin cable, nunca más.

---

## Cómo funciona el exploit - Esto es algo mas tecnico

El NAC expone un puerto USB host. El ESP32-S3 se enumera allí como un adaptador serie
PL2303 falso (`067b:2303`) cuyo **descriptor de configuración** está diseñado: declara
más puntos finales de los que el controlador puede rastrear. Cuando el controlador `usbserial`
del proveedor prueba el dispositivo, sus arrays de punteros de puntos finales por tipo se desbordan
en la pila lo suficiente para sobrescribir registros guardados - la última ranura escrita
aterriza en el **LR** guardado, así que cuando probe retorna, la ejecución salta a un pequeño bloque de
código ARM incrustado en ese mismo descriptor. El bloque llama a `call_usermodehelper`
y root ejecuta el payload: firewall abierto y un escucha de shell en el puerto **31337**.
La tarjeta luego transmite el kit SSH a ese shell sobre Wi-Fi.

El marco de pila del controlador difiere ligeramente por compilación de kernel, así que hay dos
geometrías efectivas ("combos"). La tarjeta sirve 3.10.17 primero en cada
contacto: las unidades Wave 2 se activan de inmediato, y en las unidades 3.10.53
ese blob es inerte, así que la instalación reintenta 3.10.53 segundos después en el mismo
contacto - una tarjeta cubre ambas familias automáticamente:

| Generación NAC | kernel (`uname -r`) | tabla que desborda | LR guardado en | puntos finales transmitidos (`eps`) | call_usermodehelper |
|---|---|---|---|---|---|
| NAC Wave 3, NAC Wave 4 | `3.10.53-rt56…` | bulk-IN @ sp+104 | ranura 25 | 26 × bulk-IN | `0x8003e7c0` |
| NAC AIO Wave 2 | `3.10.53-rt56…` | bulk-IN @ sp+104 | ranura 25 | 26 × bulk-IN | `0x4003e7a0` |
| NAC Wave 2, NAC AIO Wave 1 | `3.10.17-rt12…` | interrupt-IN @ sp+136 | ranura 17 | 18 × int-IN | `0x40037f64` |
| NAC Wave 1 | `3.10.17-rt12… (ps-111011)` | interrupt-IN @ sp+148 | ranura 18 | 19 × int-IN | `0x40041114` |

La última columna es la dirección de `call_usermodehelper` que cada unidad necesita - depende de
la compilación del kernel (base de carga + offset de símbolo), por eso el AIO Wave 2 (carga en
0x40008000) difiere de las otras unidades 3.10.53. Los valores predeterminados del firmware son
`0x40037f64` para el combo 3.10.17 (el kernel Wave 2) y `0x8003e7c0` para el
combo 3.10.53 (Wave 3/4); otras compilaciones necesitan su valor medido.

Wave 2, Wave 3 y Wave 4 son automáticos con la tarjeta predeterminada: los dos valores predeterminados
integrados las cubren y el ciclo 3.10.17 fijo primero no necesita configuración. AIO Wave 2
y Wave 1 difieren solo en una constante - flashea su preajuste (`open-my-nac-aio2.bin`,
`open-my-nac-wave1.bin`), o establece las constantes una vez en cualquier tarjeta con `family`,
`helper` y `eps`. El NAC AIO Wave 1 comparte la geometría y el asistente del NAC Wave 2.

La geometría NAC Wave 1 es derivada, aún no probada en el campo; el
preajuste `open-my-nac-wave1.bin` la envía (int-IN/19, helper `0x40041114`).

La tarjeta sirve 3_10_17 primero: int-IN/18 es inerte en unidades 3.10.53, así que el
ciclo reintenta 3_10_53 en el mismo contacto. Servir 3_10_53 primero
(`family 3_10_53`) es la dirección peligrosa: en una unidad Wave 2 puede atascar
el USB del NAC hasta que se reinicie el NAC.

Una peculiaridad operacional: el desbordamiento atascar el hilo hub del host después, así que
hay **un solo disparo de exploit por arranque del NAC**. Si quieres disparar el exploit de nuevo
debes ciclar la alimentación del NAC (con la tarjeta conectada): cada arranque da un disparo.

---

## Después de instalar: cómo acceder a tu NAC

Una vez terminada la instalacion puedes desde un computador conectado a la red de openmynac
abrir 2 consolas de ejecucion de comandos SSH linux mismo tiempo:

- **La interfaz web**: mantente conectado al Wi-Fi del ESP32 y abre
  **http://192.168.4.1** - terminal en el navegador, root, nada que instalar o realiza.

- Consola 1: **SSH real**: conecta tu PC al Wi-Fi del ESP32 también y ejecuta
  `ssh root@<la IP que obtuvo el NAC>` (la página de estado de la tarjeta la muestra); o salta
  el ESP32 completamente uniendo el NAC a **tu propio Wi-Fi** (tu hogar o
  punto de acceso del router) desde la configuración de la unidad de cabecera - luego se sienta en tu
  red local y cualquier cosa en esa red puede alcanzarlo.

- Consola 2: La utilizaras para montar una carpeta en el Nac pero estos pasos se mencionan en el
  repositorio de Nac Unchained, los cuales se usan para ejecutar los comandos de instalacion de las
  aplicaciones.

Una advertencia: el módulo Wi-Fi integrado del NAC es muy pobre (antiguo, bajo poder,
solo 2.4 GHz). Si tu punto de acceso está lejos o detrás de paredes gruesas, espera un
enlace débil e inestable - el ESP32 sentado en el puerto USB justo al lado de la unidad
de cabecera suele ser la mejor conexión de las dos.

---

## Qué es posible después de obtener acceso root

Más allá del diagnóstico, root desbloquea mejoras bien conocidas en la comunidad NAC:

- **CarPlay y/o Android Auto pantalla completa** en vehículos cuya interfaz de fábrica lo recorta:
	- [Trabajo de Omelnyk55](https://github.com/Omelnyk55/nac_unchained) (incluyendo CarPlay inalámbrico nativo / Android Auto)
	- [Trabajo de Justin (DS Taiwan)](https://github.com/afu1986/NAC-Carplay-AndroidAuto-fullscreen)
	- [Trabajo de smeukinou](https://github.com/smeukinou/AugmentedNacWave4)
- **HMI completamente nuevo**:
	- [RWL-Dittrich](https://github.com/RWL-Dittrich/nachmi)
- **Línea de coche personalizada**: los propios gráficos del vehículo, personalizados. No solo la animación de inicio
  sino también el coche mostrado en los menús, la pantalla de cámara de marcha atrás / vista trasera
  y líneas de guía, y así sucesivamente.

Estos deliberadamente NO están cubiertos por este proyecto: significan parches
aplicados a aplicaciones propietarias dentro del NAC, y el contenido propietario se mantiene fuera del alcance aquí.
Para ir más lejos, vale la pena verificar [f-io/LIVI](https://github.com/f-io/LIVI),
una pila de unidad de cabecera CarPlay / Android Auto de código abierto que reemplaza
completamente el software de infoentretenimiento de fábrica en su lugar de parchearlo.

---

## Actualizaciones de firmware, recuperación y reversión de root

Los mods de la comunidad a menudo apuntan a **una compilación de firmware específica**, y un parche aplicado a la incorrecta
puede dejar la unidad de cabecera comportándose mal - no hay camino de degradación, así que verifica qué actualización
ejecuta tu NAC antes de instalar cualquier cosa.

[**psa-nac-firmware-reverse-engineering**](https://github.com/ludwig-v/psa-nac-firmware-reverse-engineering)
indexa cada paquete oficial de PSA (Wave 1-4, AIO, NAC chino / RCC): ID de actualización, enlace de descarga,
validez del certificado de firma y veredicto de firma. Elige una línea marcada ✅ - la unidad de cabecera
rechaza un paquete cuyo certificado ha expirado.

**Revertir root** se hace con una actualización de firmware: elige el paquete oficial que coincida con la
referencia de hardware de tu unidad de esa lista, instálalo, y el NAC vuelve al stock.

## ⚠️ Lee esto primero (responsabilidad y seguridad)

- **Tu vehículo, tu responsabilidad.** Herramienta de aficionado no oficial, no
  afiliada con Stellantis, Peugeot, Citroën, o AUMOVIO (el nuevo nombre de
  la división de infoentretenimiento automotriz de Continental). Reinicia el NAC y **añade software**
  (no reescribe las aplicaciones de Continental); úsalo para **solucionar problemas de instalación en tu
  propio dispositivo**. Sin garantía de ningún tipo, solo código fuente y buenas intenciones.
- **No toques el bootloader o el kernel.** Están firmados criptográficamente:
  flashear uno modificado puede dejarte con un NAC medio-bloqueado que se niega a iniciar. El rootfs
  NO está firmado, y eso es precisamente lo que modifica este kit (ssh.service, configs, herramientas).
  Mantenlo así.
- **NAND envejecida: limita escrituras.** La mayoría de los NACs almacenan su rootfs en NAND flash simple
  que ya se está muriendo de vejez en la flota (solo el más nuevo "NAC Wave 4" se movió
  a eMMC para el rootfs y los mapas). El desgaste del flash es el principal asesino: ejecuta
  la instalación una vez, mantén los registros fuera del flash donde puedas (monta superposiciones, redirige
  archivos de registro ruidosos), y nunca uses un NAC rooteado como un sumidero de datos.
- **No distribuyas binarios propietarios.** Todo lo enviado aquí es
  código abierto (módulos de kernel, OpenSSH, busybox) o escrito para este proyecto.
  Lo que encuentres DENTRO del NAC pertenece a sus autores: mantén los volcados de firmware,
  las aplicaciones y las configuraciones privadas, no las publiques en línea.
- **Después de instalar tu NAC es una caja Linux abierta.** Sirve SSH en **:22 sin
  contraseña**. Cualquiera que pueda alcanzar esa red obtiene un shell root. Deberías
  saber cómo administrar y asegurar un sistema Linux: establece una contraseña root o cambia a
  solo clave (`PermitRootLogin prohibit-password` + `ssh-copy-id`), mantén el
  firewall sensato, actualiza OpenSSH de vez en cuando. Si eso te asustó, haz esos
  cinco minutos de aprendizaje parte del proyecto.

---

## Compilar desde fuente (opcional)

ESP-IDF ≥ 5.x (`idf.py set-target esp32s3 && idf.py build`); los componentes vienen
de `main/idf_component.yml`. Ejecuta `python tools/patch_tusb.py` una vez después de cualquier
actualización de managed_components: hace que los callbacks de control de tinyusb sean débiles para que
los propios descriptores del gadget ganen. `sdkconfig.defaults` lleva los esenciales:
16 MB de flash, tabla de particiones dual-OTA, pila de tarea system-event 4096.

### Compilaciones de preajustes de flota

`prebuilt/` envía tres app bins - el mismo firmware con diferentes
valores predeterminados en tiempo de compilación para una tarjeta nueva (NVS vacía). Una vez que una tarjeta se configura
el NVS gana y refashear no lo borra: borra la partición nvs para volver a
el preajuste. Los tres sirven 3_10_17 primero (el primer sondeo seguro en cada
generación).

| bin | etiqueta fw | por defecto para |
|---|---|---|
| `open-my-nac.bin` | `1.6.0` | Wave 2 + Wave 3/4 automático: helpers `0x40037f64` / `0x8003e7c0` |
| `open-my-nac-aio2.bin` | `1.6.0-aio2` | AIO Wave 2: helper `0x4003e7a0` |
| `open-my-nac-wave1.bin` | `1.6.0-w1` | Wave 1 ps-111011: int-IN/19, helper `0x40041114` |

La etiqueta fw se muestra en la interfaz web. Reconstruye un preajuste estableciendo `NAC_PRESET`
(0..2) en el entorno antes de `idf.py build`; `tools/build_presets.cmd`
construye los tres en `out\presets\`.

## Golpes rápidos de solución de problemas

| síntoma | solución |
|---|---|
| `python is not recognized` | reinstala Python, marca "Add python.exe to PATH" |
| esptool atascado en "Connecting…" | modo de descarga (Paso 4), cable/puerto diferente |
| la placa parece muerta después del flash | se quedó en ROM: vuelve a flashear con `--after watchdog_reset` |
| sin red `OPEN-MY-NAC` | da a la placa 10 s; comprueba que el puerto USB la alimenta |
| la instalación nunca comienza | el NAC debe unirse al AP primero (Paso 6.2), un disparo por arranque del NAC: reinicia el coche y vuelve a conectar |
| la terminal no muestra nada | presiona ENTER una vez, el prompt del shell te espera |
| la unidad de cabecera se comporta mal después de un mod | reinstala tu compilación oficial: [Actualizaciones de firmware, recuperación y reversión de root](#actualizaciones-de-firmware-recuperación-y-reversión-de-root) |

## Créditos y licencia

- Idea original y primera redacción de exploit, dirigida a la serie 3.10.53-rt56:
  **jcmfernandes**,
  [psa-nac-usbserial-overflow](https://github.com/jcmfernandes/psa-nac-usbserial-overflow).
  Este repo es el seguimiento todo en uno de ESP32-S3 + Wi-Fi de ese trabajo.
- Proyecto completo **asistido por IA**: código, depuración y documentos.
- Licencia: **GPL-2.0-only**, ver [LICENSE](LICENSE). Los binarios en `prebuilt/` se
  distribuyen bajo los mismos términos; nada aquí reclama ningún derecho sobre el
  propio firmware del NAC.
