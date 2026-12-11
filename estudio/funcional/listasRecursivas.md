# 🔁 Funcional · Filtrar, concatenar y transformar listas

[← Tema](inicio.md) · [Teoría](teoria.md) · [Práctica](practica.md) · [Resumen](resumen.md) · [Sintaxis](sintaxisHaskell.md)

> Guía de apoyo para el recuperatorio: elegir la forma del resultado, separar responsabilidades y combinar funciones recursivas sin depender de primitivas de procesamiento de listas. Las soluciones son propuestas de estudio, no soluciones oficiales.

## 1. Qué tipo de dato estoy manejando

| Tipo | Ejemplo | Significado |
| --- | --- | --- |
| `Char` | `'a'` | Un carácter. |
| `[Char]` o `String` | `"mar"` | Una lista de caracteres: `['m','a','r']`. |
| `[[Char]]` | `["mar","cielo"]` | Una lista de listas de caracteres. |
| `[Int]` | `[2,3,4]` | Una lista de enteros. |
| `[[Int]]` | `[[2,3],[4]]` | Una lista de listas de enteros. |

`'a'` es un elemento; `"a"` es una lista de un elemento. Escribir `Char` e `Int` con mayúscula inicial: `char` e `int` son variables de tipo, no esos tipos concretos.

### Notación de la cátedra

| Patrón | Cabeza | Cola |
| --- | --- | --- |
| `(x:xs)` en `[Int]` | `x :: Int` | `xs :: [Int]` |
| `(x:xs)` en `[Char]` | `x :: Char` | `xs :: [Char]` |
| `(xs:xss)` en `[[Int]]` | `xs :: [Int]` | `xss :: [[Int]]` |
| `(xs:xss)` en `[[Char]]` | `xs :: [Char]` | `xss :: [[Char]]` |

Para `["mar","cielo"]`, `xs = "mar"` y `xss = ["cielo"]`. Dentro de una auxiliar que recibe `"mar"`, `x = 'm'` y `xs = "ar"`. Las variables son locales a cada ecuación; se pueden reutilizar nombres en distintas funciones. Adoptar esta notación por su claridad y por ser la de la práctica 7, diap. 24, y continuación, diap. 3. Otros nombres son válidos en Haskell; no hay evidencia de una penalización docente por usarlos. `ys` distingue una segunda lista independiente (las diap. 25 y 4 usan nombres distintos para listas distintas).

## 2. Guardas: condición y resultado

```haskell
signo :: Int -> Int
signo x
    | x > 0     = 1
    | x == 0    = 0
    | otherwise = -1
```

La primera guarda verdadera selecciona toda la expresión a la derecha de `=`. Conceptualmente se parece a IF / ELSE IF / ELSE. `otherwise` cubre los casos restantes; `:` **no es ELSE**. No escribir `=` después de la cabecera si siguen guardas.

| Objetivo | Expresión típica en el recorrido de una lista |
| --- | --- |
| Descartar la cabeza | `funcion xs` |
| Conservar la cabeza | `x : funcion xs` |
| Transformar la cabeza | `transformar x : funcion xs` |

La recursividad continúa por la cola. Si la función recibe parámetros extra, deben conservarse o modificarse según la consigna en cada llamada. Por ejemplo, con `f :: [Int] -> Int -> [Int]`, las ecuaciones reciben `f [] n` y `f (x:xs) n`, y las llamadas recursivas pasan también `n`. Una firma con argumentos independientes usa flechas; una tupla usa paréntesis y coma, y no es intercambiable con la primera.

## 3. Construir o concatenar

```haskell
-- Firmas de los operadores de Haskell:
(:)  :: a -> [a] -> [a]
(++) :: [a] -> [a] -> [a]
```

| Expresión | Resultado |
| --- | --- |
| `2 : [3,4]` | `[2,3,4]` |
| `[2] : [[3,4]]` | `[[2],[3,4]]` |
| `[2] ++ [3,4]` | `[2,3,4]` |
| `[2] : [3,4]` | Error de tipos. |
| `'m' : "r"` | `"mr"` |
| `"cl" ++ "mr"` | `"clmr"` |

