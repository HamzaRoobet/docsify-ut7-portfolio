# A241 - Instalación de sistemas operativos y software

**Alumno:** Hamza Lagtiy Benabd · **Módulo:** Sistemas Informáticos (SIS) · **Unidad:** UT2

> [!NOTE]
> Actividad individual. Todo se hizo dentro de máquinas virtuales de Oracle VirtualBox 7.2 (`SI-UT2-Linux` y `SI-UT2-Windows`), nunca sobre el disco del equipo anfitrión.

## Estado de la actividad

| Tarea | Estado |
|---|---|
| 1.1 Instalar GNU/Linux (Lubuntu 24.04) | Hecha |
| 1.2 Actualizar el sistema | Hecha |
| 1.3 Caso práctico EndeavourOS | Hecha (explicación) |
| 2.1 Instalar Windows (11 Pro) | Instalación realizada y documentada hasta la configuración inicial |
| 2.2 Recurso de red (FTP del profesor) | No realizada en mi equipo personal (respuesta teórica incluida) |
| 3 Controladores | Explicación escrita; sin capturas (no realizable en mi equipo personal) |
| 4 Instalación de apps en GNU/Linux | Hecha (parcial, ver notas) |
| 5 winget en Windows | No realizada en mi equipo personal (comandos recogidos) |

---

## Tarea 1. Instalar GNU/Linux y actualizar

### 1.1 Crear e instalar `SI-UT2-Linux`

Configuración de la máquina virtual, según el enunciado:

| Parámetro | Valor |
|---|---|
| Nombre | `SI-UT2-Linux` |
| Tipo / versión | Linux / Ubuntu (64-bit) |
| Disco duro | 45 GB, asignado dinámicamente (VDI) |
| Memoria RAM | 2500 MB |
| Memoria de vídeo | 128 MB |
| Audio | Deshabilitado |
| Red | NAT, dirección MAC nueva generada automáticamente |
| Controlador gráfico | VBoxSVGA |

Se creó con la línea de comandos de VirtualBox y se comprobó con `VBoxManage showvminfo`:

```powershell
VBoxManage createvm --name SI-UT2-Linux --ostype Ubuntu_64 --register
VBoxManage modifyvm SI-UT2-Linux --memory 2500 --vram 128 --cpus 2 --graphicscontroller vboxvga --audio-enabled off --mac-address1 auto --nic1 nat
VBoxManage createmedium disk --filename "$HOME\VirtualBox VMs\SI-UT2-Linux\SI-UT2-Linux.vdi" --size 46080 --variant Standard
```

![Configuración de la máquina virtual SI-UT2-Linux](img/a241-L00-config-vm-linux.png)

> [!NOTE]
> Con el controlador gráfico por defecto (VMSVGA) Lubuntu se quedaba colgado al arrancar, con errores de `vmwgfx`. Cambiarlo a VBoxSVGA lo solucionó.

**Instalación.** Se usó la ISO de Lubuntu 24.04 LTS. Pasos seguidos en el instalador:

1. Inicio del instalador (*Install Lubuntu*).
2. Ubicación Europe/Madrid y teclado English (US).
3. Modo de instalación **mínima** (*Minimal Installation*).
4. Particionado **Borrar disco** (*Erase disk*) sobre el disco virtual de 45 GB.
5. Usuario `admin`, contraseña `admin`, equipo `si-ut2-linux`.
6. Resumen y botón *Install*. No se activó ninguna actualización durante la instalación.

![Inicio del instalador de Lubuntu](img/a241-L01-instalador-inicio.png)

![Selección de instalación mínima](img/a241-L05-instalacion-minima.png)

![Particionado: borrar disco](img/a241-L06-particionado.png)

![Datos de usuario](img/a241-L07-usuario.png)

![Resumen antes de instalar](img/a241-L08-resumen.png)

![Instalación en curso](img/a241-L09-instalando.png)

![Instalación completada](img/a241-L10-instalacion-completada.png)

Tras expulsar la ISO y reiniciar, el sistema arranca en la pantalla de inicio de sesión y llega al escritorio:

![Pantalla de inicio de sesión](img/a241-L11-pantalla-login.png)

