# Revisión del parcial práctico · 13/11/2026

[← Guía de parciales](guiaParciales.md) · [POO](../estudio/poo/practica.md) · [Funcional](../estudio/funcional/practica.md) · [Lógica](../estudio/logica/practica.md)

**Registro del 26/11/2026.** Revisión relatada por un integrante después de desaprobar el práctico, con fotos de sus respuestas y apuntes de un compañero que aprobó. No es una pauta oficial publicada ni una reconstrucción completa del examen. No se generaliza la experiencia al resto del equipo.

## Evidencia y criterios

| Paradigma | Observación | Procedencia |
| --- | --- | --- |
| Funcional | Los casos base de los ejercicios revisados estaban bien. Faltaban los tipos de todas las funciones, incluidas las auxiliares. | Corrección docente relatada y foto de la respuesta. |
| Lógica | Conservar los nombres completos de los argumentos según la base dada y escribir las variables completamente en mayúsculas. | Criterio comunicado durante la revisión; no consta como obligación general en las diapositivas. |
| Lógica | Distinguir la sintaxis de una regla de una consulta y elegir según la consigna. | Corrección del examen y material de teoría/práctica. |
| Lógica | Recibir un parámetro y devolver un valor mediante argumentos de una regla. | Consigna recordada por el integrante; práctica 8, diap. 27, incisos 3 y 5 como respaldo de la familia. |
| Lógica | Se marcaron comillas simples faltantes en el literal entre_rios. | Marca en la foto; motivo no consultado al docente. |
| POO | No se llegó a desarrollar casi nada. Las fotos de un compañero aprobado muestran una presentación abreviada con protocolo reutilizable. | Experiencia relatada y apuntes no oficiales; no prueba que cada línea sea correcta ni que se permita omitir métodos en cualquier consigna. |

## Funcional: entregar definiciones completas

La [teoría](../estudio/funcional/teoria.md) y la [receta](../estudio/funcional/practica.md) ya incluían firmas. La preparación práctica no las exigió sistemáticamente. Para el parcial, declarar **todas** antes de dar una función por terminada.

Ejemplo de las firmas correspondientes al ejercicio reconstruido de la foto (nombres normalizados):

```haskell
longitud :: [Int] -> Int
multiplicar :: [Int] -> Int
listasParesMultiplicadas :: [[Int]] -> [Int]
```

La foto muestra caso base 0 para longitud, 1 para producto y [] para el recorrido exterior. No se certifica el resto de la solución ni el enunciado completo. Una firma general como `[a] -> Int` es válida para longitud; en el examen conviene usar el tipo pedido y enseñado, sin confundir inferencia automática con presentación exigida. Revisar las restricciones de primitivas de cada hoja; si se exigen auxiliares propias, escribirlas con sus tipos. Pendientes de práctica: concatenación, promedios y variantes de entrada/salida.

## Lógica: reproducir la base y elegir el formato

La [práctica 8, diap. 18–20 y 22–27](../practica/enunciados/Clase%208%20-%20Practica.pptx) presenta variables con inicial mayúscula, predicados y constantes con minúscula, consultas y reglas; sus encabezados incluyen nombres como Cod y PrecioARS. Prolog admite esos nombres como variables y no exige que se llamen como los campos. **Para nuestra preparación del parcial**, por la revisión docente, conservar el nombre completo que figure en el encabezado, en mayúsculas, y no abreviarlo. Cuando se relacionen dos entidades distintas, distinguir variables sin confundir sus roles. Mantener el nombre y aridad de los predicados originales.

- Regla: `nombreRegla(ARGUMENTO) :- objetivo(ARGUMENTO).`
- Consulta directa: `?- objetivo(ARGUMENTO).`
- Consulta de una regla definida: `?- nombreRegla(ARGUMENTO).`

