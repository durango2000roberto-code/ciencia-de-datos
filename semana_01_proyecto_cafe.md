# Proyecto: alerta diaria de precio del café

1. **Pregunta de negocio:** ¿Cómo avisarle cada día a un caficultor si el precio de hoy es bueno para vender, comparado con los últimos 30 días?
2. **Datos:** Precio interno de referencia diario, precio en la bolsa de Nueva York, tasa de cambio peso-dólar y clima de las zonas cafeteras.
3. **Limpiar y explorar:** Unir las fuentes por fecha, completar festivos, revisar valores raros y mirar tendencia y estacionalidad.
4. **Modelar:** Primero una línea base (precio de hoy contra el promedio de 30 días); luego un modelo que pronostique el precio de los próximos días.
5. **Evaluar:** Comparar el pronóstico con el precio real y comprobar con datos históricos si seguir la alerta habría dado un mejor precio de venta.
6. **Desplegar y monitorear:** Enviar la alerta por WhatsApp o mensaje de texto y vigilar si los errores crecen cuando cambia el mercado.
7. **Comunicar:** Un mensaje breve con una cifra y una recomendación, y un informe mensual para la cooperativa.