![Escritorio de Lubuntu](img/a241-L12-escritorio.png)

### 1.2 Actualizar Lubuntu

Primero se actualiza la lista de paquetes y después se actualizan las aplicaciones. Como pide el enunciado, la actualización se detuvo con `Ctrl + C` tras capturar el proceso.

```bash
sudo -i
apt update
apt upgrade
```

`apt update` descarga la información de los repositorios e indica que hay 641 paquetes actualizables:

![apt update](img/a241-L14-apt-update.png)

`apt upgrade` pide confirmación y empieza a descargar los paquetes:

![apt upgrade: confirmación](img/a241-L15-apt-upgrade-pregunta.png)

![apt upgrade: descargando](img/a241-L16-apt-upgrade-descargando.png)

Se detiene el proceso con `Ctrl + C` (se ve el `^C` en la terminal):

![apt upgrade detenido con Ctrl+C](img/a241-L17-apt-upgrade-ctrl-c.png)

Para llevar el sistema a su última versión, una vez instalados los paquetes pendientes se usaría:

```bash
apt full-upgrade
```

### 1.3 Caso práctico EndeavourOS

EndeavourOS está basada en Arch Linux, así que usa el gestor de paquetes `pacman`. Para actualizar el sistema en modo texto se sincronizan las bases de datos de los repositorios y se actualizan todos los paquetes en una sola orden:

```bash
sudo pacman -Syu
```

- `-S` sincroniza (instala o actualiza desde los repositorios).
- `-y` descarga la lista actualizada de paquetes.
- `-u` actualiza todos los paquetes instalados.

> [!WARNING]
> En Arch no se debe hacer `pacman -Sy` solo (actualizar la lista sin actualizar los paquetes), porque puede dejar el sistema en un estado inconsistente. Siempre `-Syu` junto.

---

## Tarea 2. Instalar Windows

### 2.1 Instalación de Windows 11 Pro en `SI-UT2-Windows`

La máquina se creó con disco dinámico de 75 GB, 2500 MB de RAM, 128 MB de vídeo, audio deshabilitado y MAC nueva. La ISO de Tiny10 no llegó a arrancar en esta máquina virtual (pantalla negra en modo BIOS y fallo de arranque en modo EFI), así que se usó la opción que admite la actividad: **Windows 11 Pro**, con la ISO oficial de Microsoft (`Windows11_Client_x64_es-es_26300_9457.iso`, SHA-256 `98287037…4F9A`, que coincide con el publicado por Microsoft para español 64 bits).

> **Nota:** Windows 11 exige 4 GB de RAM para su instalador. Para instalar se subió la RAM a 4096 MB y debe volver a 2500 MB al terminar, como pide la actividad.

| Paso | Captura |
|---|---|
| Idioma | ![Idioma](img/a241-W01-idioma.png) |
| Teclado | ![Teclado](img/a241-W02-teclado.png) |
| Opción de instalación (disco virtual vacío) | ![Opción](img/a241-W03-opcion.png) |
| Edición Windows 11 Pro | ![Edición](img/a241-W04-edicion.png) |
| Selección de disco (75 GB sin asignar) | ![Disco](img/a241-W05-disco.png) |
| Listo para instalar | ![Listo](img/a241-W06-listo.png) |
| Instalación en curso | ![Progreso](img/a241-W07-progreso.png) |
| Configuración inicial (OOBE) | ![OOBE](img/a241-W08-oobe.png) |

> [!WARNING]
> **No se pudo completar en mi equipo personal.** La instalación terminó y llegó a la configuración inicial de Windows, pero la máquina virtual dejó de aceptar entrada de teclado en la pantalla de inicio de sesión (ni escribiendo desde el teclado ni desde VirtualBox), por lo que no se pudo crear el usuario ni llegar al escritorio. Por eso no hay capturas del escritorio de Windows ni de las Tareas 3 y 5 ejecutadas en Windows.

### 2.2 Recurso de red (FTP del profesor)

No se pudo realizar en mi equipo personal: el servidor FTP del profesor no es accesible desde mi red, por lo que no se pudo añadir el recurso en el equipo anfitrión ni comprobarlo desde la máquina virtual.

