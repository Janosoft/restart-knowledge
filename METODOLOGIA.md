# Metodología RESTART

## Cómo construir conocimiento que pueda sobrevivir a la tecnología

La metodología RESTART establece un proceso para identificar, comprender, documentar y verificar soluciones a problemas, procurando que el conocimiento obtenido pueda conservarse y aplicarse más allá de las herramientas utilizadas en un momento determinado.

No busca imponer una única forma de resolver todos los problemas ni convertir la documentación en un trámite. Proporciona un marco común para que el conocimiento sea comprensible, evaluable, reutilizable y susceptible de mejora.

## 1. Punto de partida: el problema

Toda documentación debe partir de un problema identificable. Antes de describir una solución, es necesario comprender qué situación se intenta resolver y por qué constituye un problema.

La descripción debe permitir reconocer:

- **Situación:** qué ocurre y en qué contexto.
- **Necesidad:** qué se busca conseguir o evitar.
- **Alcance:** qué aspectos forman parte del problema y cuáles quedan fuera.
- **Condiciones:** qué circunstancias, restricciones o recursos influyen en él.
- **Resultado esperado:** qué debería suceder para considerar que el problema fue resuelto.

El problema debe formularse sin presuponer una tecnología o una solución determinada. Si la descripción solamente tiene sentido dentro de una herramienta particular, probablemente se esté describiendo una implementación y no el problema que la origina.

## 2. Comprender y delimitar

Una vez identificado el problema, se deben estudiar sus características antes de proponer un procedimiento.

Esta etapa busca separar los hechos conocidos de las suposiciones, reconocer las variables relevantes y determinar qué información hace falta.

Cuando corresponda, se deben identificar:

- Los elementos que intervienen.
- Las relaciones entre esos elementos.
- Los datos de entrada y los resultados posibles.
- Las condiciones iniciales y finales.
- Las restricciones y los casos excepcionales.
- Los factores externos que pueden modificar el resultado.

No todos los problemas necesitan un modelo complejo. El nivel de detalle debe ser suficiente para explicar el comportamiento relevante, sin agregar estructuras que no aporten comprensión.

Las dudas, supuestos y aspectos todavía no comprobados deben quedar identificados como tales. No deben presentarse como hechos.

## 3. Identificar los fundamentos

Antes de documentar los pasos de una solución, se deben explicar los conceptos, reglas o relaciones que permiten comprender por qué podría funcionar.

Los fundamentos pueden provenir de distintas áreas del conocimiento: matemáticas, lógica, ciencias naturales, informática, organización, comunicación u otras disciplinas.

Esta etapa debe responder, en la medida en que corresponda:

- ¿Qué conceptos son necesarios para comprender el problema?
- ¿Qué reglas o propiedades intervienen?
- ¿Por qué esas reglas son aplicables en este contexto?
- ¿Qué condiciones deben cumplirse para que sean válidas?
- ¿Qué aspectos todavía dependen de una hipótesis o de evidencia insuficiente?

Los fundamentos no deben confundirse con los pasos operativos. Explicar por qué una solución funciona permite que otra persona pueda evaluarla, adaptarla o cuestionarla, en lugar de limitarse a repetirla.

## 4. Definir el enfoque de solución

Con el problema delimitado y sus fundamentos identificados, se puede establecer una estrategia para abordarlo.

El enfoque describe la idea general de la solución y la relación entre sus partes, sin comprometerse todavía con una implementación particular.

Cuando existan distintas alternativas razonables, es conveniente describirlas y comparar sus ventajas, desventajas, requisitos y limitaciones. La elección de un enfoque debe justificarse en función del problema y sus condiciones, no de la familiaridad con una herramienta.

Una solución no debe presentarse como universal si depende de condiciones específicas.

## 5. Describir el procedimiento

El procedimiento convierte el enfoque elegido en una secuencia ordenada de acciones o decisiones que permita alcanzar el resultado esperado.

Cada paso debe ser suficientemente claro para que pueda interpretarse sin depender de conocimientos implícitos sobre una implementación concreta.

Según la naturaleza del problema, el procedimiento puede incluir:

