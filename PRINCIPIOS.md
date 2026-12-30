# Principios RESTART

## Propósito

Los principios de RESTART establecen los criterios que orientan la identificación, documentación, evaluación y preservación del conocimiento.

No son reglas ligadas a una tecnología ni instrucciones para utilizar una herramienta determinada. Son fundamentos que permiten decidir qué conocimiento merece ser documentado y cuándo una solución puede considerarse suficientemente comprendida.

RESTART se apoya en dos principios esenciales. Los demás criterios de este documento desarrollan sus consecuencias prácticas.

## 1. Independencia tecnológica

**Ningún procedimiento debe depender de una implementación tecnológica particular para ser comprendido.**

El conocimiento debe describir qué problema se intenta resolver, cómo se aborda y por qué el procedimiento puede funcionar, sin quedar condicionado por un lenguaje de programación, una plataforma, un dispositivo o una herramienta específica.

Esto implica que:

- Los problemas deben describirse sin asumir una tecnología como punto de partida.
- Los modelos y procedimientos deben poder comprenderse por sí mismos.
- Las implementaciones concretas deben mantenerse separadas del conocimiento que representan.
- Cuando una tecnología sea necesaria para aplicar una solución, debe identificarse como un medio de implementación y no como parte inseparable del fundamento.
- Siempre que sea posible, un mismo procedimiento debe poder trasladarse a distintos entornos tecnológicos.

La independencia tecnológica no exige que toda solución pueda implementarse en cualquier entorno. Exige que sus fundamentos puedan comprenderse sin depender de uno en particular.

## 2. Verificabilidad

**Toda solución documentada debe incluir mecanismos que permitan comprobar su funcionamiento, identificar errores y reconocer sus limitaciones.**

No alcanza con describir una solución o afirmar que funciona. Debe ser posible evaluar sus resultados y determinar bajo qué condiciones son válidos.

Esto implica que:

- Deben definirse los resultados esperados.
- Deben indicarse las condiciones necesarias para aplicar el procedimiento.
- Deben contemplarse formas de comprobar que el resultado sea correcto.
- Deben identificarse errores posibles y, cuando corresponda, formas de detectarlos.
- Deben documentarse los límites conocidos y las situaciones en las que la solución puede dejar de ser válida.

Una solución no está completamente documentada si no es posible evaluar su funcionamiento.

## Principios derivados

Los siguientes criterios desarrollan los dos principios esenciales y orientan su aplicación en la documentación.

### 3. El problema antes que la solución

Toda documentación debe comenzar por definir con claridad el problema que busca resolver.

Antes de describir un procedimiento, es necesario comprender qué situación lo hace necesario, qué resultado se pretende alcanzar y cuáles son las condiciones relevantes.

Una solución sin un problema claramente definido pierde contexto y puede terminar aplicándose a situaciones para las que no fue pensada.

### 4. Separación entre conocimiento e implementación

El conocimiento que explica una solución debe distinguirse de las herramientas utilizadas para llevarla a la práctica.

Una implementación puede servir como ejemplo, referencia o adaptación concreta, pero no debe reemplazar la explicación del procedimiento.

El código, los comandos, las configuraciones y las instrucciones específicas de una plataforma pertenecen al nivel de implementación. Los fundamentos, modelos, reglas y pasos conceptuales pertenecen al conocimiento que RESTART busca preservar.

### 5. Claridad y comprensión

La documentación debe permitir que otra persona comprenda el contenido sin depender de explicaciones externas que no estén incluidas en ella.

Esto requiere:

- Utilizar términos de manera consistente.
- Explicar los conceptos necesarios para interpretar el procedimiento.
- Evitar ambigüedades que puedan producir resultados distintos.
- Distinguir los hechos conocidos de las suposiciones.
- Describir los pasos y sus relaciones de forma ordenada.

La finalidad no es solamente permitir que alguien repita una secuencia, sino que pueda entender qué está haciendo y por qué.

### 6. Condiciones y límites explícitos

Ninguna solución debe presentarse como universal si depende de condiciones particulares.

La documentación debe señalar los requisitos, supuestos, restricciones y límites conocidos que afectan su aplicación.

Cuando una condición no haya sido comprobada o exista incertidumbre, debe indicarse como tal. No se deben presentar suposiciones como hechos verificados.

### 7. Conocimiento revisable

El conocimiento documentado debe poder cuestionarse, corregirse y mejorarse.

RESTART no considera que una solución sea definitiva por el solo hecho de haber sido publicada. Nuevas pruebas, errores detectados o mejores procedimientos pueden justificar una revisión.

Las modificaciones deben conservar, cuando sea relevante, la explicación de qué cambió y por qué, para evitar que la evolución de una solución borre el razonamiento que la sostiene.

### 8. Utilidad más allá de su contexto original

El conocimiento debe documentarse de manera que pueda ser interpretado y evaluado en contextos distintos de aquel en el que fue producido.

Esto no significa ocultar su origen ni ignorar las condiciones particulares en las que fue desarrollado. Significa conservar suficiente información para que otras personas puedan determinar qué partes son aplicables, cuáles requieren adaptación y cuáles no corresponden a su situación.

## Cómo aplicar estos principios

Al documentar una solución en RESTART, conviene comprobar que:

1. El problema está definido y puede comprenderse sin conocer una implementación particular.
2. El procedimiento explica qué hacer y por qué.
3. Los conceptos, supuestos y condiciones necesarios están identificados.
4. La solución puede verificarse mediante resultados o criterios observables.
5. Los errores posibles y las limitaciones conocidas están documentados.
6. Las dependencias tecnológicas están separadas de los fundamentos del conocimiento.
7. El contenido puede revisarse y mejorarse sin perder su sentido.

Estos puntos funcionan como criterios de calidad para la documentación. No reemplazan los estándares específicos del proyecto, sino que establecen el fundamento sobre el que esos estándares deben construirse.

## Criterio fundamental

RESTART prioriza el conocimiento que puede comprenderse, evaluarse y conservar su utilidad frente al cambio tecnológico.

**Preservar una solución no es conservar la herramienta que la ejecuta. Es conservar el conocimiento necesario para volver a comprenderla, verificarla y construirla.**
