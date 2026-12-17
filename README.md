# Doctocliq para Claude

Plugin de Claude para consultar la información de tu clínica en [Doctocliq](https://doctocliq.com) directamente desde una conversación. Es un conector de **solo lectura**: no modifica datos ni expone información de pacientes.

## Qué puedes hacer

- **Información de la clínica:** tipo de establecimiento, doctores principales, nombre y país.
- **Reporte de caja:** ingresos, egresos y resumen de un periodo, incluyendo comisiones de doctores y métodos de pago. Cubre el mes actual y los 2 anteriores.

Ejemplos de preguntas:

- "¿Cuánto vendió mi clínica este mes?"
- "Muéstrame los egresos del mes pasado."
- "¿Cuánto les corresponde de comisión a mis doctores este mes?"

## Instalación

Instala el plugin con:

```bash
/plugin marketplace add Doctocliq/doctocliq-claude-plugin
/plugin install doctocliq@doctocliq
```

Cuando el plugin esté disponible en el directorio de plugins de Claude, también podrás instalarlo desde allí.

Al usarlo por primera vez, Claude te pedirá iniciar sesión con tu cuenta de Doctocliq (OAuth) para autorizar el acceso a tu clínica.

## Privacidad

El plugin solo lee datos de tu propia clínica tras tu autorización. No existe ninguna herramienta que entregue datos de pacientes (nombres, documentos, teléfonos, historias clínicas o citas).

Consulta nuestra [política de privacidad](https://www.doctocliq.com/pe/politica-de-privacidad).

## Soporte

Escríbenos a [soporte@doctocliq.com](mailto:soporte@doctocliq.com) o visita [doctocliq.com](https://doctocliq.com).

## Licencia

MIT. Ver [LICENSE](LICENSE).