La práctica 7, diap. 25, mezcla la notación de los operadores; arriba se usa la sintaxis real de Haskell. `:` antepone un elemento; `++` une los contenidos de dos listas. Si se exige desarrollar auxiliares propias, reemplazar `++` por la siguiente función.

## 4. Concatenación recursiva propia

```haskell
concatenar :: [Int] -> [Int] -> [Int]
concatenar [] ys = ys
concatenar (x:xs) ys = x : concatenar xs ys
```

Se recorre únicamente la primera lista; la segunda permanece intacta. Cuando la primera queda vacía, la segunda es el resultado. No se necesitan casos base adicionales ni un recorrido simultáneo.

```text
concatenar [1,2] [3,4]
= 1 : concatenar [2] [3,4]
= 1 : (2 : concatenar [] [3,4])
= 1 : (2 : [3,4])
= [1,2,3,4]
```

| Entrada | Salida esperada |
| --- | --- |
| `concatenar [] [3,4]` | `[3,4]` |
| `concatenar [1,2] []` | `[1,2]` |
| `concatenar [] []` | `[]` |

La misma implementación puede tiparse para caracteres (`[Char] -> [Char] -> [Char]`) o de manera polimórfica (`[a] -> [a] -> [a]`). En los ejercicios siguientes se usan tipos concretos y nombres separados para facilitar la entrega en papel.

## 5. Aplanamiento simple

Entrada `[[Int]]`, salida `[Int]`. Conservar orden y repeticiones.

<details>
<summary>Ver variante con ++ (si está permitido)</summary>

```haskell
aplanarConOperador :: [[Int]] -> [Int]
aplanarConOperador [] = []
aplanarConOperador (xs:xss) = xs ++ aplanarConOperador xss
```

</details>

<details>
<summary>Ver resolución sin ++ ni concat</summary>

```haskell
aplanar :: [[Int]] -> [Int]
aplanar [] = []
aplanar (xs:xss) = concatenar xs (aplanar xss)
```

Usa `concatenar` de la sección anterior. La cabeza `xs` es `[Int]`; `xss` es `[[Int]]`; la llamada `aplanar xss` retorna `[Int]`. Por eso se pasa el resultado de la llamada como segundo argumento, entre paréntesis. No agregar otro `:` en la función exterior.

```text
aplanar [[1,2],[],[3]]
= concatenar [1,2] (aplanar [[],[3]])
= concatenar [1,2] (concatenar [] (aplanar [[3]]))
= concatenar [1,2] (concatenar [] (concatenar [3] []))
= [1,2,3]
```

</details>

Casos esperados: `aplanar [] = []`, `aplanar [[]] = []`, `aplanar [[1],[],[2,2]] = [1,2,2]`. Una sublista vacía no es la lista exterior vacía y no corta el recorrido. El único caso base de la función exterior es `[]`.

El ejercicio se usa como variante didáctica; el enunciado exacto del examen reciente no está disponible.

## 6. Filtrado y aplanamiento — Inmobiliaria, 29/11/2024 (S23)

[Foto original, punto 2](../../parciales/imagenesRecibidas/WhatsApp%20Image%202026-11-05%20at%2019.16.40.jpeg). Dada una lista de listas de letras, retornar una lista sin vocales. Ejemplo normalizado a sintaxis Haskell: `["cielo","playa","mar","sierras"]` → `"clplymrsrrs"`.

Primero resolver una sublista; después unir los resultados de todas. Usamos recursión explícita y evitamos `filter`, `concat` y `++` como entrenamiento, aunque esta hoja no expresa esa restricción. Se consideran las cinco vocales minúsculas del ejemplo; si se exigen mayúsculas o acentos, adaptar la condición según la consigna.

<details>
<summary>Ver resolución después de intentar</summary>

