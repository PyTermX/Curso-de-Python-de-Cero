<!--
  BANNER: se genera desde una URL, no necesita archivos extra.
  Para editarlo cambia en la URL: text= (título), desc= (subtítulo), color= (fondo, hex sin #),
  fontColor= (color del texto, hex sin #) y height= (alto en píxeles).
  Usa %20 para los espacios. Si no quieres banner, borra este bloque <p>.
-->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=151515&height=220&section=header&text=PyTermX&fontSize=64&fontColor=FFC928&fontAlign=50&fontAlignY=42&desc=Aprende%2C%20practica%20y%20automatiza&descSize=26&descAlign=50&descAlignY=70" alt="PyTermX: Aprende, practica y automatiza" width="100%">
</p>

<p align="center">
  <strong>Ejercicios del ciclo for en Python explicados paso a paso: recorrer listas, break y continue, enumerate y zip, acumuladores y range().</strong>
</p>

<!-- BADGES: edita el texto entre las barras (Etiqueta-Mensaje-Color). Guion bajo = espacio. -->
<p align="center">
  <img src="https://img.shields.io/badge/Lenguaje-Python-FFC928?style=flat-square&labelColor=151515" alt="Lenguaje: Python">
  <img src="https://img.shields.io/badge/Tema-Ciclo_for-E53935?style=flat-square&labelColor=151515" alt="Tema: ciclo for">
  <img src="https://img.shields.io/badge/Ejercicios-5-333333?style=flat-square&labelColor=151515" alt="Ejercicios: 5">
</p>

<p align="center">
  <a href="#ejercicio-1">Recorrer una lista</a> ·
  <a href="#ejercicio-2">break y continue</a> ·
  <a href="#ejercicio-3">Lista de compras</a> ·
  <a href="#ejercicio-4">Sumar precios</a> ·
  <a href="#ejercicio-5">range()</a> ·
  <a href="#resumen">Resumen</a>
</p>

# Ciclo `for` en Python

El ciclo `for` recorre, uno por uno, los elementos de una secuencia (una lista, un texto, un `range()`, etc.). En cada vuelta, la variable del ciclo toma el valor del siguiente elemento y se ejecuta el bloque indentado. Cuando ya no quedan elementos, el ciclo termina.

```python
for elemento in secuencia:
    instrucciones
```

> [!NOTE]
> A diferencia de `while`, que se repite **mientras una condición sea verdadera**, `for` se repite **una vez por cada elemento** de la secuencia. No hace falta actualizar un contador a mano.

## Contenido

- [1. Recorrer una lista](#ejercicio-1)
- [2. Buscar y saltar elementos: break y continue](#ejercicio-2)
- [3. Lista de compras con while, enumerate y zip](#ejercicio-3)
- [4. Sumar precios con for y con range(len())](#ejercicio-4)
- [5. Contar con range()](#ejercicio-5)
- [Resumen](#resumen)

<a id="ejercicio-1"></a>

## 1. Recorrer una lista

```python
nombres = ["Ana", "Carlos", "Luis"]

for nombre in nombres:
    print("-"*10)
    print("Nombre encontrado: ")
    print(nombre)
    print("-"*10)
```

**Paso a paso**

1. `nombres` es una lista con tres elementos.
2. En la primera vuelta, `nombre` vale `"Ana"`; en la segunda, `"Carlos"`; en la tercera, `"Luis"`.
3. En cada vuelta se ejecutan las cuatro líneas indentadas. `"-"*10` repite el guion 10 veces para dibujar una línea separadora.
4. Después de `"Luis"` no quedan elementos y el ciclo termina.

**Salida**

```text
----------
Nombre encontrado: 
Ana
----------
----------
Nombre encontrado: 
Carlos
----------
----------
Nombre encontrado: 
Luis
----------
```

<a id="ejercicio-2"></a>

## 2. Buscar y saltar elementos: `break` y `continue`

```python
compras = ["arroz", "huevos", "crema", "harina", "leche", "pan"]

for producto in compras:
    if producto == "leche":
        print(f"Encontré {producto}")
        break


for producto in compras:
    if producto == "arroz":
        continue
    print(producto)
```

### Primer ciclo: `break`

1. Recorre la lista: `"arroz"`, `"huevos"`, `"crema"`, `"harina"`... ninguno es `"leche"`, así que no pasa nada.
2. Al llegar a `"leche"`, la condición es `True`: imprime `Encontré leche`.
3. `break` detiene el ciclo por completo. `"pan"` nunca se revisa.

### Segundo ciclo: `continue`

1. En la primera vuelta, `producto` es `"arroz"`: la condición es `True` y `continue` salta el resto de la vuelta, así que no se imprime.
2. En las demás vueltas la condición es `False`, se llega al `print()` y se muestra cada producto.

**Salida**

```text
Encontré leche
huevos
crema
harina
leche
pan
```

### Otro ejemplo de `continue`

```python
texto = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"

for letra in texto:
    if letra == "O":
        continue
    print(letra)
```

Un texto también es una secuencia: el `for` lo recorre letra por letra. Se imprimen todas las letras del abecedario excepto la `O`, una por línea.

> [!TIP]
> `break` termina **el ciclo**. `continue` termina solo **la vuelta actual** y pasa a la siguiente.

<a id="ejercicio-3"></a>

## 3. Lista de compras con `while`, `enumerate` y `zip`

```python
compras = []
precios = []
total = 0

while True:
    producto = input("Artículos comprados: ")
    precio = float(input("Precio del artículo: "))

    compras.append(producto)
    precios.append(precio)

    if len(compras) > 4:
        print("¡YA HEMOS COMPRADO LO SUFICIENTE!")
        break

print("-"*10)
print("LISTA DE LAS COMPRAS")
print("-"*10)

for a, (x, y) in enumerate(zip(precios, compras), start=1):
    print(f"{a}. {y} ----- > ${x}")
    total += x

print(f"EL TOTAL ES: {total}")
```

### Parte 1: capturar los datos con `while True`

1. Se crean dos listas vacías y un acumulador `total` en `0`.
2. `while True` es un ciclo que, por sí solo, nunca termina: la salida la decide el `break`.
3. En cada vuelta se pide un producto y su precio. `float()` convierte el texto en número decimal.
4. Cada dato se agrega a su lista con `append()`.
5. Cuando la lista tiene más de 4 elementos (es decir, 5), se muestra el mensaje y `break` termina el ciclo.

### Parte 2: mostrar la lista con `for`

1. `zip(precios, compras)` une las dos listas por posición: `(25.0, "arroz")`, `(15.5, "pan")`, etc.
2. `enumerate(..., start=1)` numera cada par empezando en 1.
3. `a, (x, y)` desempaqueta cada elemento: `a` es el número, `x` el precio y `y` el producto.
4. Se imprime cada línea y el precio se suma al acumulador con `total += x`.

**Ejemplo de ejecución** (entradas: arroz 25, pan 15.5, leche 30, huevos 40, crema 20)

```text
¡YA HEMOS COMPRADO LO SUFICIENTE!
----------
LISTA DE LAS COMPRAS
----------
1. arroz ----- > $25.0
2. pan ----- > $15.5
3. leche ----- > $30.0
4. huevos ----- > $40.0
5. crema ----- > $20.0
EL TOTAL ES: 130.5
```

> [!TIP]
> Con nombres descriptivos el ciclo se lee mejor: `for numero, (precio, producto) in enumerate(zip(precios, compras), start=1):`. Además, si el usuario escribe un precio que no es número, `float()` lanza un `ValueError`.

<a id="ejercicio-4"></a>

## 4. Sumar precios con `for` y con `range(len())`

```python
precios = [25, 40, 15, 80, 35]
total = 0

for precio in precios:
    total = total + precio

print(f"EL MONTO TOTAL ES DE: {total}")


for i in range(len(precios)):
    total = total + precios[i]

print(f"Este es el total, con range(): {total}")
```

### Primera forma: recorrer los valores

`total` funciona como **acumulador**: empieza en `0` y en cada vuelta se le suma el precio actual.

| Vuelta | `precio` | `total` |
|---:|---:|---:|
| 1 | 25 | 25 |
| 2 | 40 | 65 |
| 3 | 15 | 80 |
| 4 | 80 | 160 |
| 5 | 35 | 195 |

### Segunda forma: recorrer las posiciones

1. `len(precios)` es `5`, así que `range(5)` produce `0, 1, 2, 3, 4`.
2. `i` toma cada posición y `precios[i]` obtiene el valor de esa posición.
3. El resultado de la suma es el mismo que con la primera forma.

**Salida**

```text
EL MONTO TOTAL ES DE: 195
Este es el total, con range(): 390
```

> [!IMPORTANT]
> El segundo total da `390` y no `195` porque `total` no se reinicia antes del segundo ciclo: sigue sumando sobre el resultado anterior. Es un **error de lógica**: el programa no falla, pero el resultado es incorrecto. Se corrige con `total = 0` antes del segundo `for`.

<a id="ejercicio-5"></a>

## 5. Contar con `range()`

```python
for numero in range(5):
    print("Hola YT")

for numero in range(10, 15):
    print(numero)

for numero in range(0, 21, 5):
    print(numero)

for numero in range(10, 0):
    print(numero)
```

`range()` genera una secuencia de números enteros. El valor final **nunca se incluye**.

| Forma | Ejemplo | Números que genera |
|---|---|---|
| `range(fin)` | `range(5)` | `0, 1, 2, 3, 4` (5 vueltas: imprime "Hola YT" 5 veces) |
| `range(inicio, fin)` | `range(10, 15)` | `10, 11, 12, 13, 14` |
| `range(inicio, fin, paso)` | `range(0, 21, 5)` | `0, 5, 10, 15, 20` |
| `range(inicio, fin)` con inicio mayor | `range(10, 0)` | Ninguno: el ciclo no se ejecuta |
| `range(inicio, fin, -1)` | `range(10, 0, -1)` | `10, 9, 8, 7, 6, 5, 4, 3, 2, 1` |

**¿Por qué `range(10, 0)` no imprime nada?** Por defecto el paso es `1`, es decir, `range()` cuenta hacia arriba. Como 10 ya es mayor que 0, no hay ningún número que generar. Para contar hacia atrás hay que indicar un paso negativo:

```python
for numero in range(10, 0, -1):
    print(numero)
```

<a id="resumen"></a>

## Resumen

| Concepto | Qué hace |
|---|---|
| `for x in lista` | Repite el bloque una vez por cada elemento |
| `break` | Termina el ciclo por completo |
| `continue` | Salta al siguiente elemento |
| `range(inicio, fin, paso)` | Genera números enteros; `fin` no se incluye |
| `enumerate(secuencia, start=1)` | Numera los elementos mientras se recorren |
| `zip(lista1, lista2)` | Recorre dos listas a la vez, por posición |
| Acumulador (`total += x`) | Variable que va sumando en cada vuelta; se inicia en `0` antes del ciclo |

# Apoya el proyecto

Si te gusta el contenido:

Suscríbete al canal para no perderte los próximos tutoriales.
Deja un comentario si tienes dudas o sugerencias.
Comparte el video con alguien que también quiera aprender programación.

Mucha suerte a todos en el camino.





