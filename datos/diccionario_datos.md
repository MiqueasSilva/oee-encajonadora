# Diccionario de datos: OEE de una encajonadora robotizada

**Datos simulados.** Cada fila es un período de producción de 1 hora, simulado con la lógica de un gemelo digital de la entrada de cajas. No son mediciones de una planta real. Las fechas son ficticias.

- `oee_encajonadora.csv`: 2.200 filas, con problemas de calidad agregados a propósito. **Es el que usa el notebook.**
- `oee_encajonadora_limpio.csv`: los mismos 2.160 períodos sin esos problemas. Sirve solo para comprobar la limpieza.

Un **malón** es un grupo de 5 cajas que entra junto a la zona del robot. Es bueno si entran exactamente 5 cajas y el tope sube sin una caja encima.

## Se conocen al empezar el período: pueden ser predictoras

| Columna | Unidad | Descripción |
|---|---|---|
| `fecha_hora` | | Inicio del período |
| `turno` | | Mañana (6 a 14), Tarde (14 a 22), Noche (22 a 6) |
| `experiencia_operador` | | Alta, Media, Baja |
| `estado_cajones` | | Nuevo, Usado, Gastado |
| `temperatura_ambiente_c` | °C | No influye en la simulación: sirve para practicar la selección de variables |
| `presion_aire_bar` | bar | Presión de aire que mueve los topes |
| `horas_desde_mantenimiento` | h | Horas desde el último mantenimiento |
| `cajas_entrada_min` | cajas/min | Ritmo al que llegan las cajas |
| `tiempo_ciclo_robot_s` | s | Tiempo que el malón queda retenido para el centrador y el robot |
| `velocidad_normal_m_min` | m/min | Velocidad 1 del transporte |
| `velocidad_salida_m_min` | m/min | Velocidad 2 del transporte, cuando sale el malón |
| `t_acumulacion_s` | s | Ajuste: acumulación antes de frenar |
| `t_fila_llena_s` | s | Ajuste: confirmación de fila llena |
| `t_separacion_s` | s | Ajuste: tiempo que el freno sigue apretado tras bajar el tope de entrada |

## Se conocen al terminar el período: NO usar como predictoras (data leakage)

| Columna | Descripción |
|---|---|
| `n_microparadas`, `n_averias`, `n_atascos`, `n_emergencias`, `n_cortes_luz`, `n_faltas_cajas` | Cantidad de eventos del período |
| `minutos_parada` | Minutos detenida |
| `malones_totales`, `malones_buenos` | Producción |
| `disponibilidad` | Tiempo en marcha / 60 min |
| `rendimiento` | Malones totales / (minutos en marcha × 6,5 malones por minuto de referencia) |
| `calidad` | Malones buenos / malones totales |
| `oee` | Disponibilidad × Rendimiento × Calidad. **De acá sale la variable objetivo** |

`id_periodo` es solo un identificador.

## Qué viene del gemelo y qué es supuesto

- **Del gemelo:** física de las cajas, sensores, programa del freno y secuencia de topes. De ahí salen los malones malos y los atascos.
- **Supuesto:** frecuencia y duración de las paradas, separación entre cajas según su estado, efecto de la presión y del mantenimiento sobre los topes, efecto de la experiencia del operador y rangos de los ajustes.
- La falta de cajas no cuenta como parada: baja el rendimiento.

## Problemas de calidad agregados al CSV principal

- Filas duplicadas exactas (40).
- Nulos, vacíos o escritos como `s/d`, en seis columnas.
- Categorías con mayúsculas, minúsculas y espacios inconsistentes.
- Presión escrita con coma decimal o con el texto `bar`.
- Lecturas imposibles: presión 0, 60 o 99,9 bar y temperatura −127 °C.
