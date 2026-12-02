# 📖 Qué se repite en los parciales teóricos

[← Guía de parciales](guiaParciales.md) · [Fotos clasificadas](indiceMasParciales.md) · [Patrones del práctico](patronPracticos.md)

La revisión anterior reunió **diez cuestionarios distintos** de diez preguntas. El 02/12/2026 se sumó una [hoja de la comisión S23, tema 1](teoriaRecibida/WhatsApp%20Image%202026-11-18%20at%2017.51.42.jpeg): contiene siete puntos y no tiene fecha de examen visible. La fecha del archivo indica recepción, no cuándo se rindió. Así, la comparación incluye **once hojas distintas**, sin contar los PDF de respuestas como exámenes adicionales. Las marcas manuscritas no son una corrección verificada.

La carpeta externa `E:\UTN\Paradigmas\Parcial_Teoria` también contiene diez fotos con otros nombres: nueve reproducen las imágenes ya inventariadas y la décima muestra nuevamente el teórico del 30/10/2025. Hay dos PDF resueltos y un cuestionario de 68 preguntas sobre POO/UML; son **material de apoyo**, no evidencia de 68 preguntas tomadas ni de 68 exámenes. Detalle en [material teórico recibido](indiceTeoricos.md).

**Para el examen de hoy, la prioridad propuesta es:** 1) binding, polimorfismo, herencia y mensajes; 2) colecciones y control en Smalltalk; 3) funcional y listas; 4) hechos, consultas y motor lógico. Hay que preparar los tres paradigmas: la hoja nueva combina los tres. La prioridad resume esta muestra y no predice las preguntas ni confirma el formato de hoy.

## 📝 Cómo preguntan

- En las diez hojas anteriores predominan definiciones, comparaciones y ejemplos. Algunas piden interpretar mensajes o indicar cómo obtener un resultado.
- La hoja S23 agrega selección de una o varias opciones, verdadero/falso con justificación de los falsos, completar, reescribir una función y desarrollar conceptos con ejemplos. La función impresa tiene detalles de notación y un caso base aparentemente inconsistente; no usarlos como sintaxis correcta sin revisarlos.
- En todos los casos conviene preparar **definición breve → ejemplo concreto → qué sucede y por qué**. Las hojas no confirman el formato ni las condiciones del examen actual.

## 🧩 POO y Smalltalk

| Familia recurrente | Qué preparar |
| --- | --- |
| Binding y búsqueda de métodos | Seguir desde la clase del receptor hasta encontrar el método; relacionarlo con polimorfismo. |
| Mensaje, método, clase e instancia | Definirlos y dar un ejemplo con receptor y selector. |
| Encapsulamiento | Explicar cómo consultar y modificar estado mediante el protocolo. |
| Herencia | Estructura/comportamiento, simple/múltiple, `self`/`super`, clase abstracta. |
| Bloques y recorridos | Interpretar `ifTrue:ifFalse:`, `whileTrue:`, `do:` y `to:do:`. |
| Colecciones y UML | `collect:`, `detect:ifNone:`, duplicados, ordenamiento, jerarquías y secuencias. |

Apoyo: [resumen de POO](../estudio/poo/resumen.md), [mensajes](../teoria/apuntes/02-smalltalk-mensajes-control-helper.md), [colecciones](../teoria/apuntes/05-colecciones-helper.md), [herencia](../teoria/apuntes/06-herencia-helper.md) y [UML](../teoria/apuntes/04-uml-helper.md), con sus referencias a los originales.

**Respuesta que conviene dominar:** el polimorfismo permite enviar el mismo mensaje a objetos que pueden responder de formas distintas. El binding dinámico selecciona el método en ejecución según el receptor; en Smalltalk se busca desde su clase y luego en las superclases. `self` mantiene el receptor; `super` también, pero inicia la búsqueda en la superclase de la clase donde está escrito el envío. El material distingue herencia simple, herencia de estructura total y comportamiento redefinible: [herencia](../teoria/apuntes/06-herencia-helper.md), pp. 10–13 para `self` y `super`.

