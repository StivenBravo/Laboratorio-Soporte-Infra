# 06. Visor de eventos de Windows

## Objetivo
Consultar y analizar los registros de eventos de Windows para identificar errores, advertencias y posibles incidencias del sistema.

## Procedimientos realizados
- Acceso al Visor de eventos (`eventvwr.msc`).
- Revisión de los registros de Windows.
- Filtrado de eventos por nivel: crítico, error y advertencia.
- Consulta de propiedades y detalles XML de los eventos.
- Identificación del origen, ID y descripción de los errores.

## Caso analizado

| Campo | Resultado |
|---|---|
| Origen | Service Control Manager |
| ID del evento | 7023 |
| Servicio | MapsBroker |
| Nivel | Error |
| Código | %%50 |

**Descripción:** el servicio Administrador de mapas descargado terminó debido a un error.

## Herramientas
- Visor de eventos de Windows.
- Registros de Windows (Sistema).
- Vista XML de eventos.

## Conclusión
Se identificó y analizó un evento relacionado con la finalización inesperada de un servicio de Windows. Se practicó la consulta de registros y la interpretación de información técnica para el diagnóstico de incidencias.
