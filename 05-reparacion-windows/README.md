# 05. Reparación de Windows

## Objetivo
Comprobar la integridad de los archivos del sistema y verificar el estado de la imagen de Windows 11.

## Procedimientos realizados
- Ejecución de `sfc /scannow`.
- Comprobación de la imagen mediante `DISM /CheckHealth`.
- Análisis de la imagen mediante `DISM /ScanHealth`.
- Interpretación de los resultados obtenidos.

## Resultados
- SFC: sin problemas de integridad reportados.
- DISM CheckHealth: sin daños detectados.
- DISM ScanHealth: sin daños detectados.
- No fue necesario ejecutar reparaciones.

## Herramientas
- CMD (Símbolo del sistema).
- System File Checker (SFC).
- Deployment Image Servicing and Management (DISM).

## Conclusión
Se verificó la integridad de los archivos del sistema y el estado de la imagen de Windows mediante herramientas nativas, sin detectar daños que requirieran reparación.