No anteponer `?-` a una definición con `:-`. Antes de escribir, decidir si solicitan definir una regla, consultar hechos/reglas existentes o imprimir explícitamente. No suponer que toda aparición de «mostrar» obliga a usar write: comprobar la consigna. La diap. 19 presenta write, read, == y \\==; practicar estos recursos y distinguirlos de =, =:= e is.

**Literales:** en Prolog estándar, `entre_rios` y `'entre_rios'` representan el mismo átomo. Las diap. 22 y 25 contienen átomos sin comillas (toyota, v001, etc.). La razón de la marca no está confirmada. Conservar exactamente la representación del enunciado; para el literal observado usar `'entre_rios'` como precaución. Las comillas simples son necesarias cuando el átomo no puede escribirse como identificador ordinario (p. ej., contiene espacios). No afirmar que todo átomo debe llevar comillas.

### Argumentos de entrada y salida

El integrante agregó que en el parcial también se pidió recibir un parámetro y devolver un valor. No se dispone del enunciado exacto de ese inciso. La práctica 8, diap. 27, confirma esta familia: el inciso 3 recibe código de vuelo y cantidad de pasajeros y retorna el total; el inciso 5 parte de un destino dado y muestra código, aerolínea y duración.

En Prolog, identificar qué argumentos llegan ligados desde la consulta y cuáles quedan como variables para obtener resultados por unificación. Si el resultado es aritmético, calcularlo con `is` una vez ligados los operandos. No confundir un parámetro recibido con `read`, ni un resultado obtenido por argumento con una impresión mediante `write`.

Ejemplo didáctico independiente (no reconstruye el examen):

```prolog
doble(NUMERO, RESULTADO) :-
    RESULTADO is NUMERO * 2.
```

Consulta: `?- doble(5, RESULTADO).` Resultado esperado: `RESULTADO = 10`. NUMERO llega ligado; RESULTADO se liga durante la ejecución. No hay una instrucción return; el resultado se expone como argumento. La regla usa is, por lo que esta modalidad requiere NUMERO ligado a un valor numérico.

Para cada ejercicio, anotar entradas, salidas y variables internas antes de escribir la cabeza; practicar la definición y una consulta con entradas concretas y salidas libres. Si el ejercicio recibe datos de la base, conservar sus nombres según el criterio de revisión.

## POO: método solicitado y aplicación, sin reescribir un sistema entero

Fuentes: [Remedio](../practica/helpers/clase-03-clases-aplicaciones-helper.md), [Farmacia](../practica/helpers/clase-04-colecciones-farmacia-helper.md), [Biblioteca](../teoria/apuntes/04-clase-biblioteca-helper.md), [práctica 5, diap. 4–12](../practica/enunciados/Clase%205%20%20-%20Practica.pptx) y [integrador aprobado](../trabajo-integrador/guiaIntegrador.md).

Los apuntes del compañero (Club/Jugador y Remedio/Farmacia) muestran que en el inciso I se implementa el método solicitado indicando su clase, y los incisos siguientes usan mensajes del protocolo. No se vuelven a escribir todos los accesores ni constructores. Es una estrategia de presentación, no un permiso general: si la consigna requiere clases o métodos, implementarlos; si se presupone el protocolo, explicitarlo brevemente y mantener nombres coherentes. No suponer que los apuntes del compañero son una solución oficial.

### Protocolo de una clase administradora

Ejemplos adaptados de Farmacia/Biblioteca; `coleccion` representa una variable de instancia inicializada con OrderedCollection new.

| Método de instancia | Cuerpo habitual |
| --- | --- |
| agregar: unObjeto | `coleccion add: unObjeto` |
| eliminar: unObjeto | `coleccion remove: unObjeto ifAbsent: [^nil]` |
| recuperar: i | `^coleccion at: i` |
| tamanio | `^coleccion size` |
| verTodos | `^coleccion` |
| esVacio | `^coleccion isEmpty` |
| existe: unObjeto | `^coleccion includes: unObjeto` |

