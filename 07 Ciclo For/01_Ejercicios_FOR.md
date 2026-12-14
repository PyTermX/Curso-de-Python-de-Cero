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
  <strong>Cinco ejercicios de práctica del ciclo for en Python, con soluciones propuestas explicadas paso a paso.</strong>
</p>

<!-- BADGES: edita el texto entre las barras (Etiqueta-Mensaje-Color). Guion bajo = espacio. -->
<p align="center">
  <img src="https://img.shields.io/badge/Lenguaje-Python-FFC928?style=flat-square&labelColor=151515" alt="Lenguaje: Python">
  <img src="https://img.shields.io/badge/Tema-Ciclo_for-E53935?style=flat-square&labelColor=151515" alt="Tema: ciclo for">
  <img src="https://img.shields.io/badge/Ejercicios-5-333333?style=flat-square&labelColor=151515" alt="Ejercicios: 5">
</p>

<p align="center">
  <a href="#ejercicio-1">Invitados</a> ·
  <a href="#ejercicio-2">Vocales</a> ·
  <a href="#ejercicio-3">Inventario</a> ·
  <a href="#ejercicio-4">Sin múltiplos de 3</a> ·
  <a href="#ejercicio-5">Ticket de compra</a>
</p>

# Ejercicios del ciclo `for` con soluciones

Cinco ejercicios para practicar lo visto sobre el ciclo `for`: recorrer listas y textos, acumuladores, `break`, `continue`, `range()`, `enumerate()` y `zip()`.

> [!NOTE]
> Intenta resolver cada ejercicio antes de abrir la solución. Son soluciones propuestas: la tuya no tiene que ser idéntica, solo debe entregar lo que pide el enunciado.

## Contenido

