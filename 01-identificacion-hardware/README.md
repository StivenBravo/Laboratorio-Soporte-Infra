# 01. Identificación de hardware

## Objetivo

Identificar los principales componentes de hardware de un equipo mediante herramientas de administración y comandos de PowerShell en Windows 11.

## Entorno de trabajo

- Sistema operativo: Windows 11 Pro (64 bits).
- Consola: Windows PowerShell 5.1.
- Herramientas: CIM y Storage Management.

## 1. Identificación del procesador

**Comando utilizado:**

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

**Resultado:**

- Procesador: AMD Ryzen 5 5600X.
- Núcleos físicos: 6.
- Procesadores lógicos: 12.

**Interpretación:**

El procesador cuenta con 6 núcleos físicos y 12 procesadores lógicos, permitiendo ejecutar múltiples procesos simultáneamente.

## 2. Identificación de memoria RAM

**Comando utilizado:**

```powershell
Get-CimInstance Win32_PhysicalMemory |
Select-Object Manufacturer, Capacity, Speed
```

**Resultado:**

- Memoria instalada: 32 GB.
- Módulos detectados: 2.
- Capacidad por módulo: 16 GB.
- Velocidad reportada: 2133 MHz.
- Fabricante: No identificado por Windows.

**Interpretación:**

El equipo cuenta con dos módulos de memoria RAM de 16 GB cada uno. La velocidad reportada debe contrastarse con la configuración de BIOS para verificar el perfil de memoria activo.

## 3. Identificación de placa base

**Comando utilizado:**

```powershell
Get-CimInstance Win32_BaseBoard |
Select-Object Manufacturer, Product
```

**Resultado:**

- Fabricante: Gigabyte Technology Co., Ltd.
- Modelo: B550 GAMING X V2.

## 4. Identificación de almacenamiento

**Comando utilizado:**

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, Size, HealthStatus
```

**Resultado:**

- Modelo: Samsung SSD 990 EVO.
- Capacidad: aproximadamente 2 TB.
- Tipo: SSD.
- Estado reportado: Healthy.

**Interpretación:**

Windows reconoce la unidad de almacenamiento como un SSD y reporta su estado de salud como Healthy.

## 5. Identificación del sistema operativo

**Comando utilizado:**

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object Caption, Version, OSArchitecture
```

**Resultado:**

- Sistema operativo: Microsoft Windows 11 Pro.
- Versión: 10.0.26300.
- Arquitectura: 64 bits.

## Conclusiones

Se realizó un inventario básico de hardware y software mediante comandos de PowerShell.

Se identificaron el procesador, memoria RAM, placa base, almacenamiento y sistema operativo del equipo.

Esta información permite conocer las características del equipo y sirve como punto de partida para realizar tareas de mantenimiento preventivo, diagnóstico y resolución de incidencias técnicas.

## Herramientas utilizadas

- Windows PowerShell 5.1.
- Get-CimInstance.
- Get-PhysicalDisk.

## Estado

Actividad completada.
