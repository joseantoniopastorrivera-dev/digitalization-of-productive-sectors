---
title: "Clase inversa · UT04. Aplicación de la inteligencia artificial"
subtitle: "Digitalización aplicada a los sectores productivos · 2º DAM · IES Isidra de Guzmán"
author: "José Antonio Pastor Rivera"
date: "Diciembre de 2026"
---
<!-- markdownlint-disable-file MD025 -->

# 1. Resumen de la unidad

**Qué es la IA.** Disciplina de la informática que crea sistemas capaces de hacer tareas que normalmente requieren inteligencia humana: percibir, razonar, aprender e interactuar. Hitos: Turing (1950), Dartmouth (1956), ELIZA, sistemas expertos, Deep Blue (1997) y, en el siglo XXI, el aprendizaje profundo y la IA generativa. Vocabulario: **modelo** (transforma entradas en resultados), **LLM** (modelo de lenguaje de gran tamaño), **chatbot** (conversa), **asistente** (ayuda en tareas) y **agente** (encadena pasos y usa herramientas para cumplir un objetivo).

**Tipos de IA.** Un mismo sistema se clasifica con varios criterios a la vez. Por **capacidad**: estrecha (la única que existe hoy), general y superinteligencia (hipotéticas). Por **memoria**: reactiva o de memoria limitada. Por **técnica**: basada en reglas (simbólica), aprendizaje automático (ML), aprendizaje profundo (DL, redes neuronales de varias capas), aprendizaje por refuerzo (recompensas) e híbrida. Por **función**: clasificar, predecir, recomendar o generar. La **IA generativa** crea texto, imagen, audio, vídeo o código a partir de un **prompt**; un buen prompt indica objetivo, contexto, restricciones y formato, y la misma entrada puede dar respuestas distintas.

**IA y sectores.** Es una THD **transversal**: se combina con otras (sensores IoT que capturan datos, nube que los almacena, IA que predice). Ejemplos: riego de precisión (primario), mantenimiento predictivo (secundario), recomendaciones y diagnóstico por imagen (terciario). Todas las familias profesionales de FP tienen aplicaciones; en DAM, por ejemplo, una app que envía incidencias a un clasificador desplegado en la nube.

**Datos.** El **big data** gestiona grandes volúmenes de datos, la **minería de datos** descubre patrones en ellos y la **IA** usa esos patrones para generar una salida. Flujo: recoger → limpiar → explorar → entrenar → evaluar → desplegar → monitorizar. Aprendizaje supervisado (con etiquetas) y no supervisado (sin ellas).

**Regulación.** El **RGPD** exige base jurídica, limitación de la finalidad, minimización y seguridad. El **Reglamento europeo de IA (UE 2024/1689)** gradúa las obligaciones según el riesgo: prácticas prohibidas, sistemas de alto riesgo y deberes de transparencia. En propiedad intelectual, en España el autor es la persona física que crea la obra, por lo que hay que valorar la aportación humana.

**Ética.** Equidad (evitar sesgos), transparencia, privacidad y seguridad, y responsabilidad con supervisión humana.

**Lenguajes y uso.** Python (scikit-learn, PyTorch, TensorFlow), R, Java y Kotlin, JavaScript y TypeScript, y C++. La IA no es infalible: una **alucinación** parece creíble pero es falsa, así que hay que verificar fuentes, repetir cálculos y ejecutar el código generado.

\newpage

# 2. Dudas resueltas con IA

**IA utilizada:** Claude (Anthropic). Cada duda incluye el prompt exacto que usé y un resumen de la respuesta, que he contrastado con los apuntes de la unidad.

## Duda 1. ¿Un chatbot como ChatGPT es IA reactiva o de memoria limitada?

**Prompt:**

> Estoy estudiando los tipos de inteligencia artificial en 2º de DAM. Los apuntes clasifican la IA por memoria en «reactiva» (usa solo la información del momento) y «de memoria limitada» (usa también observaciones previas). ¿En cuál encaja un chatbot basado en un LLM, como ChatGPT o Claude? ¿Recordar la conversación significa que el modelo aprende mientras hablo con él? Responde en menos de 150 palabras y con un ejemplo.

**Respuesta (resumen):** Encaja en **memoria limitada**, porque cada respuesta tiene en cuenta los mensajes anteriores de la conversación, que se le vuelven a enviar como contexto. Pero eso **no es aprender**: los parámetros del modelo no cambian mientras hablas con él, y el contexto tiene un tamaño máximo. Si abres una conversación nueva, «olvida» la anterior salvo que la aplicación guarde notas aparte. Ejemplo: si le dices al principio que programas en Kotlin, te responderá en Kotlin durante esa conversación, pero no en otra.

