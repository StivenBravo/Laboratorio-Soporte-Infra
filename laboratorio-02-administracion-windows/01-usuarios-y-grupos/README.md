# 01. Administración de usuarios y grupos

## Objetivo
Crear y administrar cuentas locales en Windows 11 Pro, diferenciando los permisos de usuarios estándar y administradores.

## Escenario
Preparación de un equipo de trabajo para dos empleados de una empresa:

- `empleado1`: Empleado de Ventas.
- `empleado2`: Empleado de Soporte.

## Procedimiento realizado
1. Acceso a Administración de equipos.
2. Ingreso a Usuarios y grupos locales.
3. Creación de dos cuentas locales.
4. Asignación de contraseñas.
5. Verificación de las cuentas mediante PowerShell.
6. Comprobación de pertenencia a grupos locales.

## Comandos utilizados

```powershell
Get-LocalUser

Get-LocalGroupMember -Group "Usuarios"
```

## Resultado
Se crearon correctamente las dos cuentas locales y se verificó su pertenencia al grupo de usuarios estándar.

## Evidencias
- Usuarios creados.
- Verificación mediante PowerShell.
- Pertenencia a grupos locales.

## Conclusión
Se practicó la administración básica de cuentas locales en Windows 11 Pro y la verificación de permisos mediante grupos de seguridad.
