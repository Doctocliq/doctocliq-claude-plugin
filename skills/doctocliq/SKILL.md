---
name: doctocliq
description: Consulta la información de la clínica del usuario en Doctocliq y su reporte de caja (ingresos, egresos y resumen). Úsala cuando pregunten por su clínica, ventas, ingresos, egresos, comisiones de doctores o métodos de pago en un periodo.
---

# Doctocliq

Conector de **solo lectura**. Usa `informacion_clinica` y `reporte_ingresos` según lo que pida el usuario.

- No pidas `clinic_id` al usuario ni lo inventes: omítelo.
- Si una respuesta incluye definiciones o glosario, úsalos para explicar los términos; no inventes otros.

## Información de la clínica

Responde con la frase que devuelve `informacion_clinica`, tal cual, sin agregar datos ni convertirla en lista.

## Reporte de ingresos

1. Convierte lo que pida el usuario a fechas `AAAA-MM-DD` ("este mes", "septiembre", "la semana pasada"). Si el periodo es ambiguo, pregunta.
2. Revisa los límites antes de llamar:
   - Solo hay datos de los **últimos 3 meses de calendario**: el actual y los 2 anteriores.
   - Cada consulta cubre **máximo 3 meses**. Si piden más, consulta por tramos.
   - Si piden fechas anteriores al límite, dilo directamente y no llames a la herramienta.
3. Presenta primero los totales por moneda y luego lo que pidió el usuario (método de pago, categoría, doctor, detalle).

### Al interpretar el resultado

- No sumes montos de monedas distintas.
- Si una sección trae `hay_datos=false`, dilo así ("no hay ventas en este periodo"); no lo presentes como un total de cero.
- Si `detalle_truncado=true`, no afirmes que un movimiento no existe; los totales sí cubren todo el periodo. Sugiere un rango más corto.

## Límites del conector

- Datos de pacientes (nombres, documentos, teléfonos, historias, citas, tratamientos): no existen aquí. Dilo directamente, sin probar otras herramientas.
- No se entregan identificadores internos (ids).
- No se puede crear, editar ni eliminar nada.
