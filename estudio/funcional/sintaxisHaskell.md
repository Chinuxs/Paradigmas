# 🧰 Funcional · Sintaxis y expresiones de Haskell

[← Tema](inicio.md) · [Teoría](teoria.md) · [Práctica](practica.md) · [Resumen](resumen.md) · [Listas recursivas](listasRecursivas.md)

> Caja de herramientas para resolver en papel. No alcanza con reconocer el algoritmo: también hay que saber escribir la expresión que construye su resultado. Esta guía complementa la cátedra con ejemplos de sintaxis estándar; no es una lista oficial ni exhaustiva de recursos permitidos.

## 1. Una expresión tiene un tipo y produce un valor

| Expresión | Tipo o significado |
| --- | --- |
| `3 + 2` | Entero en un contexto `Int`. |
| `x == 2` | `Bool`, si `x :: Int`. |
| `'a'` | `Char`. |
| `"a"` | `[Char]` (un elemento). |
| `pares xs` | `Int`, si la firma es `pares :: [Int] -> Int`. |
| `[pares xs, impares xs]` | `[Int]`, si ambas funciones devuelven `Int`. |

En Haskell los nombres de tipos concretos empiezan con mayúscula: `Int`, `Char`, `Bool`; `int` y `char` son variables de tipo. Los valores y nombres de funciones ordinarias empiezan con minúscula, por ejemplo `pares`; `True` y `False` son constructores de `Bool`. No confundir un valor de tipo `Int` con una lista de enteros.

## 2. Corchetes: construir listas con expresiones

Los corchetes no se limitan a valores escritos literalmente. Cada posición puede contener una expresión: un literal, una variable, una operación, una llamada a función o incluso otra lista. Todos los elementos deben tener un mismo tipo.

| Expresión | Resultado o tipo |
| --- | --- |
| `[]` | Lista vacía. |
| `[4]` | Lista de un elemento. |
| `[4,5]` | Lista de dos enteros. |
| `[x,y]` | Dos valores del mismo tipo. |
| `[2+3,4*2]` | `[5,8]`. |
| `[pares xs, impares xs]` | Dos conteos, de tipo `[Int]`. |
| `[[1,2],[3]]` | `[[Int]]`. |
| `['a','b']` | `"ab"`, de tipo `[Char]`. |
| `["a","b"]` | `[[Char]]`. |
| `[1,'a']` | Error de tipos: un entero y un carácter. |
| `[1,[2]]` | Error de tipos: un elemento escalar y una lista. |

Ejemplo independiente:

```haskell
doble :: Int -> Int
doble x = 2*x

cuadrado :: Int -> Int
cuadrado x = x*x

resultados :: Int -> [Int]
resultados x = [doble x, cuadrado x]
```

`resultados 3` devuelve `[6,9]`. No hace falta desarrollar una auxiliar para construir esta lista: los corchetes son sintaxis del lenguaje, no una llamada a una función de biblioteca.

## 3. Constructor, concatenación y asociatividad

```haskell
-- Tipos de los operadores del lenguaje:
(:)  :: a -> [a] -> [a]
(++) :: [a] -> [a] -> [a]
```

`:` agrega un elemento a una lista; `++` concatena dos listas. Si la consigna exige desarrollar la concatenación, usar una auxiliar recursiva propia.

| Expresión | Resultado |
| --- | --- |
| `4 : [5]` | `[4,5]` |
| `4 : 5 : []` | `[4,5]` |
| `4 : (5 : [])` | `[4,5]` |
| `4 : 5` | Error: el segundo operando no es una lista. |
| `[4] : [[5]]` | `[[4],[5]]` |
| `[4] ++ [5]` | `[4,5]` |
| `[4] : [5]` | Error: los tipos no coinciden. |
| `[4,5] : []` | `[[4,5]]` (lista anidada). |

El constructor `:` asocia hacia la derecha: `4 : 5 : []` significa `4 : (5 : [])`, no `(4 : 5) : []`.

Si `a` y `b` son enteros y `resto :: [Int]`, entonces `a : b : resto` agrega ambos al principio de la lista restante, en ese orden. No agrega una sublista. Esto permite construir dos resultados por cada paso recursivo sin concatenación.

## 4. Paréntesis, argumentos y patrones

| Escritura | Significado |
| --- | --- |
| `f x y` | Aplicar `f` a dos argumentos, de acuerdo con su firma. |
| `f (g x) y` | Primer argumento: resultado de `g x`; segundo: `y`. |
| `f g x y` | No significa lo anterior: se agrupa como `((f g) x) y`. |
| `f (x+1)` | Aplicar `f` al resultado de la suma. |
| `f x + 1` | Sumar uno al resultado de `f x`. |
| `(x,y)` | Tupla (no lista); sus posiciones pueden tener tipos distintos. |
| `[x,y]` | Lista de dos elementos del mismo tipo. |
| `(x:xs)` | En una cabecera, patrón de lista no vacía; la cola puede ser `[]`. |
| `(xs:xss)` | En una lista anidada, primera sublista y resto. |

