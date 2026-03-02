# Estrategia de Retención de Clientes: Análisis de Fuga (Telecom X) - Fase 2
## 1. Marco Estratégico
La finalidad de este ecosistema analítico es la construcción de un modelo de inteligencia artificial capaz de anticipar qué usuarios tienen una alta propensión a abandonar la compañía (churn). Más allá de la simple detección, el estudio se enfoca en desvelar las causas subyacentes de la deserción para fundamentar tácticas de fidelización proactivas.

## 2. Determinantes Críticos de Abandono
Tras el análisis profundo de la base de datos, se identificaron los siguientes impulsores como los principales catalizadores de la fuga:

Antigüedad Reducida (Tenure): Existe una correlación directa entre los clientes con menos de 12 meses de servicio y una mayor tasa de retiro.

Vulnerabilidad del Modelo "Mes a Mes": La carencia de cláusulas de permanencia o contratos de largo plazo eleva drásticamente la volatilidad del usuario.

El Paradox de la Fibra Óptica: A pesar de ser una tecnología superior, los suscriptores de fibra muestran una mayor tendencia al abandono, lo que sugiere posibles brechas en la estabilidad del servicio o una percepción desfavorable de la relación costo-beneficio.

Escasez de Servicios Complementarios: Los usuarios que no cuentan con Soporte Técnico o Seguridad Online carecen de "anclas" de retención, facilitando su salida.

## 3. Arquitectura del Flujo de Datos (Pipeline)
El desarrollo se consolidó a través de un ciclo de modelado integral:

Saneamiento de Datos: Procesos de limpieza, gestión de registros nulos y equilibrado de clases mediante la técnica de sobremuestreo sintético (SMOTE).

Ingeniería y Análisis de Atributos: Evaluación de dependencias y mitigación de la multicolinealidad a través del Fator de Inflación de la Varianza (VIF).

Modelado y Sintonía: Entrenamiento comparativo entre Regresión Logística y Bosques Aleatorios (Random Forest), optimizando el rendimiento vía GridSearchCV.

Auditoría de Desempeño: Contraste de métricas (Exactitud, Precisión, Sensibilidad, F1 y AUC-ROC) para la validación del modelo ganador según los intereses del negocio.

## 4. Refinamiento de Atributos: Decisiones Clave
Para garantizar la estabilidad matemática del algoritmo, se aplicaron filtros de redundancia mediante el VIF:

Segmentación de Conectividad: Se desglosó el tipo de internet en variables dummy, ya que la distinción entre "DSL" y "Fibra" aporta un valor predictivo superior a la simple posesión de acceso.

Depuración de Telefonía: Se eliminó la variable de servicio telefónico al detectarse una colinealidad perfecta con los indicadores de líneas múltiples.

Análisis de Cargos: Se descartó la facturación acumulada (Charges_Total) para evitar sesgos, conservando únicamente la facturación mensual como el termómetro más preciso del comportamiento financiero actual.

## 5. Evaluación de Desempeño y Veredicto
Aunque el algoritmo de Random Forest mostró mayor precisión global, la Regresión Logística resultó ser la herramienta más alineada con la necesidad operativa.

Métrica	Regresión Logística	Random Forest
Exactitud (Accuracy)	75,15%	77,33%
Precisión (Precision)	52,14%	56,61%
Sensibilidad (Recall)	78,25%	62,57%
F1-Score	62,58%	59,44%
AUC-ROC	83,36%	82,19%

Exportar a Hojas de cálculo

Justificación de Selección: Regresión Logística
En un entorno de retención, el objetivo primordial es maximizar la captura de clientes en riesgo (Alta Sensibilidad/Recall). Desde una perspectiva de costos, es menos perjudicial contactar a un cliente que no pensaba irse (Falso Positivo) que omitir a un usuario que efectivamente concretará su baja (Falso Negativo).

## 6. Hoja de Ruta Operativa (Recomendaciones)
Basándonos en la evidencia de los datos, se proponen las siguientes intervenciones:

Protocolo de Onboarding para Novatos: Establecer un seguimiento intensivo durante los primeros 12 meses de vida del cliente para reducir la vulnerabilidad inicial.

Incentivos a la Estabilidad Contractual: Promover la migración de planes mensuales a contratos de larga duración mediante beneficios exclusivos o bonificaciones de lealtad.

Auditoría Técnica de Fibra: Ejecutar diagnósticos preventivos y encuestas de satisfacción específicas para el segmento de fibra con el fin de corregir la alta tasa de deserción.

Estrategia de Venta Cruzada (Cross-selling): Fomentar la adopción de paquetes de Soporte y Seguridad para incrementar el valor percibido y fortalecer la dependencia positiva del usuario.

## 7. Ecosistema Tecnológico
Python como lenguaje núcleo.

Pandas: Gestión de estructuras de datos.

Scikit-learn: Motor de modelado, preprocesamiento y métricas.

Matplotlib & Seaborn: Capa de visualización analítica.

Statsmodels: Diagnóstico estadístico avanzado (VIF).