Para colecciones, saber distinguir `do:` (recorre), `collect:` (transforma cada elemento), `select:` (conserva los que cumplen) y `detect:ifNone:` (busca uno y contempla que no aparezca). `to:do:` recorre un intervalo numérico, no es el mismo mensaje que `do:` enviado a una colección. Consultar [colecciones](../teoria/apuntes/05-colecciones-helper.md) y [mensajes y control](../teoria/apuntes/02-smalltalk-mensajes-control-helper.md).

## 🔁 Funcional

| Familia recurrente | Qué preparar |
| --- | --- |
| Funcional frente a imperativo | Variables como valores, funciones puras y transparencia referencial. |
| Script y tipos | Qué define un script; tipos concretos y genéricos/polimórficos. |
| Definiciones | Ecuaciones, patrones, guardas y auxiliares locales. |
| Reducción | Orden normal y aplicativo con un ejemplo pequeño. |
| Listas y funciones de alto orden | Cabeza/cola; explicar `map` y `filter` con ejemplos. |

Apoyo: [resumen funcional](../estudio/funcional/resumen.md), [introducción](../teoria/material/Clase8-Programaci%C3%B3n%20Funcional.pdf), pp. 3–11, y [continuación](../teoria/material/Clase8-Continuacion-Progr%20Func.pptx), diap. 3–6.

**Distinguir conocer de usar:** los teóricos preguntan `map` y `filter`; eso no elimina la restricción de funciones de alto orden que aparece en el material del práctico.

**Ejemplo rápido:** `map (*2) [1,2,3]` da `[2,4,6]`; `filter even [1,2,3]` da `[2]`. Una lista en Haskell tiene elementos de un mismo tipo. También hay que poder leer una función recursiva con caso vacío y `(x:xs)` y expresar su intención; la hoja S23 pide una forma alternativa para duplicar los elementos.

## 🔎 Lógica

| Familia recurrente | Qué preparar |
| --- | --- |
| Base de conocimiento | Hechos, reglas y significado de sus argumentos. |
| Consultas | Validación, búsqueda y variable anónima. |
| Unificación | Cómo se ligan variables y se conectan relaciones. |
| Motor de inferencias | Resolución y retroceso; por qué puede haber una, varias o ninguna respuesta. |
| Usos y rasgos del paradigma | Describir relaciones y objetivos; dar una aplicación y mencionar Prolog. |

Apoyo: [resumen lógico](../estudio/logica/resumen.md) y [teoría de la cátedra](../teoria/material/clase%209-%20PLogica.pdf), pp. 3–22.

**Ejemplo rápido:** con `padre(ana, luis).` y `padre(ana, sol).`, la consulta `?- padre(ana, X).` puede dar `X = luis` y, al pedir otra solución, `X = sol`. En `?- padre(ana, _).`, `_` ignora ese valor: no se presenta como una variable nombrada cuyos valores se enumeran. El motor busca mediante unificación y puede retroceder para explorar alternativas.

## ⚠️ Cuidado con las respuestas recibidas

Los PDF [Resuelto1](teoriaRecibida/Resuelto1.pdf) y [Resuelto2](teoriaRecibida/Resuelto2.pdf) no tienen corrección docente confirmada. Entre los problemas: Resuelto1, p. 2, presenta definiciones de reglas como si fueran consultas y, p. 4, tiene un ejemplo de inicialización Smalltalk con selector inconsistente; Resuelto2, p. 1, confunde heredar miembros privados de C++ con poder acceder directamente a ellos. Usarlos como guía de preguntas y contrastar las respuestas con las fuentes, no memorizarlos literalmente.

## ✏️ Cómo practicar las respuestas

Usar **definición breve → ejemplo concreto → explicación del resultado**. Si se pide comparar, explicitar el criterio y mostrar ambos casos.

Las familias se extrajeron de las fotos enlazadas en el [inventario](indiceMasParciales.md). Esta forma de repasar es una propuesta de estudio. En repaso activo, trabajar una pregunta por vez y controlar la respuesta con el material de la cátedra.