La aplicación de funciones tiene mayor precedencia que los operadores infijos. La firma permite decidir cuántos argumentos recibe cada ecuación y llamada. Para nuestro estudio, mantener `x:xs` y `xs:xss` como convención de cátedra. `ys` sirve como segunda lista independiente.

## 5. Operadores que conviene reconocer

| Operador | Uso | Ejemplo |
| --- | --- | --- |
| `=` | Definir una ecuación, no comparar | `f x = x+1` |
| `==` | Igualdad | `x == 2` |
| `/=` | Desigualdad | `x /= 2` |
| `<`, `>`, `<=`, `>=` | Comparaciones de orden | `x >= 0` |
| `+`, `-`, `*` | Aritmética | `x + 1` |
| `mod` | Resto modular de enteros | ``x `mod` 2 == 0`` |
| `:` | Anteponer un elemento | `x : xs` |
| `++` | Concatenar listas (si se permite) | `xs ++ ys` |

En Haskell estándar la desigualdad se expresa con `/=`, no `!=` (este último no es el operador predefinido de desigualdad). `mod x 2` y ``x `mod` 2`` son aplicaciones equivalentes; las comillas invertidas permiten usar un nombre de función en posición infija. `MOD` no es el nombre de la función estándar.

Cero y los enteros negativos divisibles por dos son pares. ``x `mod` 2 /= 0`` es una condición de imparidad. Si se cuenta, sumar cero es innecesario: `0 + contar xs` equivale a `contar xs`.

## 6. Guardas, casos base y construcción del retorno

```haskell
contarPositivos :: [Int] -> Int
contarPositivos [] = 0
contarPositivos (x:xs)
    | x > 0 = 1 + contarPositivos xs
    | otherwise = contarPositivos xs

conservarPositivos :: [Int] -> [Int]
conservarPositivos [] = []
conservarPositivos (x:xs)
    | x > 0 = x : conservarPositivos xs
    | otherwise = conservarPositivos xs
```

Una guarda elige el resultado que aparece a la derecha de `=`; no colocar `=` al final de la cabecera si hay guardas. `otherwise` es el caso restante; `:` no es ELSE. Alinear guardas y respetar la indentación. El primer ejemplo retorna una cantidad y el segundo una lista, por eso sus casos base y construcciones difieren.

## 7. Cómo decidir qué escribir

| Necesidad | Expresión orientativa |
| --- | --- |
| Acumular una cantidad | `1 + funcion xs` |
| Descartar la cabeza | `funcion xs` |
| Conservar un elemento | `x : funcion xs` |
| Transformar un elemento | `auxiliar x : funcion xs` |
| Construir dos resultados | `[auxiliar1 xs, auxiliar2 xs]` |
| Añadir dos resultados al resto | `auxiliar1 xs : auxiliar2 xs : funcion xss` |
| Conservar una sublista | `xs : funcion xss` |
| Aplanar dos listas de resultados | `concatenar (auxiliar xs) (funcion xss)` |

Los fragmentos son esquemas: verificar tipos y pasar todos los parámetros extra exigidos por la firma.

## 8. Comprobación activa

Antes de mirar [Club 2025 en la guía de listas recursivas](listasRecursivas.md), intentar explicar qué devuelve `[doble 3, cuadrado 3]`, por qué `6 : 9` falla, cómo corregirlo con `:`, y qué diferencia hay entre `[6,9]` y `[[6,9]]`. Después construir dos resultados por sublista sin concatenar.

## 9. Qué está respaldado por la cátedra y qué es complementario

| Recurso | Evidencia revisada |
| --- | --- |
| Corchetes, lista vacía, unitaria y anidada | Práctica 7, diap. 24; continuación, diap. 3. |
| Constructor `:` con elemento a izquierda y lista a derecha | Práctica 7, diap. 25 (otras fórmulas de esa diapositiva mezclan notaciones). |
| Resultado de una auxiliar como elemento | Práctica 7, diap. 34: `longLisv2(xs:xss) = contar xs:longLisv2 xss`. |
| Conteo condicionado y guardas | Práctica 7, diap. 29 y 31. |
| Paridad mediante `mod` | Continuación, diap. 5 (notación normalizada en esta guía). |
| Listas con llamadas dentro de corchetes, encadenar dos constructores, desigualdad `/=` y reglas de precedencia | Sintaxis estándar de Haskell; no se localizaron esas formas exactas en las diapositivas revisadas ni confirmación docente específica. |

La práctica 7, diap. 8, excluye `map`, `filter`, `take` y `takeWhile`. No confundir esa restricción con prohibir corchetes o constructores del lenguaje; tampoco inferir que todo recurso válido esté confirmado para el examen. Para practicar en papel, priorizar `:` por su presencia directa en los ejemplos recursivos de la cátedra. Verificar cada consigna y no presentar una variante como solución oficial sin evidencia.