| # | Ejercicio | Practica |
|---:|---|---|
| 1 | [Lista de invitados](#ejercicio-1) | `for` sobre una lista, `enumerate()` |
| 2 | [Contador de vocales](#ejercicio-2) | `for` sobre un texto, acumulador, `in` |
| 3 | [Primer producto agotado](#ejercicio-3) | `zip()`, `break` |
| 4 | [Números sin múltiplos de 3](#ejercicio-4) | `range()`, `continue`, operador `%` |
| 5 | [Ticket de compra](#ejercicio-5) | `enumerate()` + `zip()`, acumulador, formato de números |

<a id="ejercicio-1"></a>

## 1. Lista de invitados

**Objetivo:** recorrer una lista y numerar sus elementos.

**Enunciado:** dada la lista `invitados = ["Ana", "Carlos", "Luis", "María"]`, mostrar un mensaje de bienvenida para cada invitado, numerado desde 1. Al final, mostrar cuántos invitados hay en total.

**Salida esperada**

```text
1. Bienvenido/a, Ana
2. Bienvenido/a, Carlos
3. Bienvenido/a, Luis
4. Bienvenido/a, María
Total de invitados: 4
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
invitados = ["Ana", "Carlos", "Luis", "María"]

for numero, invitado in enumerate(invitados, start=1):
    print(f"{numero}. Bienvenido/a, {invitado}")

print(f"Total de invitados: {len(invitados)}")
```

**Paso a paso**

1. `enumerate(invitados, start=1)` entrega pares `(número, invitado)`: `(1, "Ana")`, `(2, "Carlos")`, etc.
2. En cada vuelta, `numero` e `invitado` reciben los dos valores del par.
3. El `print()` final está fuera del ciclo (sin indentación), así que se ejecuta una sola vez.
4. `len(invitados)` devuelve la cantidad de elementos de la lista.

</details>

<a id="ejercicio-2"></a>

## 2. Contador de vocales

**Objetivo:** recorrer un texto letra por letra y usar un acumulador.

**Enunciado:** contar cuántas vocales tiene la frase `"Aprende Python con PyTermX"`, sin importar si están en mayúscula o en minúscula.

**Salida esperada**

```text
La frase tiene 6 vocales.
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
frase = "Aprende Python con PyTermX"
vocales = 0

for letra in frase.lower():
    if letra in "aeiou":
        vocales += 1

print(f"La frase tiene {vocales} vocales.")
```

**Paso a paso**

1. `vocales` empieza en `0`: es el acumulador.
2. `frase.lower()` convierte todo a minúsculas, así la `A` inicial también cuenta.
3. El `for` recorre el texto letra por letra (los espacios también son caracteres).
4. `letra in "aeiou"` es `True` solo si la letra es una vocal; en ese caso se suma 1.
5. Las vocales encontradas son: **a**, **e**, **e** (Aprende), **o** (Python), **o** (con) y **e** (PyTermX).

> [!TIP]
> Las vocales con tilde (`á`, `é`...) no están en `"aeiou"`. Si tu texto las tiene, usa `"aeiouáéíóú"`.

</details>

<a id="ejercicio-3"></a>

## 3. Primer producto agotado

**Objetivo:** recorrer dos listas a la vez y detener el ciclo al encontrar un valor.

**Enunciado:** dadas las listas `productos = ["pan", "leche", "huevos", "arroz", "café"]` y `existencias = [12, 5, 0, 8, 0]`, mostrar las existencias de cada producto hasta encontrar el primero que esté agotado (existencia `0`). En ese momento, informar cuál es y dejar de revisar.

**Salida esperada**

```text
pan: 12 disponibles
leche: 5 disponibles
Primer producto agotado: huevos
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
productos = ["pan", "leche", "huevos", "arroz", "café"]
existencias = [12, 5, 0, 8, 0]

for producto, cantidad in zip(productos, existencias):
    if cantidad == 0:
        print(f"Primer producto agotado: {producto}")
        break
    print(f"{producto}: {cantidad} disponibles")
```

**Paso a paso**

1. `zip()` une las listas por posición: `("pan", 12)`, `("leche", 5)`, `("huevos", 0)`...
2. Para `pan` y `leche` la condición es `False`, así que se imprimen sus existencias.
3. Con `huevos`, `cantidad == 0` es `True`: se muestra el mensaje y `break` termina el ciclo.
4. `arroz` y `café` nunca se revisan, aunque `café` también esté en `0`.

</details>

<a id="ejercicio-4"></a>

## 4. Números sin múltiplos de 3

**Objetivo:** usar `range()` y saltar valores con `continue`.

**Enunciado:** mostrar en una sola línea los números del 1 al 20, excepto los múltiplos de 3. Al final, mostrar la suma de los números que sí se mostraron.

**Salida esperada**

```text
1 2 4 5 7 8 10 11 13 14 16 17 19 20
La suma es: 147
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
suma = 0

for numero in range(1, 21):
    if numero % 3 == 0:
        continue
    print(numero, end=" ")
    suma += numero

print()
print(f"La suma es: {suma}")
```

**Paso a paso**

1. `range(1, 21)` genera los números del 1 al 20 (el 21 no se incluye).
2. `numero % 3` es el residuo de dividir entre 3. Si es `0`, el número es múltiplo de 3.
3. Con los múltiplos (3, 6, 9...), `continue` salta el resto de la vuelta: no se imprimen ni se suman.
4. `end=" "` hace que `print()` use un espacio en lugar de un salto de línea, así todo queda en una línea.
5. El `print()` vacío después del ciclo agrega el salto de línea antes de mostrar la suma.

</details>

<a id="ejercicio-5"></a>

## 5. Ticket de compra

**Objetivo:** combinar `enumerate()`, `zip()` y un acumulador para generar un ticket.

**Enunciado:** dadas tres listas con los productos, las cantidades y los precios unitarios, mostrar un ticket numerado con el subtotal de cada producto (cantidad × precio) y el total a pagar con dos decimales.

```python
productos = ["arroz", "leche", "pan"]
cantidades = [2, 3, 5]
precios = [25.0, 22.5, 4.0]
```

**Salida esperada**

```text
-------------------------
TICKET DE COMPRA
-------------------------
1. arroz x2 ----- > $50.00
2. leche x3 ----- > $67.50
3. pan x5 ----- > $20.00
-------------------------
TOTAL A PAGAR: $137.50
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
productos = ["arroz", "leche", "pan"]
cantidades = [2, 3, 5]
precios = [25.0, 22.5, 4.0]
total = 0

print("-" * 25)
print("TICKET DE COMPRA")
print("-" * 25)

for numero, (producto, cantidad, precio) in enumerate(zip(productos, cantidades, precios), start=1):
    subtotal = cantidad * precio
    total += subtotal
    print(f"{numero}. {producto} x{cantidad} ----- > ${subtotal:.2f}")

print("-" * 25)
print(f"TOTAL A PAGAR: ${total:.2f}")
```

**Paso a paso**

1. `zip()` une las tres listas por posición: `("arroz", 2, 25.0)`, `("leche", 3, 22.5)`, `("pan", 5, 4.0)`.
2. `enumerate(..., start=1)` numera cada grupo; `numero, (producto, cantidad, precio)` lo desempaqueta.
3. En cada vuelta se calcula el `subtotal` y se suma al acumulador `total`.
4. `:.2f` muestra el número con dos decimales: `67.5` se ve como `67.50`.

| Vuelta | Producto | Subtotal | `total` |
|---:|---|---:|---:|
| 1 | arroz | 50.00 | 50.00 |
| 2 | leche | 67.50 | 117.50 |
| 3 | pan | 20.00 | 137.50 |

</details>