La existencia por objeto no equivale a buscar por DNI/código. Si se pide buscar por atributo, comparar mediante el accesor; detect:ifNone: devuelve un objeto o la alternativa, no un booleano. No inventar un DNI como parámetro de existeParticipante si la consigna no lo establece; indicar la interpretación. Recuperar por posición usa at: (índices desde 1).

### Cinco patrones en papel

1. Identificar clase, lado de clase o instancia, selector, parámetros y retorno. Escribir el método pedido.
2. Crear una sola administradora, inicializar su colección, usar el constructor de los elementos y agregar:. Para ingreso por teclado usar Prompter prompt:, asNumber y [MessageBox confirm: '...'] whileTrue: [...], según la práctica 5 diap. 5.
3. Mostrar los datos solicitados y eliminar. El docente muestra el whileTrue: por índice (no incrementarlo al borrar); el integrador y los apuntes del compañero usan select: y luego do: sobre una selección separada. No borrar mientras se recorre la colección original.
4. Modificar solo los que cumplen: recorrido por índice/condición de la práctica 5 diap. 6; selección y recorrido como variante del compañero. Para porcentaje p usar `importe * (1 + (p / 100))`. Mostrar los datos requeridos en el orden pedido.
5. Diccionario: collect: → asSet → occurrencesOf: sobre la colección con repetidos → at:put:. Si piden mostrar, keysDo: y Transcript; si piden retornar desde un método, ^diccionario. No pasar un bloque como valor de put: cuando se requiere un número.

Control sintáctico: distinguir :=, = y ^; declarar temporales; respetar mayúsculas de clases y selectores (Prompter, Transcript, asNumber, whileTrue:, displayString); agrupar cálculos; convertir números al concatenar. No copiar el «etc.» de los apuntes si se piden todos los datos. Los patrones del integrador complementan los docentes, no los sustituyen. Revisar también trazas de self/super según el modelo.

## Cambio en la dinámica de estudio

La preparación anterior priorizó algoritmos y algunas variantes; se dieron temas por cubiertos sin contrastar forma, sintaxis y requisitos de entrega. Para cada ejercicio: abrir enunciado original y material docente pertinente; identificar requisito y formato; enseñar herramientas aún no vistas con un ejemplo distinto; dejar que el estudiante resuelva; corregir lógica **y** presentación; comprobar límites, tipos, nombres, retornos y condiciones. No adelantar soluciones ni dar un tema por terminado por acertar un ejercicio. Hacer una simulación completa en papel, con tiempo, una vez repasados los tres paradigmas.

Las fotos de la revisión y del compañero se consultaron en la conversación; no están incorporadas a este commit. Las fuentes enlazadas son las originales disponibles o helpers identificados como tales. Los ejemplos de esta nota no fueron ejecutados en los intérpretes.

## Evidencia complementaria recuperada el 27/11/2026

Se recibió una fotografía de la resolución corregida de Lógica de otro estudiante del mismo parcial (archivo original: `WhatsApp Image 2026-11-26 at 15.03.45.jpeg`; pendiente incorporar el JPEG al repositorio). En el inciso 1 se lee la observación docente «EL FILTRO ES EN CENTRO»: el estudiante había colocado `entre_rios` en el argumento de centro de `envio/4`, cuando corresponde a la provincia de `centro/3`. Esto confirma la importancia de respetar el significado y orden de los argumentos y relacionar ambos predicados. No se observa una corrección específica por ausencia de comillas en esa fotografía. No permite establecer que las comillas sean obligatorias ni que se acepten siempre sin ellas. En Prolog estándar ambos átomos son equivalentes; el enunciado original también los presenta sin comillas. Los incisos 2–5 tienen marcas de aprobación visibles, pero la fotografía no es una solución oficial ni garantiza que todos los selectores, argumentos o detalles de la presentación sean correctos. Usar únicamente como evidencia complementaria, no como sustituto de la consigna original o de la teoría docente.
