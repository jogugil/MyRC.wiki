<!-- Enlace de vuelta al índice con una imagen, alineado a la derecha -->
<p align="right">
    <a href="https://github.com/jogugil/MyRC/wiki">
        <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Tal como se muestra en la imagen, el proceso principal del tipo de proyectos asociados a neurociencia contiene distintas fases diferenciadas. El hecho de dividir la implementación en diferentes librerías y busca:
 
1. **Separación de arquitectura y lógica**
2. **Modularidad**
3. **Facilidad de adaptación**
4. **Instanciación de objetos específicos**
5. **Mantenimiento de la arquitectura estándar**
 
 <p align="center">
  <img src="https://github.com/user-attachments/assets/c361e88e-b4e9-4fa4-93ac-b5e3cbdefa11" alt="image"/>
</p>

Para cada fase, se ha desarrollado una librería específica que incluirán clases, objetos y funciones python necesarias, agrupadas en el módulo `/base`:

<p align="center">
  <img src="https://github.com/user-attachments/assets/891a3dde-3c92-47e6-9ebb-901ecf78f5d6" alt="image"/>
</p>

- **Fase de preprocesado de señales EEG:** Se implementa la librería `eeg.py` para el tratamiento, filtrado y eliminación de artefactos. Y la librería `ExtractFeatures.py` para el proceso de extracción de características de las señales EEG y creación de dataset de series multivariables.

- **Fase de procesado mediante el modelo RC-ESN:** Se implementa la librería `MyRC_ESN.py`, estructurada en dos objetos. La clase `MyRC` define la arquitectura base del Reservoir Computing (RC) y la clase `MyESN` mantiene la lógica específica de un Echo State Network (ESN). Esta separación facilita la modificación de la lógica de procesamiento de entradas y la exploración de arquitecturas complejas como deepESN. Se crean dos clases independientes: una para la arquitectura básica del RC (capa de entrada, reservorio y salida) y otra para instanciar un objeto ESN, capturando la dinámica temporal de las series temporales. Esta modularidad permite adaptar y modificar la lógica interna sin afectar la arquitectura estándar del RC. También se crea la librería `tensorPCA.py` como apoyo a la clase `MyRC`.

- **Fase de evaluación del modelo RC-ESN:** Se implementa la librería  `utils.py` que contiene algunas funciones básicas de evaluación de modelo y cálculo de métricas. Además de esta clase, en los diferentes chunks de los notebooks presentes en la web del proyecto se ha implementado algunas funciones que se irán incorporando a dicha librería a medida que evolucione el framework y finalice futuras investigaciones.

 
 

La implementación y validación del framework se realizarán con datos sintéticos, abarcando reconstrucción y predicción de señales, análisis no supervisado con agrupamiento jerárquico, gráficos de recurrencia y potencial de memoria, y análisis supervisado con modelos de aprendizaje automático.
