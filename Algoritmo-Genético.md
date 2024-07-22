<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
Se utiliza la librería`deap`. Esta librería aporta todos los interfaces para poder implementar las acciones de creación de nuevas poblaciones, mutaciones y a función fitness sobre la cual se basará para encontrar la mejor población. Para nuestro caso un individuo de la población será un vector con aquellos hiperparámetros cuyos valores óptimos deseamos encontrar. En cada población se tendrá unos valores determinados dentro de un intervalo de dominio posible de valores. En cada mutación se modificara los valores de estos hiperparámetros según las funciones de mutación que se haya implementado. 
    
Para obtener el valor de fitness se utiliza la métrica de accurancy o f1 sobre el clustering realizado. Unos scripts tipo son `rc_ga _v00.py` y `rc_ga_v10.py` que se encuentran en el proyecto subido a Github (<a href="https://github.com/jogugil/MyRC">https://github.com/jogugil/MyRC</a>). 