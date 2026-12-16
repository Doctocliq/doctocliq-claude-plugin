---
name: doctocliq
description: Consulta la información de la clínica del usuario en Doctocliq y su reporte de caja (ingresos, egresos y resumen). Úsala cuando pregunten por su clínica, ventas, ingresos, egresos, comisiones de doctores o métodos de pago en un periodo.
---

# Doctocliq

Conector de **solo lectura** con la clínica del usuario. Herramientas disponibles:

| Herramienta | Para qué |
|---|---|
| `informacion_clinica` | Tipo de establecimiento, doctores principales, nombre y país. |
| `reporte_ingresos` | Reporte de caja de un periodo: Ingresos, Egresos y Resumen. |

No pidas `clinic_id` al usuario ni lo inventes: omítelo y se usa su clínica activa más antigua.

## Información de la clínica

Responde con la frase que devuelve `informacion_clinica`, tal cual, sin agregar datos ni convertirla en lista.

## Reporte de ingresos

1. Convierte lo que pida el usuario a fechas `AAAA-MM-DD` ("este mes", "septiembre", "la semana pasada"). Si el periodo es ambiguo, pregunta.
2. **Límites** (revísalos antes de llamar):
   - Solo hay datos de los **últimos 3 meses de calendario**: el actual y los 2 anteriores. Si hoy es 16 de diciembre, lo más antiguo es el 1 de octubre.
   - Cada consulta cubre **máximo 3 meses**. Si piden más, consulta por tramos.
   - Si piden fechas anteriores al límite, dilo directamente y no llames a la herramienta.
3. Presenta primero los totales por moneda y luego lo que pidió el usuario (método de pago, categoría, doctor, detalle).

### Cómo interpretar el resultado

- **Monedas:** los montos vienen en su moneda. No sumes entre monedas distintas.
- **Sin datos:** si una sección trae `hay_datos=false`, dilo así ("no hay ventas en este periodo"); no lo presentes como un total de cero.
- **Detalle incompleto:** si `detalle_truncado=true`, el detalle no trae todos los movimientos. Los totales y el resumen sí cubren todo el periodo. No afirmes que un movimiento no existe; sugiere un rango más corto.
- **Egresos:** son gastos de la clínica; "ingresos menos egresos" está en el resumen.

## Lo que este conector no tiene

- **Datos de pacientes** (nombres, documentos, teléfonos, historias, citas, tratamientos): no existen aquí ni hay herramienta para pedirlos. Dilo directamente, sin probar otras herramientas.
- **Identificadores internos** (ids): no se entregan.
- **Escritura:** no se puede crear, editar ni eliminar nada.