**Respuesta teórica:** sí se puede añadir también desde dentro de la máquina virtual, siempre que el sistema invitado tenga conexión de red hasta el servidor FTP. Con la red en modo NAT (la usada aquí) la máquina virtual sale a Internet a través del anfitrión y puede conectar a servidores accesibles desde él; en modo puente tendría su propia IP en la red local. La diferencia es que el recurso añadido en el anfitrión no aparece automáticamente en el invitado: hay que añadirlo en cada sistema.

---

## Tarea 3. Controladores

Escenario: tras una actualización automática de Windows falla la conexión a Internet y se sospecha de los controladores de la tarjeta de red.

**Identificar el hardware (placa MSI PRO B850-S EVO).** Se puede comprobar desde Windows con:

- `msinfo32` (Información del sistema): campos *Fabricante de la placa base* y *Producto de la placa base*.
- La orden `Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product` en PowerShell.
- Utilidades de terceros como CPU-Z (pestaña *Mainboard*).

**Desinstalar el controlador de red.** En el *Administrador de dispositivos* → *Adaptadores de red* → clic derecho sobre la tarjeta → *Desinstalar dispositivo*, marcando *Intentar quitar el controlador de este dispositivo*.

**Actualizar el controlador paso a paso.**

1. Reiniciar el equipo para que Windows reinstale un controlador genérico, o descargar el oficial desde otro equipo.
2. Entrar en la web de MSI, buscar el modelo de la placa (PRO B850-S EVO) y descargar el controlador LAN desde su apartado de soporte.
3. Instalarlo y reiniciar.
4. Comprobar en el *Administrador de dispositivos* que el adaptador no tiene advertencias y que hay conexión a Internet.

> [!WARNING]
> No se pudo ejecutar en mi equipo personal: el procedimiento se explica, pero no hay capturas porque la máquina virtual de Windows no llegó al escritorio. Además, una máquina virtual muestra hardware virtual y no la placa real.

---

## Tarea 4. Instalación de aplicaciones en GNU/Linux por línea de comandos

Se trabajó en `SI-UT2-Linux` con una terminal de administrador (`sudo -i`), tras actualizar la lista de paquetes con `apt update`.

### Kazam y FileZilla con `apt`

```bash
apt install -y kazam filezilla
```

![Instalación de Kazam y FileZilla con apt](img/a241-L18-apt-install-kazam-filezilla.png)

### OBS Studio con Flatpak

Primero se instala Flatpak y se añade el repositorio Flathub:

```bash
apt install -y flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

![Instalación de Flatpak y alta de Flathub](img/a241-L19-flatpak-instalado.png)

Después se instala OBS Studio desde Flathub:

```bash
flatpak install -y flathub com.obsproject.Studio
```

![Instalación de OBS Studio con Flatpak](img/a241-L20-flatpak-obs.png)

### Comprobación

```bash
lsb_release -d
dpkg -l kazam filezilla
flatpak list --app
```

![Comprobación de las aplicaciones instaladas](img/a241-L21-verificacion-apps.png)

> [!NOTE]
> No se instalaron Weather Monitor, Visual Studio Code ni Spotify. El enunciado permite elegir ("y/o"), así que se hicieron Kazam, FileZilla y OBS.

---

## Tarea 5. Línea de comandos en Windows: winget

> [!WARNING]
> **No se pudo realizar en mi equipo personal**, porque `winget` solo existe en Windows y la máquina virtual no llegó al escritorio. Se recogen los comandos del enunciado, que no se han ejecutado:

```powershell
# Nivel básico
winget search vlc
winget search 7zip
winget search notepad++
winget install <ID de 7-Zip>
winget show <ID de VLC>

# Nivel intermedio
winget upgrade
winget upgrade <ID de Notepad++>
winget uninstall <ID de 7-Zip>
winget export -o apps.json
winget import apps.json

# Nivel avanzado
winget show <ID de Node.js> --versions
winget install <ID de Node.js> --version <versión>
winget install <ID de Google Chrome> --silent --accept-package-agreements --accept-source-agreements
winget source list
```
