# Módulo 03: Administración de servicios en Windows

## Objetivo
Aprender a consultar y administrar servicios de Windows desde la interfaz gráfica y PowerShell.

## Herramientas utilizadas
- Windows 11 Pro
- `services.msc`
- PowerShell

## Actividades realizadas
- Revisé los servicios Windows Update, Cliente DHCP y Firewall de Windows Defender.
- Consulté sus estados y tipos de inicio.
- Inicié el servicio Windows Update.
- Utilicé `Get-Service` para consultar servicios desde PowerShell.
- Utilicé `Format-List` para visualizar información detallada.

## Comandos utilizados

```powershell
Get-Service wuauserv

Get-Service -Name wuauserv, Dhcp, mpssvc

Get-Service -Name Dhcp | Format-List *
```

## Resultado
Aprendí a identificar servicios, revisar su estado y consultar información mediante PowerShell. También practiqué el inicio de un servicio desde Windows.