## Duda 2. Si la minería de datos y el machine learning buscan patrones, ¿en qué se diferencian?

**Prompt:**

> En la unidad de IA de Digitalización (2º DAM) se dice que la minería de datos «extrae patrones» y que el aprendizaje automático «aprende patrones de los datos». Explícame la diferencia entre los dos con un ejemplo de una app de incidencias, y dime qué papel tiene el big data. Máximo 150 palabras.

**Respuesta (resumen):** La diferencia está en el **objetivo**. La minería de datos es un **proceso de análisis** para que una persona descubra conocimiento y decida (por ejemplo, descubrir que la versión 2.3 de la app concentra los errores de inicio de sesión). El machine learning es una **técnica** que construye un modelo capaz de **actuar sobre datos nuevos** (por ejemplo, predecir la categoría de un ticket que acaba de llegar). La minería a menudo usa algoritmos de ML, como el *clustering*, por eso se confunden. El big data es la **infraestructura** que permite almacenar y procesar todos esos tickets cuando son muchos, llegan rápido o tienen formatos variados.

## Duda 3. ¿Puedo usar en un proyecto el código que me genera una IA? ¿De quién es?

**Prompt:**

> Soy estudiante de DAM en España. Si una IA generativa me escribe una función en Java y la uso en mi proyecto, ¿de quién son los derechos de ese código? ¿Qué riesgos hay si el código se parece a código con licencia? Ten en cuenta la Ley de Propiedad Intelectual española. Responde en menos de 180 palabras y con pasos prácticos.

**Respuesta (resumen):** La Ley de Propiedad Intelectual (art. 5) considera autor a la **persona física** que crea la obra, así que un código generado sin aportación creativa humana puede no estar protegido; si yo lo diseño, lo modifico y lo integro, mi aportación sí cuenta. Las condiciones de uso de la herramienta suelen dejar el resultado al usuario, pero hay que leerlas. El riesgo principal es que el código **reproduzca fragmentos con licencia** (por ejemplo, GPL), que obligaría a cumplir esa licencia. Pasos prácticos: entender y revisar el código antes de usarlo, pasar los tests, comprobar las dependencias y sus licencias, y declarar el uso de IA cuando el centro o la empresa lo pidan.

## Duda 4. ¿Qué obligaciones del Reglamento de IA me afectan si integro una IA en una app?

**Prompt:**

> El Reglamento europeo de IA (UE 2024/1689) distingue obligaciones según el riesgo y el papel de cada uno. Si, como desarrollador de DAM, integro un chatbot de un proveedor externo en la app de atención al cliente de una empresa, ¿qué papel tendría la empresa y qué tendría que cumplir como mínimo? Explícalo en menos de 150 palabras, sin inventar artículos.

**Respuesta (resumen):** El proveedor del modelo es el **proveedor** del sistema y la empresa que lo usa en su app es el **responsable del despliegue**. Un chatbot de atención al cliente no suele ser de alto riesgo, pero tiene **obligaciones de transparencia** (art. 50): los usuarios deben saber que hablan con una IA, y los contenidos sintéticos que puedan confundirse con reales (*deepfakes*) deben indicarse como tales. Además sigue aplicándose el RGPD si el chatbot trata datos personales. Si el sistema se usara para decisiones sensibles, como seleccionar personal o conceder créditos, podría ser de alto riesgo y las obligaciones serían mucho mayores.

\newpage

# 3. Lo que no me ha quedado claro y quiero profundizar en clase

1. **Las diapositivas de la clasificación de tipos de IA (apartado 4.2) y las tablas de familias profesionales (4.4)** son imágenes y en la presentación no se ve su contenido. Me gustaría repasarlas en clase, sobre todo cómo se relacionan la clasificación por capacidad y por técnica.
2. **La frontera entre IA estrecha e IA general.** Los LLM actuales escriben, traducen, programan y resumen. ¿Por qué se siguen considerando IA estrecha y no general? ¿Qué le falta a un modelo para ser IA general?
3. **Cómo se sabe si un sistema es de alto riesgo según el Reglamento de IA**, con ejemplos de apps que podríamos desarrollar en DAM, y qué cambia para el desarrollador en ese caso.
4. **Cómo se evalúa un modelo de IA en la práctica.** Los apuntes dicen que hay que reservar ejemplos para evaluar, pero no qué medidas se usan (porcentaje de aciertos, errores por categoría…) ni cuándo un resultado es «suficientemente bueno».
5. **El aprendizaje por refuerzo**: me gustaría ver un ejemplo real y en qué se diferencia del aprendizaje supervisado.