- Condiciones previas necesarias para comenzar.
- Datos o elementos requeridos.
- Acciones que deben realizarse.
- Decisiones y condiciones que modifican el recorrido.
- Resultados intermedios relevantes.
- Condiciones de finalización.
- Respuestas ante situaciones excepcionales.

Los pasos deben indicar qué se hace y, cuando sea necesario para comprender la solución, por qué se hace. No alcanza con enumerar instrucciones si el lector no puede interpretar su propósito.

El procedimiento debe evitar referencias innecesarias a marcas, productos, lenguajes, plataformas o herramientas. Si una herramienta es indispensable para un caso concreto, esa dependencia debe explicitarse y distinguirse del conocimiento general.

## 6. Expresar la lógica de manera independiente

Cuando la solución incluya una secuencia lógica, un algoritmo o un conjunto de decisiones, se debe procurar expresarlo mediante una representación que no dependa de un lenguaje de programación específico.

Puede utilizarse lenguaje natural estructurado, diagramas, tablas, modelos o pseudocódigo, según cuál permita comunicar mejor la idea.

La representación debe:

- Mantener correspondencia con el procedimiento explicado.
- Utilizar conceptos y operaciones definidos o comprensibles.
- Hacer visibles las decisiones, repeticiones y condiciones relevantes.
- Evitar detalles propios de una implementación cuando no aporten al razonamiento.
- Permitir que distintas personas puedan obtener interpretaciones compatibles.

El pseudocódigo no es código incompleto ni una versión simplificada de un lenguaje particular. Es una herramienta para expresar la lógica de una solución sin atarla a una sintaxis o plataforma.

## 7. Definir cómo verificar la solución

La verificación forma parte de la solución y no debe agregarse como una consideración secundaria.

Toda solución documentada debe establecer cómo determinar si cumple su propósito, bajo qué condiciones lo hace y qué señales permiten detectar resultados incorrectos.

La verificación debe considerar, cuando corresponda:

- **Criterios de aceptación:** qué condiciones debe cumplir un resultado correcto.
- **Casos normales:** situaciones representativas del uso esperado.
- **Casos límite:** valores o condiciones cercanos a los límites del problema.
- **Casos excepcionales:** situaciones que pueden provocar un resultado alternativo o impedir la ejecución del procedimiento.
- **Resultados observables:** qué puede comprobarse y cómo.
- **Errores:** qué fallas pueden ocurrir, cómo reconocerlas y qué información aportan.

Los ejemplos de prueba deben permitir comparar el resultado obtenido con uno esperado o con un criterio previamente definido. Siempre que sea posible, se deben incluir ejemplos que demuestren tanto el comportamiento correcto como las condiciones en las que la solución no puede garantizarlo.

No debe afirmarse que una solución está verificada si solamente fue descrita, implementada o ejecutada una vez sin criterios de evaluación.

## 8. Reconocer límites y condiciones de aplicación

Ninguna solución debe presentarse sin considerar el contexto en el que resulta válida.

La documentación debe señalar las restricciones conocidas y evitar promesas que la evidencia disponible no permita sostener.

Se deben registrar, cuando corresponda:

- Condiciones necesarias para aplicar el procedimiento.
- Situaciones que quedan fuera de su alcance.
- Riesgos o efectos no deseados.
- Casos en los que puede producir resultados incorrectos o insuficientes.
- Dependencias externas que no pueden controlarse.
- Aspectos pendientes de investigación o verificación.

Reconocer una limitación no invalida una solución. Permite utilizarla de manera responsable y evita que el conocimiento sea aplicado fuera de las condiciones para las que fue concebido.

## 9. Separar el conocimiento de sus implementaciones

Una vez documentados el problema, sus fundamentos, el enfoque, el procedimiento y su verificación, puede resultar útil mostrar cómo se lleva la solución a la práctica mediante una o más implementaciones.

Las implementaciones son ejemplos de aplicación del conocimiento, no su definición.

Cuando se incluyan, deben mantenerse diferenciadas del procedimiento abstracto y señalar:

- La tecnología, herramienta o entorno utilizado.
- Los requisitos específicos de esa implementación.
- Las decisiones que responden a particularidades tecnológicas.
- Las diferencias respecto del procedimiento general, si las hubiera.
- Cómo comprobar que la implementación respeta el comportamiento esperado.

Una implementación puede quedar obsoleta sin que el conocimiento que la fundamenta pierda validez. Por eso, los cambios tecnológicos no deberían obligar a reescribir la explicación conceptual si esta continúa siendo correcta.

## 10. Revisar y mejorar el conocimiento

La documentación debe poder evolucionar a medida que aparecen nuevas evidencias, se detectan errores o se desarrollan mejores enfoques.

La revisión debe comprobar tanto la calidad de la explicación como la validez de la solución. No se limita a corregir redacción o formato.

Una revisión puede identificar:

- Errores conceptuales o contradicciones.
- Supuestos que no fueron declarados.
- Pasos ambiguos o incompletos.
- Verificaciones insuficientes.
- Límites que no fueron considerados.
- Nuevas alternativas o mejoras.
- Información que perdió vigencia.

Los cambios relevantes deben poder rastrearse y comprenderse. Cuando una modificación altere las condiciones de validez o el comportamiento de una solución, debe quedar explícito qué cambió y por qué.

## 11. Registrar fuentes y nivel de certeza

El conocimiento documentado debe permitir distinguir entre hechos respaldados, conclusiones razonadas, experiencias observadas y propuestas todavía no verificadas.

Cuando una afirmación dependa de información externa, debe indicarse su fuente de manera que otra persona pueda localizarla y evaluar su confiabilidad. Si una fuente puede desaparecer o cambiar, conviene conservar los datos bibliográficos o contextuales necesarios para identificarla.

Cuando no exista una fuente verificable, debe indicarse si la afirmación surge de una deducción, una experiencia práctica o una hipótesis.

La ausencia de certeza no debe ocultarse. Debe documentarse para que futuras revisiones puedan confirmarla, corregirla o descartarla.

## 12. Criterio de finalización

Una documentación puede considerarse suficientemente desarrollada cuando un lector independiente puede:

1. Comprender qué problema se intenta resolver y cuál es su alcance.
2. Reconocer las condiciones y los elementos que intervienen.
3. Comprender los fundamentos de la solución.
4. Interpretar el enfoque y seguir el procedimiento sin depender de una implementación particular.
5. Determinar qué resultado se espera.
6. Verificar el comportamiento mediante criterios o casos definidos.
7. Reconocer las limitaciones y las condiciones en las que la solución deja de ser aplicable.

No todos los documentos tendrán el mismo nivel de profundidad. La complejidad y el riesgo del problema determinan cuánto detalle es necesario. Sin embargo, la claridad, la independencia tecnológica y la verificabilidad no deben sacrificarse por brevedad.

## 13. Un proceso adaptable, no una receta rígida

Las etapas descritas representan un recorrido de trabajo, no una secuencia obligatoria e inalterable.

Durante la investigación puede ser necesario volver a delimitar el problema, revisar un fundamento, modificar el enfoque o descubrir que la solución inicial no es válida. Ese recorrido forma parte del trabajo y debe considerarse una oportunidad para mejorar el conocimiento.

Algunos problemas requerirán modelos formales y verificaciones exhaustivas. Otros podrán documentarse de manera más sencilla. La metodología debe adaptarse a la naturaleza del problema sin perder sus objetivos centrales.

RESTART no busca que todos los documentos tengan una apariencia idéntica. Busca que todos permitan comprender el conocimiento que contienen y evaluar responsablemente su aplicación.

---

## Síntesis del proceso

**Identificar → Comprender → Fundamentar → Diseñar → Procedimentar → Expresar → Verificar → Delimitar → Implementar (si corresponde) → Revisar.**

El orden resume el recorrido habitual, pero no impide volver a etapas anteriores cuando la evidencia o el análisis lo requieran.

**En RESTART, una solución no se considera conocimiento preservado por el simple hecho de estar escrita. Debe poder comprenderse, ponerse a prueba, cuestionarse y volver a aplicarse.**
