# Módulo 02: Permisos NTFS y carpetas compartidas

## Objetivo

Configurar y administrar permisos NTFS y permisos de uso compartido en Windows 11 Pro, aplicando restricciones de acceso según el área de trabajo de cada usuario.

## Escenario

Se simuló una estructura básica de una empresa con dos áreas:

- **Ventas:** acceso exclusivo para el usuario `ventas`.
- **Soporte:** acceso exclusivo para el usuario `soporte`.

### Estructura de carpetas

```text
C:\Empresa
├── Ventas
└── Soporte
```

## Entorno de trabajo

- Sistema operativo: Windows 11 Pro.
- Herramienta: Administración de propiedades de carpetas.
- Sistema de archivos: NTFS.
- Protocolo de uso compartido: SMB.

## Actividades realizadas

### 1. Creación de carpetas

Se creó la estructura `C:\Empresa`, con las carpetas `Ventas` y `Soporte` para separar la información de cada área.

### 2. Configuración de permisos NTFS

Se modificaron los permisos de seguridad de cada carpeta:

- Se deshabilitó la herencia de permisos.
- Se conservaron los permisos necesarios para SYSTEM y Administrators.
- Se asignó el permiso **Modificar** al usuario correspondiente.
- Se restringió el acceso entre las áreas.

### 3. Configuración de carpetas compartidas

Se habilitó el uso compartido avanzado para ambas carpetas:

- Recurso compartido `Ventas`, asignado al usuario `ventas`.
- Recurso compartido `Soporte`, asignado al usuario `soporte`.
- Se configuraron permisos de lectura y cambio para cada usuario correspondiente.

### 4. Pruebas de acceso

Se realizaron pruebas utilizando las cuentas de usuario mediante rutas de red locales:

```text
\\localhost\Ventas
\\localhost\Soporte
```

Se comprobó el acceso permitido y denegado según los permisos configurados.

## Matriz de permisos

| Carpeta | Usuario ventas | Usuario soporte |
|---|---|---|
| Ventas | Modificar | Sin acceso |
| Soporte | Sin acceso | Modificar |

## Resultado

Se logró configurar correctamente el acceso independiente a las carpetas de Ventas y Soporte, aplicando permisos NTFS y permisos de uso compartido.

Las pruebas permitieron verificar que cada usuario pudiera acceder a los recursos correspondientes a su área, evitando el acceso cruzado no autorizado.

## Conocimientos adquiridos

- Administración de permisos NTFS.
- Gestión de herencia de permisos.
- Configuración de carpetas compartidas en Windows.
- Diferencias entre permisos NTFS y permisos de uso compartido.
- Control de acceso a recursos mediante SMB.
- Verificación de permisos mediante pruebas prácticas.