```haskell
quitarVocales :: [Char] -> [Char]
quitarVocales [] = []
quitarVocales (x:xs)
    | x == 'a' = quitarVocales xs
    | x == 'e' = quitarVocales xs
    | x == 'i' = quitarVocales xs
    | x == 'o' = quitarVocales xs
    | x == 'u' = quitarVocales xs
    | otherwise = x : quitarVocales xs

concatenarChar :: [Char] -> [Char] -> [Char]
concatenarChar [] ys = ys
concatenarChar (x:xs) ys = x : concatenarChar xs ys

sinVocales :: [[Char]] -> [Char]
sinVocales [] = []
sinVocales (xs:xss) =
    concatenarChar (quitarVocales xs) (sinVocales xss)
```

Para `["mar","cielo"]`, la primera auxiliar retorna `"mr"`, la llamada recursiva retorna `"cl"` y `concatenarChar "mr" "cl"` retorna `"mrcl"`. La función principal no necesita acceder a cada letra: delega esa responsabilidad.

</details>

| Entrada | Salida esperada |
| --- | --- |
| `[]` | `""` |
| `[""]` | `""` |
| `["aeiou","xyz"]` | `"xyz"` |
| `["m","", "ar"]` | `"mr"` |
| `["cielo","playa","mar","sierras"]` | `"clplymrsrrs"` |

## 7. Aplanamiento condicionado — variante de entrenamiento

Dada una lista de listas de enteros, devolver una lista simple con los números pares (no las sublistas de longitud par). Sin `filter`, `concat` ni `++`. Ejemplo: `[[1,2,3],[4,5,6],[7,8,9]]` → `[2,4,6,8]`.

<details>
<summary>Ver resolución después de intentar</summary>

```haskell
pares :: [Int] -> [Int]
pares [] = []
pares (x:xs)
    | x `mod` 2 == 0 = x : pares xs
    | otherwise = pares xs

aplanarPares :: [[Int]] -> [Int]
aplanarPares [] = []
aplanarPares (xs:xss) =
    concatenar (pares xs) (aplanarPares xss)
```

Reutiliza `concatenar` de la sección 4. El filtro interior cambia con respecto a las vocales, pero no el patrón exterior.

</details>

Casos esperados: `[[],[2,3],[]]` → `[2]`; `[[1,3],[5,7]]` → `[]`; `[[-4,-3,0],[2,5]]` → `[-4,0,2]`. El cero y los enteros negativos divisibles por dos también son pares.

## 8. Transformación de sublistas — Feria, 28/11/2025 (S23)

[Foto original, punto 2](../../parciales/imagenesRecibidas/WhatsApp%20Image%202026-11-05%20at%2019.16.41.jpeg). Recibir una lista de listas de enteros y un entero n. Incrementar cada entero en n **solo en las sublistas de cantidad par de elementos**; conservar las impares sin cambios. La hoja exige desarrollar las funciones utilizadas sin primitivas de Haskell. En la resolución usamos operadores básicos enseñados (`+`, `mod`, `==`, `:`) y auxiliares propias, no `length`, `map`, etc.

<details>
<summary>Ver resolución después de intentar</summary>

```haskell
longitudEnteros :: [Int] -> Int
longitudEnteros [] = 0
longitudEnteros (x:xs) = 1 + longitudEnteros xs

incrementar :: [Int] -> Int -> [Int]
incrementar [] n = []
incrementar (x:xs) n = (x+n) : incrementar xs n

incrementarSublistasPares :: [[Int]] -> Int -> [[Int]]
incrementarSublistasPares [] n = []
incrementarSublistasPares (xs:xss) n
    | longitudEnteros xs `mod` 2 == 0 =
        incrementar xs n : incrementarSublistasPares xss n
    | otherwise = xs : incrementarSublistasPares xss n
```

Acá la salida es `[[Int]]`. Una sublista es un elemento de la lista exterior; por eso se usa `:` directamente, sin concatenar. La condición evalúa la longitud, no la paridad de cada entero. Ambas guardas conservan una sublista. El argumento `n` debe recibirse y transmitirse en cada llamada.

</details>

