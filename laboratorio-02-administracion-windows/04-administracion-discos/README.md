# Módulo 04: Administración de discos en Windows

## Objetivo
Practicar la administración de discos y particiones en Windows 11 Pro.

## Herramientas utilizadas
- Administración de discos (`diskmgmt.msc`)
- Explorador de archivos
- PowerShell

## Actividades realizadas
- Revisé las particiones del Disco 0.
- Consulté el sistema de archivos y el espacio disponible de la unidad C:.
- Reduje el volumen C: en 10 GB.
- Creé un nuevo volumen llamado `DATOS`.
- Formateé el volumen con el sistema de archivos NTFS.
- Asigné la letra D:.
- Creé una carpeta de prueba en la nueva unidad.
- Consulté los discos y volúmenes mediante PowerShell.

## Comandos utilizados

```powershell
Get-Disk

Get-Volume
```

## Resultado
Creé una nueva unidad de almacenamiento (D:) de aproximadamente 10 GB y comprobé que funciona correctamente.

## Evidencias
Guardar las capturas de las actividades realizadas en la carpeta `evidencias/`.