## 10. Operadores lógicos y validación de listas

| Expresión | Significado | Respaldo |
| --- | --- | --- |
| `a && b` | Ambas condiciones verdaderas (AND). | Práctica 7, diap. 21. |
| `a \|\| b` | Al menos una verdadera (OR). | Haskell estándar; sin ejemplo exacto localizado en las fuentes revisadas. |
| `not a` | Negar un booleano. | Haskell estándar; sin respaldo específico localizado. |
| `longitud xs > 0` | Lista no vacía, usando conteo propio. | Combinación de práctica 7, diap. 16 y 29. |
| `xs /= []` | Comparar con la lista vacía (elementos con igualdad definida). | Sintaxis estándar; sin ejemplo exacto localizado. |
| `not (null xs)` | Lista no vacía. | Predefinidas; sin respaldo específico localizado. |

Ejemplo independiente:

```haskell
entreValores :: Int -> Bool
entreValores x
    | x > 5 && x < 10 = True
    | otherwise = False
```

`&&` combina dos expresiones de tipo Bool: solo devuelve True cuando ambas son verdaderas. Los paréntesis alrededor de cada comparación son opcionales aquí. En una guarda con longitud par, agregar primero la condición `longitud xs > 0` evita calcular el promedio de una sublista vacía. El cero es par. No se encontró una recomendación docente explícita sobre cuál de estas formas de comprobar el vacío elegir; se prioriza el conteo propio y la comparación por estar enseñados.

## 11. División, tipos numéricos y conversiones

| Tipo / operador | Uso |
| --- | --- |
| `Int` | Enteros de precisión acotada; conteos y módulo. |
| `Integer` | Enteros de precisión arbitraria. |
| `Float` | Fraccionarios de precisión simple. |
| `Double` | Fraccionarios de mayor precisión. |
| `Long` | No es un tipo numérico estándar predefinido de Haskell. |
| `/` | División fraccionaria: `7 / 2` produce 3.5. |
| `div` | División entera: `div 7 2` produce 3. |
| `mod` | Resto modular de enteros. |
| `fromIntegral` | Conversión de un entero al tipo numérico requerido por el contexto. |

Ejemplo docente: [Práctica 7, diap. 21](../../practica/enunciados/Clase%207%20-%20Practica.pptx), calculadora con firma `calc :: String -> Float -> Float -> Float`. Usa `x / y` y controla `s == "/" && y == 0` mediante `error`. Respalda Float, división, && y control del divisor cero. La diap. 16 usa > y la 29 enseña conteo con Int. La continuación, diap. 5, enseña mod. No se localizaron fromIntegral ni div en los textos revisados de las cinco fuentes; tampoco una prohibición específica de estos dos nombres.

En Haskell estándar, declarar un retorno Float no convierte automáticamente los operandos Int de /. Si se permite fromIntegral, puede escribirse:

```haskell
dividir :: Int -> Int -> Float
dividir x y = fromIntegral x / fromIntegral y
```

Precondición: y distinto de cero. Esta alternativa es sintaxis estándar, no está confirmada específicamente por el docente. Si la consigna admite números (no obliga a Int), se puede evitar la conversión contando por separado con Int para mod y Float para /, y sumando una lista de Float. Ver [promedios y resolución del pizarrón](listasRecursivas.md#10-promedios-condicionados--laboratorio-07112025-s22). Si exige entrada Int, no cambiarla silenciosamente a Float: consultar criterio docente para la conversión.


## Fuentes y límites

- [Práctica 7](../../practica/enunciados/Clase%207%20-%20Practica.pptx), diap. 8, 16, 21, 24–25, 28–34: restricciones, patrones, recursión y conteo.
- [Continuación de Funcional](../../teoria/material/Clase8-Continuacion-Progr%20Func.pptx), diap. 3–5 y 14–16: listas, paridad, guardas y auxiliares.
- [Club 05/11/2025 S24, punto 2](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.52.jpeg): dos conteos por sublista, salida plana.
- [Revisión docente 13/11/2026](../../parciales/revisionParcial20261113.md): firmas completas.

La construcción de listas con expresiones, asociatividad, precedencia y desigualdad se explican como sintaxis estándar complementaria de Haskell; no se atribuyen literalmente a las diapositivas ni se presentan como confirmación docente de todos los recursos permitidos. Los ejemplos están razonados, no ejecutados en GHCi. El 11/12 se revisó el texto extraído de los dos PDF teóricos (Clase 7 2026 y Clase 8 Introducción), las tres presentaciones originales y la foto del pizarrón; no se hizo inspección visual completa de los PDF. Si falta acceso a un original o a imágenes necesarias, solicitar ese archivo antes de afirmar respaldo.