| Entrada (lista y n) | Salida esperada |
| --- | --- |
| `[[3,1,2,7],[5,6],[1,2,3,4,5],[3,5,6]] 2` | `[[5,3,4,9],[7,8],[1,2,3,4,5],[3,5,6]]` |
| `[] 2` | `[]` |
| `[[],[1,2],[]] 2` | `[[],[3,4],[]]` |
| `[[1],[2,3,4]] 2` | `[[1],[2,3,4]]` |
| `[[1,2],[3]] (-1)` | `[[0,1],[3]]` |

Una lista de longitud cero es par, pero incrementar una lista vacía devuelve `[]` y conserva su lugar.

## 9. Dos resultados por sublista — Club, 05/11/2025 (S24)

[Foto original, punto 2](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.52.jpeg). Dada una lista de listas de enteros, devolver una lista con la cantidad de pares e impares de cada sublista. El ejemplo original determina el orden: primero pares, después impares, en una sola lista plana.

```text
Entrada: [[1,1,1,2,2],[3,5,5,8,8,8,8],[1],[2],
          [2,2,2,2,2],[9,1,2],[2,0,1,8],[3,1]]
Salida:  [2,3,4,3,0,1,1,0,5,0,1,2,3,1,0,2]
```

La hoja no explicita una prohibición de primitivas en este punto; se mantiene recursión propia como preparación. Una sublista vacía se interpreta como dos conteos iguales a cero; el ejemplo original no incluye este caso.

<details>
<summary>Ver resolución con concatenación propia después de intentar</summary>

```haskell
pares :: [Int] -> Int
pares [] = 0
pares (x:xs)
    | x `mod` 2 == 0 = 1 + pares xs
    | otherwise = pares xs

impares :: [Int] -> Int
impares [] = 0
impares (x:xs)
    | x `mod` 2 /= 0 = 1 + impares xs
    | otherwise = impares xs

conteos :: [[Int]] -> [Int]
conteos [] = []
conteos (xs:xss) =
    concatenar (pares xs : impares xs : []) (conteos xss)
```

Se reutiliza `concatenar` de la sección 4. Ambas funciones de conteo retornan `Int`, no `[Int]`. Por eso `pares xs : impares xs` no es una expresión bien tipada. En cambio, `pares xs : impares xs : []` construye una lista con los resultados de las dos funciones y equivale a `[pares xs, impares xs]`. El constructor asocia hacia la derecha. Ver [sintaxis y expresiones](sintaxisHaskell.md).

</details>

<details>
<summary>Ver alternativa sin concatenación</summary>

```haskell
conteosDirectos :: [[Int]] -> [Int]
conteosDirectos [] = []
conteosDirectos (xs:xss) = pares xs : impares xs : conteosDirectos xss
```

Usa las mismas auxiliares de conteo. El retorno recursivo ya es una lista de enteros; se anteponen dos elementos en ese orden, sin crear una sublista intermedia.

```text
conteosDirectos [[1,2,4],[3]]
= 2 : 1 : conteosDirectos [[3]]
= 2 : 1 : (0 : 1 : [])
= [2,1,0,1]
```

</details>

| Entrada | Salida esperada |
| --- | --- |
| `[]` | `[]` |
| `[[]]` | `[0,0]` |
| `[[],[2,3],[]]` | `[0,0,1,1,0,0]` |
| `[[2,4],[1,3]]` | `[2,0,0,2]` |
| `[[-2,-3,0]]` | `[2,1]` |

**Errores de práctica:** usar `!=` en lugar de `/=`; intentar unir dos enteros mediante un solo `:`; confundir dos conteos en una lista plana con una sublista. Sumar cero en la rama restante es válido pero redundante.

**Respaldo docente:** práctica 7, diap. 24 (listas), 25 (elemento a izquierda y lista a derecha), 29 y 31 (conteo), 34 (`contar xs : longLisv2 xss`); continuación, diap. 5 (paridad). Estas fuentes respaldan las herramientas básicas, pero no muestran literalmente las tres alternativas anteriores; son aplicaciones de sintaxis estándar, no una solución oficial ni una confirmación específica de aceptación docente. Como opción conservadora de estudio, priorizar el constructor `:` usado en los ejemplos recursivos de cátedra. No se ejecutó en GHCi.


