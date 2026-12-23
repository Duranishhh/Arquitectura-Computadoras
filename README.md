# Arquitectura de Computadoras

[![Lenguajes: C, C++ y ASM](https://img.shields.io/badge/Lenguajes-C%20%2F%20C%2B%2B%20%2F%20ASM-00599C.svg?logo=c&logoColor=white)](#3-índice-de-prácticas-y-laboratorios)
[![Cuántica: Qiskit 2.6](https://img.shields.io/badge/Cu%C3%A1ntica-Qiskit%202.6-6929C4.svg?logo=python&logoColor=white)](LaboratorioProgramacionCuantica/)
[![Plataforma: Ubuntu y MSYS2](https://img.shields.io/badge/Plataforma-Ubuntu%20Linux%20%7C%20MSYS2-E95420.svg?logo=ubuntu&logoColor=white)](#6-compilación-y-ejecución)
[![Kanban: 28 de 28 tareas](https://img.shields.io/badge/Kanban-28%2F28%20tareas-brightgreen.svg?logo=github&logoColor=white)](https://github.com/users/Duranishhh/projects/5)
[![Semestre 2-2026: concluido](https://img.shields.io/badge/Semestre%202--2026-concluido-blue.svg)](#1-información-académica)

Repositorio académico de la materia **SIS-131: Arquitectura de Computadoras** en la **Universidad Católica Boliviana "San Pablo"**, Sede Santa Cruz.

Reúne el código fuente, los informes técnicos, las capturas de evidencia y las guías de las prácticas y laboratorios del semestre 2-2026: desde aritmética binaria y banderas del procesador en ensamblador hasta jerarquía de memoria, comunicación entre procesos, entrada/salida y computación cuántica.

> **Estado:** la materia concluyó y el repositorio queda como registro del trabajo realizado. Las 28 tareas del [tablero Kanban](https://github.com/users/Duranishhh/projects/5) están en **Done**.

---

## Tabla de Contenidos

1. [Información Académica](#1-información-académica)
2. [Temas Desarrollados](#2-temas-desarrollados)
3. [Índice de Prácticas y Laboratorios](#3-índice-de-prácticas-y-laboratorios)
4. [Resultados Destacados](#4-resultados-destacados)
5. [Organización del Trabajo: Tablero Kanban](#5-organización-del-trabajo-tablero-kanban)
6. [Compilación y Ejecución](#6-compilación-y-ejecución)

---

## 1. Información Académica

| Campo | Detalle |
| :--- | :--- |
| **Universidad** | Universidad Católica Boliviana "San Pablo", Sede Santa Cruz |
| **Departamento** | CIR · Ciencias Informáticas y Robótica UCB |
| **Carrera** | Ingeniería en Inteligencia Artificial |
| **Materia** | SIS-131: Arquitectura de Computadoras |
| **Semestre** | 4to semestre, gestión 2-2026 |
| **Docente** | Ing. Paulo César Loayza Carrasco |
| **Estudiante** | Leonardo Durán Cuenca ([`@Duranishhh`](https://github.com/Duranishhh)) |
| **Tablero Kanban** | [Proyecto #5: Arquitectura de Computadoras](https://github.com/users/Duranishhh/projects/5) |

---

## 2. Temas Desarrollados

* **Representación de datos y aritmética binaria:** conversión de bases, complemento a dos, desbordamiento e IEEE 754.
* **Ensamblador x86 en línea:** operandos y registros, bucles, direccionamiento base + índice escalado y lectura de las banderas **ZF**, **CF** y **OF**.
* **Diagnóstico de hardware en Linux:** procesador, cachés, buses, almacenamiento y memoria con las herramientas del sistema.
* **Modelo Von Neumann y buses:** registros MAR y MDR como frontera entre la CPU y los buses de direcciones, datos y control. En cada ciclo se activa como máximo una señal externa: `MEM_READ + MEM_WRITE + IO_READ + IO_WRITE ≤ 1`.
* **Entrada/salida aislada:** puertos de estado y de datos, *polling* y *handshake*, colas circulares FIFO en RAM y el área de datos del BIOS (BDA).
* **Memoria de video:** VRAM en modo texto, celdas `[ASCII, Color]`, desplazamiento vertical y acceso por `/dev/fb0`, `/dev/vcsa` y `0xB8000`.
* **Jerarquía de memoria:** líneas de caché de 64 bytes, localidad espacial y temporal, desenrollado de bucles (ILP), paginación por demanda y swap.
* **Comunicación entre procesos:** *named pipes* frente a memoria compartida POSIX con semáforos y procesamiento por lotes.
* **Paralelismo:** afinidad de CPU y fijación de hilos a núcleos lógicos.
* **Computación cuántica:** superposición, entrelazamiento, Esfera de Bloch y circuitos en Qiskit.

---

## 3. Índice de Prácticas y Laboratorios

Cada práctica tiene su propia carpeta. Van de la más reciente a la más antigua, con las issues que la documentan.

| Carpeta | Contenido | Herramientas | Issues |
| :--- | :--- | :--- | :--- |
| [`LaboratorioProgramacionCuantica/`](LaboratorioProgramacionCuantica/) | Estado de Bell, rotaciones en la Esfera de Bloch, algoritmo de Deutsch y teletransportación cuántica. | Python, Qiskit 2.6.2, Aer 0.18.2 | [#36](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/36) |
| [`LaboratorioTecladoMonitorBuses/`](LaboratorioTecladoMonitorBuses/) | Inyección en la cola del teclado, lectura por varios métodos (`scanf`, puertos `0x60/0x64`, BDA, `INT 16h`) y escritura en la memoria de video. | C, ASM en línea, Linux | [#35](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/35) |
| [`LaboratorioPuertosColaVRAM/`](LaboratorioPuertosColaVRAM/) | Simulación de un teclado por puertos aislados, cola circular FIFO en RAM, pantalla VRAM de 4×4 y terminal integradora con Backspace. | C99 | [#34](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/34) |
| [`PracticaOptimizacionBusesIPC/`](PracticaOptimizacionBusesIPC/) | Productor-consumidor con 10 000 000 de paquetes: *named pipes* frente a memoria compartida POSIX. | C, POSIX shm, semáforos | [#33](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/33) |
| [`PracticaControlAfinidadCPU/`](PracticaControlAfinidadCPU/) | Selección de núcleos y saturación controlada con un hilo fijado a cada uno, en Windows y Linux. | C, C++17, Pthreads, Win32 | [#32](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/32) |
| [`PracticaMemoriaRamSwap/`](PracticaMemoriaRamSwap/) | Asignación continua de memoria hasta agotar la RAM y activar el swap. | C, Python, `free`, `vmstat` | [#31](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/31) |
| [`PracticaConvolucion2DMemoria/`](PracticaConvolucion2DMemoria/) | Filtro Sobel sobre una imagen de 2048×2048 en cuatro fases de optimización. | C++17 | [#30](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/30) |
| [`LaboratorioOptimizacionMemoria/`](LaboratorioOptimizacionMemoria/) | Multiplicación de matrices de 1024×1024: localidad, registros y desenrollado de bucles. | C, GCC `-O1` | [#29](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/29) |
| [`PracticaDiagnosticoMemoriaCPU/`](PracticaDiagnosticoMemoriaCPU/) | Métricas de memoria y CPU en Ubuntu. | `/proc/meminfo`, `free`, `lscpu`, `dmidecode` | [#28](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/28) |
| [`InvestigacionVisualBasic/`](InvestigacionVisualBasic/) | Historia y arquitectura de Visual Basic, y cómo simular un computador en Excel con VBA. | Excel, VBA | [#26](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/26) |
| [`PracticaGestionMemoria/`](PracticaGestionMemoria/) | Lectura de 1000 enteros desde memoria secundaria y transferencia de un bloque de 100 entre arreglos. | C++ | [#20](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/20) |
| [`PracticaArregloRam/`](PracticaArregloRam/) | Suma de un arreglo en RAM, en C nativo y en ensamblador. | C, ASM x86 | [#18](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/18), [#19](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/19) |
| [`PracticaAnsi/`](PracticaAnsi/) | Suma con detección de desbordamiento, uniones con campos de bits, bucles en ensamblador y banderas ZF, CF y OF. | C, C++, ASM x86 | [#6](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/6), [#8](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/8), [#9](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/9), [#10](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/10), [#11](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/11), [#12](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/12), [#14](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/14) |
| [`ComandosDiagnosticosLinux/`](ComandosDiagnosticosLinux/) | Inventario de procesador, buses, almacenamiento y memoria de la máquina virtual. | `lscpu`, `lspci`, `lsblk`, `lsmem`, `lshw` | [#23](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/23), [#24](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/24), [#25](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/25) |
| [`PracticaBinariosScripts/`](PracticaBinariosScripts/) | Práctica resuelta de sistemas numéricos, con un programa de desbordamiento y un analizador de enteros. | C, Python | [#21](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/21) |

Las issues [#4](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/4), [#5](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/5) y [#22](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/22) corresponden a la preparación del entorno Ubuntu y del repositorio, y no tienen carpeta propia.

### Parciales y Examen Final

Las evaluaciones consistieron en construir un simulador de CPU de 8 bits en Excel y VBA, que se desarrolló en sus propios repositorios:

| Evaluación | Repositorio | Tablero |
| :--- | :--- | :--- |
| **Primer Parcial** | [von-neumann-simulador-cpu-8bits-excel-vba](https://github.com/Duranishhh/von-neumann-simulador-cpu-8bits-excel-vba) | [#6](https://github.com/users/Duranishhh/projects/6) |
| **Segundo Parcial** | [von-neumann-cpu-8bits-final, versión v2.2.0](https://github.com/Duranishhh/von-neumann-cpu-8bits-final/tree/v2.2.0) | [#7](https://github.com/users/Duranishhh/projects/7) |
| **Examen Final** | [von-neumann-cpu-8bits-final](https://github.com/Duranishhh/von-neumann-cpu-8bits-final) · [portal web](https://duranishhh.github.io/von-neumann-cpu-8bits-final/) | [#9](https://github.com/users/Duranishhh/projects/9) |

El segundo parcial y el final se hicieron en equipo con [@Luugallego17](https://github.com/Luugallego17) y [@belenmejia07](https://github.com/belenmejia07). El diseño inicial del primer parcial ([#27](https://github.com/Duranishhh/Arquitectura-Computadoras/issues/27)) se conserva aquí, en [`PrimerParcialSimulacionMemoria/`](PrimerParcialSimulacionMemoria/).

---

## 4. Resultados Destacados

Los tiempos son los registrados en el informe de cada práctica y dependen del equipo donde se midieron.

### Rendimiento

| Práctica | Versión base | Mejor versión | Aceleración |
| :--- | :--- | :--- | :---: |
| [Optimización de IPC](PracticaOptimizacionBusesIPC/) | *Named pipes*: 11.2461 s, 20 000 000 de llamadas al sistema | Memoria compartida por lotes: 0.2644 s, 40 000 llamadas | **42.53×** |
| [Convolución 2D](PracticaConvolucion2DMemoria/) | Recorrido por columnas: 0.1139 s | Desenrollado 4× e ILP: 0.0105 s | **10.80×** |
| [Multiplicación de matrices](LaboratorioOptimizacionMemoria/) | Orden `i-j-k`: 2.4100 s | Localidad espacial `i-k-j`: 0.2819 s | **8.55×** |

* En los dos ejercicios de caché, recorrer la memoria por filas aportó la mayor parte de la mejora.
* Desenrollar bucles no siempre ayuda: fue la mejor fase en la convolución, pero en la multiplicación de matrices (5.38×) quedó por debajo de la localidad espacial.

### Computación cuántica

Simulaciones en [`LaboratorioProgramacionCuantica/`](LaboratorioProgramacionCuantica/), con 10 000 mediciones por circuito (1 000 en el algoritmo de Deutsch):

| Experimento | Resultado |
| :--- | :--- |
| **Estado de Bell** | 50.72 % en `00` y 49.28 % en `11`, sin estados cruzados. |
| **Esfera de Bloch** | Comprobación de P(0) = cos²(θ/2) en cuatro ángulos. |
| **Algoritmo de Deutsch** | Distingue funciones constantes de balanceadas con una consulta, frente a las dos del caso clásico. |
| **Teletransportación** | P(0) = 74.98 %, frente al 75.00 % teórico. |

### Entrada/salida y video

* **[Puertos, cola y VRAM](LaboratorioPuertosColaVRAM/):** leer el puerto de datos `0x02` limpia el bit de estado del puerto `0x01`. La cola de 8 bytes y sus punteros viven en la RAM simulada (`0x70` a `0x7A`) y la pantalla ocupa `0xF0` a `0xFF`.
* **[Teclado y monitor](LaboratorioTecladoMonitorBuses/):** recorre los niveles de abstracción desde `scanf()` hasta el puerto `0x60`, y escribe en pantalla por *framebuffer*, consola virtual y memoria física.

---

## 5. Organización del Trabajo: Tablero Kanban

Las actividades se gestionaron en **[GitHub Projects, Proyecto #5](https://github.com/users/Duranishhh/projects/5)**. Cada tarjeta es una issue de este repositorio, con su descripción, objetivo, fecha y evidencias.

| Columna | Significado | Tarjetas |
| :--- | :--- | :---: |
| **Backlog** | Tareas pendientes de inicio. | 0 |
| **In progress** | Tareas en desarrollo y pruebas. | 0 |
| **Done** | Tareas terminadas, con código o informe en `main`. | 28 |

Las tarjetas de **Done** están ordenadas de la más reciente (#36) a la más antigua (#4).

### Formato de las tareas

Las issues se redactaron en inglés, con un título que empieza por un verbo en infinitivo y esta estructura general:

```markdown
## Title
[Infinitive verb + short, clear phrase]

## Description
**Assigned by:** Paulo César Loayza Carrasco
**What to do:** [Technical steps]
**Objective:** [Academic purpose]

## Responsible
Leonardo Durán Cuenca

## Due Date
YYYY-MM-DD

## Link
https://github.com/Duranishhh/Arquitectura-Computadoras/tree/main/[folder]

## Attachments
[Assignment images]

## Program Output
[Terminal screenshots]
```

---

## 6. Compilación y Ejecución

```bash
git clone https://github.com/Duranishhh/Arquitectura-Computadoras.git
cd Arquitectura-Computadoras
```

Los comandos siguientes se ejecutan dentro de la carpeta de cada práctica. Las que tienen `README.md` explican allí sus opciones y la salida esperada.

### C y C++

Se necesita GCC en Linux o en Windows con MSYS2 UCRT64. El ensamblador en línea es para x86-64.

```bash
# Programas en C
gcc -std=c99 -Wall -Wextra -pedantic archivo.c -o programa

# Programas en C++
g++ -std=c++17 -Wall -Wextra -pedantic archivo.cpp -o programa
```

Algunas prácticas usan opciones propias:

| Práctica | Comando | Sistema |
| :--- | :--- | :--- |
| `LaboratorioOptimizacionMemoria` | `gcc -Wall -Wextra -O1 benchmark_arquitectura.c -o benchmark_arquitectura -lm` | Linux o Windows |
| `PracticaConvolucion2DMemoria` | `g++ -O1 -std=c++17 -Wall -Wextra convolucion_benchmark.cpp -o convolucion_benchmark` | Linux o Windows |
| `PracticaControlAfinidadCPU` | `gcc -O2 control_afinidad.c -o control_afinidad -lpthread` | Linux o Windows |
| `LaboratorioTecladoMonitorBuses` | `gcc -Wall -Wextra -pedantic prog1_escribir_cola.c -o prog1` | Linux recomendado |
| `PracticaOptimizacionBusesIPC` | `bash run_ipc_benchmark.sh` (compila y ejecuta las dos versiones) | Solo Linux |
| `PracticaMemoriaRamSwap` | `gcc -O2 saturacion_swap.c -o saturacion_swap` | Pensado para Linux |

Los dos *benchmarks* de caché usan `-O1` para que el compilador no reordene ni vectorice los bucles que se quieren comparar.

> **Precaución:** `saturacion_swap` agota la memoria del equipo a propósito. Conviene ejecutarlo en una máquina virtual y con el trabajo guardado.

### Python

```bash
# Sistemas numéricos: solo biblioteca estándar
python3 analizar_numero.py 45 -60

# Laboratorio cuántico
pip install qiskit==2.6.2 qiskit-aer==0.18.2
python3 lab1_hola_mundo.py
```

---

*Leonardo Durán Cuenca, 2026. Docente: Ing. Paulo César Loayza Carrasco. Universidad Católica Boliviana "San Pablo", Sede Santa Cruz.*
