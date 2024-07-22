<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
Las señales EEG son inherentemente ruidosas, por lo que se debe aplicar un filtrado para eliminar el ruido de alta y baja frecuencia no deseado. Esto puede incluir el uso de filtros pasa banda para mantener las frecuencias de interés y eliminar artefactos de frecuencia fuera del rango típico de la actividad cerebral.

Como preprocesamiento de los datos aplicamos un filtro paso banda que mantenga las frecuencias de las ondas cerebrales (0.2-30)Khz, dejando fuera las ondas Gamma que llegan hasta 100Khz. 

![image](https://github.com/jogugil/MyRC/assets/15160072/16efe94c-a71b-486e-a973-7c53004b8168)

Despues del filtrado que permite eliminar ruido y artefactos de alta frecuencia, además de los artefactos asociados a la corriente eléctrica (50khz y sus armónicos), podemos aplicar un proceso de eliminación de artefactos mediante un modelo ICA.
