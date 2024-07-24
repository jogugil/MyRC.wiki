<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
## La electroencefalografías
<a name="cap:apendice_bci"></a>

La electroencefalografía, desarrollada por Hans Berger en 1929, es una técnica que monitorea la actividad eléctrica del sistema nervioso central en tiempo real mediante electrodos ubicados en el cuero cabelludo. Estos electrodos registran las diferencias de potencial generadas por las células piramidales de la corteza cerebral, que actúan como pequeños dipolos eléctricos cuya polaridad varía según el tipo de impulso recibido, ya sea inhibitorio o excitatorio. El EEG amplifica y analiza estas diferencias de potencial, permitiendo estudiar la topografía, polaridad y variaciones espaciales y temporales de los campos eléctricos cerebrales.

Los **interfaces Cerebro-Computadora (BCI)** representan una tecnología innovadora que permite la comunicación directa entre el cerebro humano y dispositivos externos, como computadoras o prótesis. Estas interfaces son fundamentales en campos como la neurociencia, la rehabilitación y la ingeniería biomédica, y su desarrollo continuo está ampliando las posibilidades de interacción entre el cerebro y la tecnología. Existen diferentes tipos de electrodos según su colocación: Los electrodos pueden ser colocados en el cuero cabelludo (EEG estándar); en la superficie cortical (EEG cortical); o dentro del cerebro (EEG de profundidad).
 
<p align="center">
     <img src="https://github.com/user-attachments/assets/e5a916ab-49e4-4017-ad9d-4fd39b70547c" alt="Interfaces Cerebro-Computadora"  >
     <br><fcaption>Figura 1: Interfaces Cerebro-Computadora </fcaption>
 
</p>
### Electrodos de superficie

- **Localización**: Las señales EEG no invasivas se obtienen mediante electrodos de superficie que se colocan en el cuero cabelludo. Estos electrodos recogen las fluctuaciones de voltaje resultantes de la actividad neuronal en la corteza cerebral.
- **Tipo de Onda y función**: Capturan principalmente las ondas cerebrales de baja amplitud y alta frecuencia, como las ondas alfa, beta, theta y delta. Estas señales son útiles para aplicaciones como el control de dispositivos, neurofeedback y estudios de estados de alerta y sueño.

### Electrodos secos

- **Localización**: Se localizan en el cuero cabelludo, pero a diferencia de los electrodos de gel, los electrodos secos no requieren un medio conductor entre el electrodo y la piel. Recogen señales EEG similares a las de los electrodos de superficie tradicionales, aunque pueden tener mayor impedancia y ruido.
- **Tipo de Onda y función**: Capturan las mismas ondas cerebrales que los electrodos de superficie tradicionales, incluyendo las ondas alfa, beta, theta y delta. Son más convenientes y rápidos de usar, ya que no necesitan preparación previa. Sin embargo, la calidad de la señal puede ser inferior comparada con los electrodos con gel, lo cual puede limitar su uso. Los electrodos de gel son preferidos para estudios que requieren alta precisión. Por ejemplo en el estudio de enfermedades o detección de lesiones. Mientras que los secos son más convenientes para aplicaciones menos exigentes en términos de calidad de señal y sobre todo en entornos donde la rapidez es más primordial, como por ejemplo en urgencias.

## Otras Interfaces Cerebrales No Invasivas

Además de los electrodos de superficie, existen interfaces cerebrales no invasivas basadas en otras tecnologías:

### Magnetoencefalografía (MEG)

- **Localización**: La MEG mide los campos magnéticos producidos por la actividad neuronal. Utiliza sensores superconductores (SQUIDs) colocados cerca del cuero cabelludo.
- **Tipo de Onda y función**: La MEG es especialmente sensible a las ondas de rango alfa (8 - 13 Hz) y beta (13 - 30 Hz), proporcionándoles una resolución temporal y espacial superior. La MEG ofrece una excelente resolución temporal, siendo capaz de captar cambios en la actividad neuronal en milisegundos, y una buena resolución espacial, lo que permite localizar con precisión las fuentes de actividad cerebral. Son utilizados principalmente en estudios avanzados de neurociencia para localizar fuentes de actividad cerebral, mapear funciones cognitivas y/o estudiar procesos neuronales en tiempo real. Es ideal para la investigación de la función cortical y la dinámica neuronal en condiciones controladas.

### Potenciales evocados (EP)

- **Localización**: Los potenciales evocados son respuestas eléctricas generadas por el sistema nervioso central en respuesta a estímulos específicos, como visuales, auditivos o somatosensoriales. Los electrodos se colocan típicamente en el cuero cabelludo y otras partes según el estímulo a medir.
- **Tipo de Onda y función**: Se utilizan en diagnósticos clínicos para evaluar la función sensorial y cognitiva del cerebro, como en la evaluación de la visión, audición, y en la investigación de los procesos cognitivos. Son esenciales en neurología para la detección y seguimiento de enfermedades neurológicas y para estudiar la plasticidad cerebral y la conectividad funcional. Existen diferentes tipos según la naturaleza del evento de estudio: **potenciales Visuales Evocados (VEP)** se produce ante estímulos visuales, útiles en la evaluación de la función visual y los trastornos de la visión; **Potenciales Auditivos Evocados (AEP)** estímulos auditivos, utilizadas para evaluar la audición y el procesamiento auditivo; y **Potenciales Somatosensoriales Evocados (SEP)** estímulos táctiles o eléctricos, utilizados en la evaluación del sistema somatosensorial y en el diagnóstico de desórdenes neurológicos.

