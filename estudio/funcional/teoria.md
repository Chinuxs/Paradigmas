# 📖 Funcional · Entender antes de programar

[← Tema](inicio.md) · [Siguiente: resolver ejercicios →](practica.md)

⚡ [Resumen de teoría y práctica](resumen.md)

## 1. Una función recibe datos y produce un resultado

```haskell
doble :: Int -> Int
doble x = 2 * x
```

| Parte | Significado |
| --- | --- |
| `doble` | Nombre de la función. |
| `Int -> Int` | Recibe un entero y devuelve un entero. |
| `x` | Argumento; no se modifica durante esa llamada. |
| `2 * x` | Resultado que se calcula. |

`doble 4` vale `8`. Para estas funciones puras, la misma entrada produce el mismo resultado. **Transparencia referencial:** se puede reemplazar una expresión por su valor sin cambiar el resultado del programa.

## 2. Leer los tipos

| Tipo | Representa |
| --- | --- |
| `Int` | Un entero. |
| `Bool` | `True` o `False`. |
| `Char` | Un carácter, como `'a'`. |
| `[Char]` o `String` | Una lista de caracteres, como `"mar"`. |
| `[[Char]]` | Una lista de listas de caracteres, como `["mar","cielo"]`. |
| `[Int]` | Una lista de enteros. |
| `[[Int]]` | Una lista cuyas posiciones contienen listas de enteros. |
| `a` | Un tipo cualquiera; sus apariciones en la firma deben ser compatibles. |

```haskell
sumaDos :: Int -> Int -> Int
sumaDos x y = x + y
```

Un carácter usa comillas simples (`'a'`); una lista de caracteres usa dobles (`"a"`). `Char` e `Int` tienen inicial mayúscula; `char` e `int` son variables de tipo.

Se usa como `sumaDos 3 4`. Esta firma permite recibir los dos argumentos sucesivamente. La variante que recibe un par usa `(Int, Int) -> Int` y se llama con `(3, 4)`; conviene mantener una sola notación por función.

## 3. Guardas: decidir entre casos

```haskell
signo :: Int -> Int
signo x
    | x > 0     = 1
    | x == 0    = 0
    | otherwise = -1
```

Se elige la primera guarda verdadera. `otherwise` cubre lo que queda. `=` define; `==` compara. Todo lo que está a la derecha de `=` pertenece a la rama elegida; `:` construye listas, no representa un ELSE. Cuando hay guardas no se coloca `=` en la cabecera antes de ellas.

Una definición local con `where` permite darle nombre a un cálculo auxiliar:

```haskell
cuarta :: Int -> Int
cuarta x = cuadrado x * cuadrado x
    where
        cuadrado :: Int -> Int
        cuadrado n = n * n
```

**Evaluación:** para `doble (3 + 4)`, el orden aplicativo simplifica primero el argumento: `doble 7`. El orden normal sustituye primero la función: `2 * (3 + 4)`. En este ejemplo ambos llegan a `14`.

## 4. Una lista se separa en cabeza y cola

```text
[3, 7, 2] = 3 : [7, 2]
            x     xs
```

| Patrón | Qué reconoce |
| --- | --- |
| `[]` | Lista vacía. |
| `(x:xs)` | Lista no vacía: primer elemento y lista restante. |
| `(xs:xss)` | Mismo mecanismo; si es una lista de listas, `xs` es la primera sublista. |

Los nombres `x`, `xs` y `xss` son una convención. Lo que fija su significado es el tipo y la posición en el patrón. Para el parcial adoptamos `(x:xs)` en listas simples y `(xs:xss)` en listas anidadas, tal como la práctica 7 (diap. 24) y la continuación (diap. 3). `ys` puede distinguir una segunda lista independiente. No hay evidencia de que otros nombres se penalicen.

**Truco:** si la entrada es `[[1,2], [8], []]`, entonces `xs = [1,2]` y `xss = [[8], []]`.

## 5. Recursión: resolver una parte y seguir con el resto

```haskell
sumar :: [Int] -> Int
sumar [] = 0
sumar (x:xs) = x + sumar xs
```

