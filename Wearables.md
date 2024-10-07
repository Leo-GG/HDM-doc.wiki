# Wearables

Data collected from [Withings]() wearable devices, received and processed by [eB2](). The data is logged with a frequency of 5 minutes, and we receive daily averages (although data with higher resolution is available). 

## Variables
- "activity_x": Tiempo en segundos que se ha pasado en un día realizando la actividad
- "emotions_valence_pred": Predicción que hacemos del estado emocional
- "app_usage_total": Tiempo en segundos que el usuario ha estado usando el móvil (solo disponible en dispositivos Android)
- "steps_steps_total": Número total de pasos en el día
- "sleep_duration": Duración del sueño en segundos
- "Sleep_end_time": Hora a la que acabó el sueño medida en segundos tras la medianoche (-3600 serían las 23:00 y 3600 la 1:00)
- "Sleep_start_time": Lo mismo para la hora de inicio
- "Location_distance": Medida de la distancia total recorrida por un usuario en metros (medida del GPS)
- "physical_params_ph_distance": Medida de la distancia total recorrida por un usuario en metros (solo actividades de la pulsera: andando, corriendo, etc.)
- "location_time_home": Tiempo que un usuario pasa en casa en el día
- "location_time_work": Ídem para el trabajo
- "heart_rate_x": Parámetros de pulsaciones por minuto
- "heart_rate_x_ts": Momento del día en el que se realizó la medida
- "emotions_count": Número de emociones introducidas a mano
- "emotions_ratio": Nº emociones positivas - Nº emociones negativas (también las hay neutras)
- "pain_x": Parámetros del dolor registrados a mano
- "oxygen_saturation_x": Medidas de saturación de oxigeno en porcentaje (medidas con misma lógica que la tasa cardíaca)
- "pin_attempts": Número de veces y tiempo para que el usuario introduzca su PIN personal en la app.
- "audio_x": Parámetros medios de los audios que registre el usuario (si lo hace)
- "practiced_sport": Flag que indica si el usuario ha realizado deporte en el día
- "weekend": Flag para determinar si es el registro es fin de semana.

# Prospectivo


# Piloto

Data was collected using different devices which rotated among the patients for 1 week periods. Therefore the data is quite sparse.

# Retrospectivo

No wearable data was collected on the retrospective study.