## Interfaces Cerebrales No Invasivas Basadas en Imagenología

Estas interfaces utilizan técnicas de imagen avanzada para medir la actividad cerebral de manera no invasiva. A diferencia de los métodos basados en electrodos, estas tecnologías proporcionan información indirecta sobre la actividad neuronal al observar cambios en el flujo sanguíneo o el metabolismo cerebral.

### Resonancia Magnética Funcional (fMRI)

- **Señal obtenida**: La fMRI mide los cambios en el flujo sanguíneo y la oxigenación en el cerebro, reflejando la actividad neuronal indirectamente.
- **Explicación**: Ofrece una excelente resolución espacial, lo que permite mapear áreas activas del cerebro con gran precisión. Es ampliamente usada en investigación cerebral y en estudios de localización de funciones cognitivas. Sin embargo, la resolución temporal es limitada y el equipo es costoso y voluminoso.

### Tomografía por Emisión de Positrones (PET)

- **Señal obtenida**: La PET mide la actividad metabólica del cerebro usando radioisótopos. Se inyecta un trazador radiactivo que emite positrones detectados por el escáner.
- **Explicación**: Es útil para investigar procesos metabólicos y la actividad cerebral en enfermedades neurodegenerativas. Ofrece una buena resolución espacial, pero la resolución temporal es baja y el uso de radiación limita su frecuencia de uso.

## Electrodos e Interfaces Cerebrales Invasivos

Por otro lado, los **electrodos invasivos** se implantan directamente en el cerebro y ofrecen una mayor resolución espacial y una mejor calidad de señal. Estos electrodos son utilizados en aplicaciones más especializadas, como la investigación neurocientífica avanzada y el control de prótesis neurales. Aunque proporcionan una mayor precisión, el procedimiento invasivo para implantarlos conlleva riesgos y limitaciones éticas, lo que restringe su uso en aplicaciones clínicas y cotidianas. Los principales tipos de electrodos invasivos incluyen:

### Electrodos intracorticales

Los microelectrodos implantados en el tejido cerebral permiten registrar la actividad eléctrica directamente desde neuronas individuales o pequeños grupos de neuronas en la corteza cerebral, proporcionando una resolución temporal y espacial muy alta. Para lograr esto, se implantan arrays de microelectrodos, como el Utah array, en áreas específicas de la corteza motora o sensorial. Estos electrodos intracorticales captan potenciales de acción y campos locales de múltiples neuronas, decodificando estas señales para controlar dispositivos externos. Esta técnica avanzada se utiliza principalmente en investigaciones neurocientíficas y en aplicaciones de interfaces cerebro-computadora (BCI), permitiendo a pacientes con parálisis restaurar funciones motoras. A través de la decodificación precisa de señales neuronales, los pacientes pueden controlar prótesis robóticas, mover cursores en pantallas de computadora y manejar otros dispositivos mediante el pensamiento, mejorando significativamente su calidad de vida.

### Electrocorticografía (ECoG)

La electrocorticografía (ECoG) mide los potenciales eléctricos directamente desde la superficie de la corteza cerebral. Para lograr esto, se colocan electrodos sobre la superficie del cerebro, debajo de la duramadre, mediante una cirugía craneal. Esta técnica proporciona una resolución mejor que la electroencefalografía (EEG) de superficie, pero es menos invasiva que los electrodos intracorticales. Los electrodos ECoG registran potenciales de campo locales, captando señales que luego se procesan para extraer comandos de control. La ECoG se utiliza en estudios prequirúrgicos para mapear funciones cerebrales antes de la cirugía de epilepsia, y en interfaces cerebro-computadora (BCI) para aplicaciones de control motor y comunicación en pacientes con parálisis. Estas interfaces permiten el control de dispositivos de asistencia, facilitando la comunicación y la rehabilitación neurocognitiva, con un menor riesgo quirúrgico en comparación con las BCIs intracorticales.

### Electrodos profundos (DBS, Deep Brain Stimulation)

La estimulación cerebral profunda (DBS) se utiliza principalmente para proporcionar estimulación eléctrica en áreas profundas del cerebro, como el tálamo, el núcleo subtalámico y el globo pálido, con el fin de tratar trastornos neurológicos como el Parkinson, el temblor esencial y la distonía. Aunque su función principal es la estimulación, algunos sistemas de DBS también tienen la capacidad de registrar la actividad neuronal en estas áreas profundas. Esto se logra mediante la implantación de electrodos en el cerebro a través de un procedimiento quirúrgico, que permite no solo la estimulación terapéutica sino también el registro de actividad neuronal. Estos registros pueden ayudar a investigar patrones de actividad cerebral y ajustar la estimulación terapéutica de manera más precisa. Además de su uso terapéutico para trastornos del movimiento, la capacidad de registrar señales neuronales mediante DBS contribuye a mejorar las estrategias de estimulación personalizada y fomenta el desarrollo de nuevas aplicaciones terapéuticas.


Cada tipo de interfaz y electrodo en los sistemas BCI, tanto no invasivos como invasivos, tiene ventajas y desventajas en términos de la señal obtenida, resolución espacial y temporal, costo y conveniencia. La elección del método depende del objetivo específico del estudio o aplicación, balanceando entre la necesidad de precisión y los riesgos asociados a los procedimientos invasivos.