- **Caso base:** lo que vale la función sin elementos por procesar.
- **Paso recursivo:** usar el primer elemento y resolver una entrada más pequeña.

```text
sumar [3,7]
= 3 + sumar [7]
= 3 + (7 + sumar [])
= 3 + (7 + 0)
= 10
```

La cola se achica en cada llamada hasta llegar a `[]`. Llamar otra vez con la lista completa no hace avanzar la resolución.

## 6. Construir una lista con `:`

```haskell
duplicar :: [Int] -> [Int]
duplicar [] = []
duplicar (x:xs) = (2 * x) : duplicar xs
```

`:` pone **un elemento** al principio de una lista. `duplicar [3,7]` produce `[6,14]`.

| Expresión | Resultado |
| --- | --- |
| `3 : [7,2]` | `[3,7,2]` |
| `[3] : [[7,2]]` | `[[3],[7,2]]` |
| `[3] ++ [7,2]` | `[3,7,2]` |

`++` concatena dos listas. Si una consigna exige implementar las auxiliares, desarrollar también la concatenación que necesites.

También se pueden construir listas con expresiones: `[x+1,x*2]` o `[doble x,doble (x+1)]`. Todos sus elementos deben tener el mismo tipo. `4 : 5 : []` equivale a `4 : (5 : [])` y a `[4,5]`. `4 : 5` es incorrecto porque el segundo operando no es una lista. La desigualdad estándar se escribe `/=`, no `!=`.

**[Sintaxis y expresiones de Haskell](sintaxisHaskell.md):** ejemplos de construcción, agrupación, operadores y respaldo de la cátedra, con límites explícitos.

## 7. Dos niveles de trabajo

Para obtener la longitud de cada sublista:

```text
[[3,7], [2], []] → [2,1,0]
      exterior: visita cada sublista
      auxiliar: cuenta dentro de esa sublista
```

La función exterior procesa `(xs:xss)`; la auxiliar procesa `(x:xs)`. Esta separación permite cambiar la tarea interior sin rehacer todo el recorrido.

## 8. Componer funciones con tipos compatibles

Si `auxiliar xs` devuelve `[Int]` y `aplanar xss` también, se pueden pasar ambas expresiones como argumentos a `concatenar (auxiliar xs) (aplanar xss)`. En cambio, `xs : resto` conserva el nivel anidado cuando `xs` es una sublista y `resto` una lista de listas. Si hay un argumento adicional `n`, mantenerlo en cada llamada según corresponda.

**[Guía ampliada de listas recursivas](listasRecursivas.md):** caracteres, guardas, concatenación propia, aplanamiento, filtrado y transformación con ejemplos y casos límite.

## 💡 Tres correcciones útiles del material

- Una lista es una secuencia: importa el orden y puede repetir elementos.
- La práctica 7, diap. 25, mezcla `:` y concatenación: en Haskell se distingue `elemento : lista` de `lista ++ lista`.
- La frase «no existen estructuras de control» se usa para destacar la recursión. En estos ejercicios usamos ecuaciones, patrones y guardas, en lugar de ciclos imperativos.

## ✅ Antes de avanzar

- [ ] Puedo leer una firma y decir qué entra y qué sale.
- [ ] Distingo `[]` de `[[]]`: cero sublistas frente a una sublista vacía.
- [ ] Puedo separar cabeza y cola en ambos niveles.
- [ ] Sé elegir un caso base: por ejemplo, `0` para una suma y `[]` para construir una lista.

## 📚 Fuentes

[Clase 7 de teoría](../../teoria/material/Clase%207%20-%20Paradigma%20Funcional%20-%202026.pdf), pp. 3–10; [introducción](../../teoria/material/Clase8-Programaci%C3%B3n%20Funcional.pdf), pp. 3–11; [práctica 7](../../practica/enunciados/Clase%207%20-%20Practica.pptx), diap. 24–34; [continuación](../../teoria/material/Clase8-Continuacion-Progr%20Func.pptx), diap. 3–16.

Ejemplos didácticos adaptados con notación consistente de Haskell; resultados seguidos en papel, sin ejecución en un intérprete.
