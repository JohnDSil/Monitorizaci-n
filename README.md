# 🐧 Monitorización de Sistemas y Redes en Linux

<p align="center">
  <img src="https://img.shields.io/badge/SO-GNU%2FLinux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Shell-Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Curso-2º%20ASIR-007ACC?style=for-the-badge" alt="ASIR" />
  <img src="https://img.shields.io/badge/Módulo-Optativa-orange?style=for-the-badge" alt="Optativa" />
  <img src="https://img.shields.io/badge/Licencia-GPLv3-blue.svg?style=for-the-badge" alt="Licencia GPL-3.0" />
</p>

---

## 📌 Descripción del Proyecto

Repositorio de documentación técnica y prácticas sobre **monitorización de recursos, rendimiento del sistema y análisis del tráfico de red en GNU/Linux**, correspondiente al ciclo formativo de **Administración de Sistemas Informáticos en Red (ASIR)**.

Aquí se recopilan los comandos, utilidades y procedimientos clave para diagnosticar el estado del hardware, procesos en ejecución, memoria, almacenamiento y actividad de red mediante capturas reales y guías paso a paso.

---

## 📑 Índice de Contenidos

| Unidad | Documento | Temas y Herramientas | Acceso directo |
| :---: | :--- | :--- | :---: |
| **01** | [**Monitorización de Procesos**](1.Procesos.md) | `ps`, `top`, `htop`, `atop`, filtrado de procesos y carga de CPU | [📂 Ver Tema 1](1.Procesos.md) |
| **02** | [**Memoria y Rendimiento de Disco**](2.Memoria_y_rendimiento.md) | `free`, `df`, `du`, `iostat`, diagnóstico de RAM, Swap e I/O de disco | [📂 Ver Tema 2](2.Memoria_y_rendimiento.md) |
| **03** | [**Tráfico de Red y Conexiones**](3.Trafico_de_la_red.md) | `tcpdump`, `tcptrack`, `whois`, `iptraf-ng`, `bmon`, `ss`, `nmap`, `arp` | [📂 Ver Tema 3](3.Trafico_de_la_red.md) |
| **04** | [**Práctica: Análisis de Red Local**](4.Tarea.md) | Configuración IP, gestión de caché ARP, escaneo `-sn` y `-sV` con Nmap | [📂 Ver Práctica](4.Tarea.md) |

---

## 🧰 Resumen de Herramientas Monitorizadas

### ⚙️ 1. Procesos y Rendimiento de CPU
- **`ps`**: Consulta puntual de procesos del sistema y parámetros de ejecución.
- **`top`**: Monitorización interactiva en tiempo real y modo por lotes (*batch*).
- **`htop`**: Visor interactivo y gráfico mejorado con navegación por teclado/ratón.
- **`atop`**: Monitor exhaustivo a nivel de sistema y reproductor de históricos de actividad.

### 💾 2. Memoria y Almacenamiento
- **`free`**: Uso de memoria RAM física y espacio de intercambio (*Swap*).
- **`df`**: Espacio disponible y porcentaje de ocupación en sistemas de ficheros montados.
- **`du`**: Cálculo del tamaño real ocupado por ficheros y directorios específicos.
- **`iostat`**: Métricas de rendimiento de entrada/salida (I/O) y latencias de discos.

### 🌐 3. Red, Conexiones y Auditoría
- **`tcpdump`**: Sniffer de captura e inspección de paquetes en interfaces de red.
- **`tcptrack`**: Monitor interactivo de sockets TCP activos y velocidad de transferencia.
- **`whois`**: Consulta de propiedad y bloques IP en registros de Internet (RIRs).
- **`iptraf-ng`**: Panel interactivo de estadísticas de tráfico por protocolo e interfaz.
- **`bmon`**: Monitor de ancho de banda por interfaz con gráficos en ASCII.
- **`ss`**: Análisis rápido de sockets de red y puertos en escucha (*listening*).
- **`nmap`**: Escaneo de puertos, descubrimiento de equipos activos y versiones de servicios.
- **`arp`**: Inspección y gestión de la tabla de correspondencia IP a direcciones MAC.

---

## 💻 Instalación de Paquetes en Debian / Ubuntu

La mayoría de estas herramientas pueden instalarse mediante `apt`:

```bash
sudo apt update
sudo apt install -y htop atop sysstat tcpdump tcptrack iptraf-ng bmon whois nmap iproute2
```

> [!NOTE]
> Para habilitar la recolección periódica de métricas de disco con `sysstat` (`iostat`), edita `/etc/default/sysstat` y establece `ENABLED="true"`.

---

## 📂 Estructura del Repositorio

```text
.
├── 1.Procesos.md                  # Monitorización y gestión de procesos
├── 2.Memoria_y_rendimiento.md     # Diagnóstico de RAM, disco e I/O
├── 3.Trafico_de_la_red.md         # Captura de tráfico, puertos y red
├── 4.Tarea.md                     # Práctica: Análisis de red local y escaneo
├── img/                           # Capturas reales de ejecución
│   ├── cpu.png
│   ├── estresar_cpu.png
│   ├── 2.1.png a 2.3.png
│   └── 3.1.png a 3.11.png
├── LICENSE                        # Licencia GNU GPL v3.0
└── README.md                      # Portada y guía general del repositorio
```

---

## 👤 Autor

- **Daniel Silva** ([@JohnDSil](https://github.com/JohnDSil))
- 2º ASIR - Administración de Sistemas Informáticos en Red

---

## 📄 Licencia

Este proyecto se encuentra bajo los términos de la licencia [GNU General Public License v3.0](LICENSE).
