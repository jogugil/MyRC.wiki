<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Para el modelo supervisado obtendremos primero la representación interna y usaremos el API creado para los diferentes modelos de readout que tenemos. Recordar que como salida de la evaluación del modelo supervisado implementado dentro del API obtendremos tanto la matriz de confusión, el accuracy y el F1-score. Por tanto primero usamos el método **myrc.fit(X_train, y_train)** para entrenar la capa de readout y actualizar los pesos de dicha capa. Y luego usamos el método **myrc.fit_evaluate(X_test, y_test)** para obtener el resultado de las predicciones de clasificación. Notar que tanto en el método fit como en fit_evaluate, en este caso, se introducen los valores de y_train e y_test, para realizar el entrenamiento y la predicción. Así como para evaluar la bondad de dichas predicciones.

Los resultados obtenidos utilizando una capa readout totalmente conectada ('mlp') son 1 para todas las métricas, siendo una clasificación perfecta y no teniendo ningún error de clasificación.

Los demás ejemplos con las otras opciones de readout se pueden ver en el notebook creado para el trabajo de datos sintéticos **synthetic_eeg_v10.ipynb** presente en la web del proyecto [GitHub](https://github.com/jogugil/MyRC).
