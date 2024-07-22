<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
Los artefactos en las señales EEG, como los movimientos oculares y la actividad muscular, deben ser identificados y eliminados. Para esto, se puede utilizar la librería MNE-Python, que proporciona herramientas avanzadas para la detección y eliminación de artefactos mediante técnicas como el Análisis de Componentes Independientes (ICA).

<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/715a2b6b-d36f-4021-b083-5def6ae65973" alt="imagen">
</p>

##### Descripción General

La función `remove_ica_components_artifact` se utiliza para eliminar componentes ICA identificados como artefactos en datos EEG. A continuación se detalla el proceso paso a paso.

***Pasos del Proceso***

1. **Copiar Datos EEG**
  
2. **Inicializar ICA**

3. **Ajustar ICA a los Datos**

4. **Aplicar ICA y Rechazar Segmentos**
   - Eliminamos los artefactos asociados a los movimientos oculares, cardiacos y/o musculares

5. **Detectar y Excluir Componentes ICA de Alta Varianza**
   - Identificar componentes ICA con alta varianza, amplitud y picos altos.

6. **Excluir Componentes ICA  mediante histograma**
   - Identificar componentes  ICA excluyendo los componentes cuya densidad del histograma de amplitudes no se aproxima a una normal. Se ha estudiado que este tipo de señales mantiene una distribución normal. Los componentes que no mantienen esta distribución son aquellas que aportan artefactos con picos de señal con amplitudes extradamente elevados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/15f1e08a-6efa-4b49-8c6e-94ec7241f8e7" alt="imagen">
</p>

<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/d0a9fce4-eb93-463f-b9e1-ee9534341c55" alt="imagen">
</p>

7. **Actualizar Datos Filtrados y con limpieza de artefactos**

Después de eliminar o no los artefactos (será algo opcional) debemos crear una matriz tridimensional **{número sujetos, tamaño señales, número canales}**. Creando series temporales multivariante por sujeto. Fijamos para todos los sujetos y canales el mismo tamaño de señal.