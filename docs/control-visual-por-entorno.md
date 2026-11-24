# Control visual por entorno

Esta guía selecciona el proyecto según el dispositivo que se quiere operar. No se
instalan los dos en el mismo sistema: son piezas para plataformas distintas.

| Entorno objetivo | Proyecto | Selección |
|---|---|---|
| PC macOS o Windows | [UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) | Usar la aplicación de escritorio; instalar desde Releases y configurar el proveedor/modelo UI-TARS. En macOS habilitar Accesibilidad y Grabación de pantalla. La guía recomienda una sola pantalla. |
| Teléfono Android | [AgentCPM-GUI](https://github.com/OpenBMB/AgentCPM-GUI) | Usar el modelo para interpretar capturas y producir acciones/coordenadas. Ejecutar la inferencia en un equipo con Python y aceleración adecuada, y conectarlo a Android mediante una capa ejecutora compatible (por ejemplo, ADB). El repositorio no es una app Android instalable ni incluye un instalador completo del teléfono. |

## Selección en UCN

El entorno actual de UCN puede consultarse con:

```bash
source scripts/ucn-platform.sh
printf 'Entorno UCN: %s\n' "$UCN_PLATFORM"
```

Usa `UI-TARS Desktop` cuando el objetivo sea controlar la computadora macOS o
Windows. Usa `AgentCPM-GUI` cuando el objetivo sea controlar una interfaz Android.
Termux por sí solo no convierte AgentCPM-GUI en una app de control: hace falta
ejecutar el modelo en un entorno compatible y configurar el puente que envía las
acciones al dispositivo. Para iOS esta selección no ofrece un proyecto recomendado.

## Instalación

### Escritorio: UI-TARS Desktop

1. Descarga el instalador correspondiente a macOS o Windows desde
   [Releases](https://github.com/bytedance/UI-TARS-desktop/releases).
2. Instala y abre la aplicación.
3. Configura el modelo/proveedor siguiendo la
   [guía rápida oficial](https://github.com/bytedance/UI-TARS-desktop/blob/main/docs/quick-start.md).
4. En macOS concede los permisos de Accesibilidad y Grabación de pantalla.

La modalidad de operador remoto documentada anteriormente fue discontinuada; se
debe configurar un proveedor/modelo propio. La guía también advierte que usar más
de un monitor puede causar fallos.

### Android: AgentCPM-GUI

El repositorio documenta la instalación del entorno de inferencia y la descarga
del modelo:

```bash
git clone https://github.com/OpenBMB/AgentCPM-GUI.git
cd AgentCPM-GUI
conda create -n gui_agent python=3.11
conda activate gui_agent
pip install -r requirements.txt
```

Después descarga el modelo desde el enlace de Hugging Face indicado en el README
y sigue el ejemplo oficial de inferencia. El modelo devuelve puntos normalizados
de 0 a 1000; una capa ejecutora debe convertirlos a píxeles y enviar el toque o
deslizamiento al teléfono. La guía del proyecto no ofrece un paquete instalable
ni automatiza por sí sola toda esa conexión con Android.

## Fuentes del proyecto

- [UI-TARS Desktop: instalación y configuración](https://github.com/bytedance/UI-TARS-desktop/blob/main/docs/quick-start.md)
- [AgentCPM-GUI: instalación, inferencia y formato de acciones](https://github.com/OpenBMB/AgentCPM-GUI)