## 10. Promedios condicionados — Laboratorio, 07/11/2025 (S22)

[Foto original, punto 2](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.52%20%281%29.jpeg). Devolver promedios de sublistas de números de longitud par. Mismo enunciado y ejemplo en [Clínica 17/11/2023](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.51%20%281%29.jpeg) y [Supermercado 28/11/2025](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.50%20%281%29.jpeg).

Entrada: `[[2,6],[3,8,2,28],[2,4,6],[4,8],[2,3,8,5,8,2]]`. Salida impresa: `[4,10.25,6,4.7]`. El último promedio exacto es 28/6; no se pide redondear. No hay prohibición expresa de primitivas en estos puntos.

### Resolución de clase: evidencia directa y límite

[Foto del pizarrón 10/11/2026](../../parciales/imagenesRecibidas/WhatsApp%20Image%202026-11-10%20at%2019.39.58.jpeg). Transcripción normalizada de la estrategia visible:

```haskell
fun1 :: [[Int]] -> [Float]
fun1 [] = []
fun1 (xs:xss)
    | cant xs `mod` 2 == 0 = (suma xs / cant xs) : fun1 xss
    | otherwise = fun1 xss

cant :: [Int] -> Int
cant [] = 0
cant (x:xs) = 1 + cant xs

suma :: [Int] -> Int
suma [] = 0
suma (x:xs) = x + suma xs
```

**Esta transcripción no compila como Haskell estándar:** / exige operandos fraccionarios, pero ambas auxiliares devuelven Int. Tampoco evita sublistas vacías. No usa fromIntegral. La estrategia conceptual es sumar, contar, comprobar longitud par y anteponer un solo promedio con :. No se necesita concatenar. No presentar esta foto como solución ejecutada ni afirmar que se haya confirmado la aceptación de una corrección determinada.

### Adaptaciones de estudio (no oficiales)

La guarda `(longitud xs > 0) && (longitud xs `mod` 2 == 0)` añade la protección de vacío, usando conteo propio, >, mod y &&. Mantener el patrón `(xs:xss)` y llamar con xss, no xxs. La consigna no indica qué hacer con sublistas vacías; descartarlas es un criterio de estudio para evitar dividir por cero.

<details>
<summary>Alternativa sin conversiones predefinidas, si la entrada admite Float</summary>

```haskell
longitud :: [Float] -> Int
longitud [] = 0
longitud (x:xs) = 1 + longitud xs

longitudDecimal :: [Float] -> Float
longitudDecimal [] = 0
longitudDecimal (x:xs) = 1 + longitudDecimal xs

sumador :: [Float] -> Float
sumador [] = 0
sumador (x:xs) = x + sumador xs

promedio :: [[Float]] -> [Float]
promedio [] = []
promedio (xs:xss)
    | (longitud xs > 0) && (longitud xs `mod` 2 == 0) =
        (sumador xs / longitudDecimal xs) : promedio xss
    | otherwise = promedio xss
```

Las dos longitudes sirven a propósitos diferentes: Int para mod y Float para /. Los literales del ejemplo se interpretan como Float por la firma. Esta adaptación usa recursos enseñados, pero no es la resolución de la cátedra ni una solución para una firma obligatoria [[Int]] -> [Float].

</details>

<details>
<summary>Alternativa si la entrada debe ser Int y se permite fromIntegral</summary>

Con las auxiliares Int de la foto, la expresión fraccionaria es `fromIntegral (suma xs) / fromIntegral (cant xs)`, conservando la firma original y agregando la condición de longitud positiva. La función estándar fromIntegral no tiene respaldo docente localizado. Consultar si la consigna exige desarrollar todas las funciones o prohíbe conversiones.

</details>

| Entrada | Salida esperada aproximada |
| --- | --- |
| `[]` | `[]` |
| `[[]]` | `[]` (criterio de estudio) |
| `[[0,0],[3]]` | `[0.0]` |
| `[[],[3,8,2,28],[2,4,6]]` | `[10.25]` |
| `[[-4,2],[2,6]]` | `[-1.0,4.0]` |

