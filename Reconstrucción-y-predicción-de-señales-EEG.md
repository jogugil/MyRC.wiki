<p>Como mencionamos anteriormente, vamos a reconstruir las señales EEG de cada sujeto utilizando los estados internos obtenidos al final del procesamiento del RC. El objetivo es demostrar que el RC es capaz de capturar la dinámica temporal de las series procesadas, incluso frente al ruido añadido en los datos sintéticos.</p>

<p>Para reconstruir el EEG de cada sujeto, empleamos una regresión Ridge. Posteriormente, evaluamos la calidad de la reconstrucción visualmente y con métricas como el RMSE y la coherencia. La Figura <strong>Reconstrucción señales del EEG del sujeto 0</strong> muestra un ejemplo visual de la reconstrucción.</p>

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/f83e7694-7703-4cfc-979d-ba3d8812dc14"  style="width: 50%;"/>
<p><strong>Figura 1</strong>Reconstrucción señales del EEG del sujeto 0</p>
</div>

<p>Visualmente observamos un solapamiento casi perfecto entre la señal original y la reconstruida. Esto es un buen indicio de que el RC ha capturado adecuadamente los patrones dinámicos de las señales EEG.</p>

<p>En los datos sintéticos, donde hemos introducido ruido y simulado interacciones entre canales, es esperable obtener reconstrucciones casi perfectas. Sin embargo, en datos reales, debido al ruido inherente y las complejas interacciones entre los canales del EEG, esperamos más desafíos tanto en la búsqueda de hiperparámetros óptimos como en la calidad de la reconstrucción.</p>

<p>Además de la evaluación visual, utilizaremos la coherencia como métrica para comparar la fidelidad de la reconstrucción. La coherencia evalúa la relación lineal y la sincronización temporal entre dos series temporales, lo cual es crucial para entender las interacciones entre diferentes regiones del cerebro.</p>

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/237e0f0c-055f-41ca-965e-48cc98ba9819"  style="width: 50%;"/>
<p><strong>Figura 2</strong>Matriz Coherencia para la reconstrucción de los datos sintéticos</p>
</div>

<p>Observamos que la coherencia no es perfecta, lo cual es esperable debido al ruido y las interacciones entre canales. Esta métrica nos permite cuantificar la bondad del modelo RC-ESN en la captura de patrones que facilitan una reconstrucción precisa y una predicción efectiva de las señales EEG.</p>
