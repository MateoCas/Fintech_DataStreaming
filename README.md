# Estudio de Caso "Evaluación de una arquitectura de streaming de datos para la detección de anomalías financieras en tiempo real." 

## Planteamiento del Problema

### Contexto

*El sector Fintech ha transformado la manera en que se procesan las transacciones financieras a nivel global. Algunas plataformas de pago instantáneo como NPCI en India, Pix en Brasil o FedNow en Estados Unidos, procesan volúmenes de operaciones que se cuentan en miles de millones y que deben resolverse en ventanas de tiempo muy cortas(Meticulous Research, 2026) . En estos entornos, los estándares de latencia o espera para la autorización de una transacción suelen ser de cientos de milisegundos. Mientras tanto, el fraude financiero ha escalado hasta convertirse en una amenaza sistémica: las pérdidas anuales globales superan los 5 billones de dólares (Van et al., 2026a) , y el crecimiento exponencial de los pagos digitales ha ampliado la superficie de ataque para esquemas fraudulentos cada vez más sofisticados.
Las arquitecturas tradicionales de detección, basadas en reglas estáticas y procesamiento por lotes (batch), resultan inadecuadas para este escenario(Abbassi et al., 2025) . 
Los motores de reglas fijas y las auditorías retrospectivas no pueden identificar comportamientos fraudulentos de baja señal que evolucionan rápidamente, y el procesamiento batch introduce latencias que van desde minutos hasta horas, lo cual es incompatible con la ventana de decisión de los pagos instantáneos(Manne, 2026) . 
En contraste, las tecnologías de streaming como Apache Kafka o Flink y los modelos de aprendizaje automático adaptativo han demostrado capacidad para procesar flujos masivos de transacciones con latencias inferiores a los 100 milisegundos y tasas de detección superiores al 97% en condiciones controladas(Van et al., 2026b) 
*
### Identificación del problema  y formulación del problema
*A pesar de los avances descritos, persiste una brecha significativa entre el estado del arte académico y la implementación práctica en entornos Fintech reales. 
Por un lado, la investigación existente ha explorado abundantemente modelos de detección de anomalías desde Isolation Forests hasta redes neuronales de grafos y ha evaluado su precisión sobre datasets estáticos como IEEE-CIS o PaySim(Jahan Sarna et al., 2025a).

Por otro lado, los estudios que abordan la integración de estos modelos en arquitecturas de streaming end-to-end, con métricas de rendimiento operacional (latencia, throughput, estabilidad bajo concept drift), son menos frecuentes y rara vez se documentan con suficiente detalle como para ser replicados en un contexto de recursos limitados(J Kwesi et al., 2026).

 Una revisión sistemática reciente sobre IA para detección de fraude en redes financieras señala que, si bien existe una vasta literatura sobre técnicas de machine learning y deep learning aplicadas al fraude, muchos trabajos carecen de análisis en tiempo real y de validación en condiciones operativas realistas(Jahan Sarna et al., 2025b).
 Esta desconexión entre el modelado y la arquitectura de despliegue constituye la brecha central que motiva esta investigación.
 
La consecuencia práctica de esta brecha es doble. Primero, las Fintech que dependen de sistemas batch o de reglas estáticas enfrentan pérdidas financieras por fraudes que no se detectan a tiempo, así como sobrecostos operativos derivados de la revisión manual de falsos positivos(Patil & Patil, 2026) . Segundo, los equipos de ciencia de datos que intentan migrar hacia arquitecturas de streaming se enfrentan a decisiones de diseño (selección de herramientas de ingesta, estrategias de ventaneo, mecanismos de actualización del modelo) para las cuales la literatura ofrece poca orientación práctica basada en evidencia empírica de rendimiento.

La detección de fraude en streaming impone restricciones duales: bajísima latencia de respuesta y manejo de un desbalance de clases extremo, donde las transacciones fraudulentas representan menos del 0,1% del total(Yin et al., 2026) . A esto se suma el fenómeno del concept drift: los patrones de fraude evolucionan con el tiempo, lo que degrada modelos entrenados estáticamente y exige mecanismos de adaptación continua que pocos estudios evalúan en conjunto con las métricas de infraestructura.

¿Cómo diseñar y evaluar una arquitectura de procesamiento de datos en streaming que permita la detección de anomalías financieras en tiempo real, manteniendo niveles aceptables de latencia y precisión bajo condiciones de desbalance extremo de clases y evolución de patrones, en un caso de estudio representativo del sector Fintech?
*
##  Objetivo General
*Evaluar el desempeño de una arquitectura de procesamiento de datos en streaming para la detección de anomalías financieras en tiempo real, mediante un estudio de caso representativo del sector Fintech, con el fin de determinar su viabilidad técnica en términos de latencia, throughput y precisión bajo condiciones de desbalance extremo de clases y evolución de patrones*


## 📋 Objetivos Específicos
*Caracterizar el flujo de transacciones financieras y los requerimientos técnicos del caso de estudio (volumen, velocidad, variedad, desbalance de clases y patrones de concept drift), a partir de un conjunto de datos financiero público o sintético que simule las condiciones operativas de una Fintech.*

*Diseñar una arquitectura de referencia que integre componentes de ingesta (Apache Kafka), procesamiento en streaming (Spark Streaming o Flink) y un modelo de detección de anomalías, especificando las decisiones de diseño relacionadas con ventaneo, estrategia de actualización del modelo y manejo del desbalance de clases.*

*Implementar un prototipo funcional de la arquitectura diseñada sobre un repositorio de código versionado en GitHub, utilizando una base de datos en la nube para el almacenamiento de los resultados de detección y la simulación del flujo de transacciones en tiempo real. *

*Analizar las métricas de rendimiento del prototipo implementado (latencia de extremo a extremo, precisión, recall y tasa de falsos positivos) frente a un enfoque de procesamiento batch tradicional utilizado como línea base*

*Determinar la viabilidad técnica de la arquitectura evaluada, identificando sus limitaciones operativas y las condiciones bajo las cuales su implementación resulta recomendable en un contexto Fintech*