Respaldo: práctica 7 diap. 16, 21, 28 y 29; continuación diap. 5; foto de pizarrón. [Guía de sintaxis: operadores y división](sintaxisHaskell.md). Revisión estática; no se ejecutó en GHCi. Próxima variante: [Vehículos 11/12/2024](../../parciales/masParciales/WhatsApp%20Image%202026-11-11%20at%2015.35.59.jpeg), promedios mayores que un umbral (margen derecho recortado).


## 11. Cómo enganchar las auxiliares sin perderse

1. Leer la consigna y escribir entrada y salida, incluso el nivel de anidamiento.
2. Dar el tipo de cada función y el caso base.
3. Separar cabeza y cola; anotar sus tipos.
4. Resolver la cabeza (contar, filtrar, conservar, transformar).
5. Suponer que la llamada recursiva devuelve correctamente el resultado de la cola, según su firma.
6. Unir la cabeza procesada con ese resultado mediante el operador o auxiliar compatible.

| Resultado exterior | Construcción típica |
| --- | --- |
| Un número por sublista: `[Int]` | `contar xs : funcion xss` |
| Dos números por sublista: `[Int]` | `auxiliar1 xs : auxiliar2 xs : funcion xss` |
| Lista plana de todos los resultados interiores: `[Int]` o `[Char]` | `concatenar (auxiliar xs) (funcion xss)` |
| Lista de listas: conservar una sublista | `xs : funcion xss` |
| Lista de listas: transformar una sublista | `auxiliar xs : funcion xss` |
| Descartar una sublista | `funcion xss` |

Los fragmentos son esquemas; añadir parámetros extra en las llamadas cuando la firma los requiera. Si se combinan funciones, agrupar cada expresión que constituye un argumento. No confundir la cabeza exterior `xs` con una variable `x` que solo existe dentro de otra función.

### Controles antes de entregar

- [ ] Comparé la consigna original y las diapositivas pertinentes; distinguí convenciones docentes de requisitos confirmados.
- [ ] Declaré todas las firmas, incluso auxiliares, y respeté los patrones `(x:xs)` y `(xs:xss)`.
- [ ] Verifiqué la cantidad de argumentos de cada ecuación y llamada.
- [ ] Cada rama retorna el tipo pedido; elegí correctamente entre elemento, lista y lista de listas.
- [ ] Las guardas usan `| condicion = resultado`; `otherwise` no es `:`.
- [ ] La recursión avanza y contempla `[]`, `[[]]`, ninguna coincidencia y los demás límites relevantes.
- [ ] Respeté la restricción de funciones predefinidas del enunciado y puedo resolver una variante sin mirar la solución.

## 12. Fuentes y alcance

- [Práctica 7](../../practica/enunciados/Clase%207%20-%20Practica.pptx): diap. 8 (restricción de `map`, `filter`, `take`, `takeWhile`), 24–25 (listas y operaciones), 28–34 (recursión, parámetros, auxiliares).
- [Continuación de Funcional](../../teoria/material/Clase8-Continuacion-Progr%20Func.pptx): diap. 3–5 (listas, operaciones, paridad), 14–16 (recorrido exterior, guardas y auxiliares), 17 y 22 (selección de sublistas).
- [Revisión del práctico 13/11/2026](../../parciales/revisionParcial20261113.md): firmas de todas las funciones, incluidas las auxiliares.
- Fotos de Inmobiliaria, Feria, Club, Laboratorio y pizarrón enlazadas en las secciones correspondientes.

Los ejemplos y las trazas de esta guía son adaptaciones y propuestas de estudio contrastadas con las presentaciones y fotos originales consultadas. No se afirma que los nombres alternativos estén prohibidos, ni que `++` y `concat` estén expresamente prohibidos en todos los exámenes. El 11/12 se revisó el texto de los dos PDF teóricos, sin inspección visual completa de sus páginas. Resultados esperados revisados por razonamiento; no se ejecutó el código en GHCi.
