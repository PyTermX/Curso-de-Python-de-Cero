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
  <strong>Cinco ejercicios de práctica del ciclo while en Python, con soluciones propuestas explicadas paso a paso.</strong>
</p>

<!-- BADGES: edita el texto entre las barras (Etiqueta-Mensaje-Color). Guion bajo = espacio. -->
<p align="center">
  <img src="https://img.shields.io/badge/Lenguaje-Python-FFC928?style=flat-square&labelColor=151515" alt="Lenguaje: Python">
  <img src="https://img.shields.io/badge/Tema-Ciclo_while-E53935?style=flat-square&labelColor=151515" alt="Tema: ciclo while">
  <img src="https://img.shields.io/badge/Ejercicios-5-333333?style=flat-square&labelColor=151515" alt="Ejercicios: 5">
</p>

<p align="center">
  <a href="#ejercicio-1">Cuenta regresiva</a> ·
  <a href="#ejercicio-2">Contraseña</a> ·
  <a href="#ejercicio-3">Suma con centinela</a> ·
  <a href="#ejercicio-4">Menú de cajero</a> ·
  <a href="#ejercicio-5">Meta de ahorro</a>
</p>

# Ejercicios del ciclo `while` con soluciones

Cinco ejercicios para practicar lo visto sobre el ciclo `while`: contadores, acumuladores, límite de intentos, valores centinela, `while True`, `break` y `continue`.

> [!NOTE]
> Intenta resolver cada ejercicio antes de abrir la solución. Son soluciones propuestas: la tuya no tiene que ser idéntica, solo debe entregar lo que pide el enunciado.

## Contenido

| # | Ejercicio | Practica |
|---:|---|---|
| 1 | [Cuenta regresiva](#ejercicio-1) | Contador que disminuye, actualización de la condición |
| 2 | [Contraseña con intentos](#ejercicio-2) | Límite de repeticiones, `input()`, `break` |
| 3 | [Suma con valor centinela](#ejercicio-3) | Acumulador, condición de salida, `continue` |
| 4 | [Menú de cajero](#ejercicio-4) | `while True`, `if` / `elif`, `break` |
| 5 | [Meta de ahorro](#ejercicio-5) | Repetir sin saber cuántas veces, contador + acumulador |

<a id="ejercicio-1"></a>

## 1. Cuenta regresiva

**Objetivo:** usar un contador que disminuye en cada vuelta.

**Enunciado:** mostrar una cuenta regresiva del 5 al 1 y, al terminar, el mensaje `¡Despegue!`.

**Salida esperada**

```text
5
4
3
2
1
¡Despegue!
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
contador = 5

while contador > 0:
    print(contador)
    contador -= 1

print("¡Despegue!")
```

**Paso a paso**

1. `contador` empieza en `5`.
2. Mientras `contador > 0` sea `True`, se imprime y se resta 1 con `contador -= 1`.
3. Cuando `contador` llega a `0`, la condición `0 > 0` es `False` y el ciclo termina.
4. El `print()` final está fuera del ciclo, así que se ejecuta una sola vez.

> [!WARNING]
> Si olvidas `contador -= 1`, el contador nunca cambia y el ciclo se vuelve infinito. Detenlo con `Ctrl + C`.

</details>

<a id="ejercicio-2"></a>

## 2. Contraseña con intentos

**Objetivo:** repetir una acción con un número máximo de intentos.

**Enunciado:** pedir una contraseña al usuario hasta que escriba la correcta (`pytermx`), con un máximo de 3 intentos. Después de cada error, mostrar cuántos intentos quedan. Si se agotan, mostrar que la cuenta está bloqueada.

**Ejemplo de ejecución (acierta al tercer intento)**

```text
Contraseña: hola
Contraseña incorrecta. Intentos restantes: 2
Contraseña: python
Contraseña incorrecta. Intentos restantes: 1
Contraseña: pytermx
Acceso concedido.
```

**Ejemplo de ejecución (falla los tres intentos)**

```text
Contraseña: a
Contraseña incorrecta. Intentos restantes: 2
Contraseña: b
Contraseña incorrecta. Intentos restantes: 1
Contraseña: c
Contraseña incorrecta. Cuenta bloqueada.
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
contrasena_correcta = "pytermx"
intentos = 0

while intentos < 3:
    contrasena = input("Contraseña: ")
    intentos += 1

    if contrasena == contrasena_correcta:
        print("Acceso concedido.")
        break

    restantes = 3 - intentos
    if restantes > 0:
        print(f"Contraseña incorrecta. Intentos restantes: {restantes}")

if contrasena != contrasena_correcta:
    print("Contraseña incorrecta. Cuenta bloqueada.")
```

**Paso a paso**

1. `intentos` cuenta cuántas veces se ha pedido la contraseña.
2. La condición `intentos < 3` permite como máximo 3 vueltas.
3. Si la contraseña es correcta, se muestra el acceso y `break` termina el ciclo antes de tiempo.
4. Si es incorrecta, se calculan los intentos restantes y solo se muestran si queda alguno.
5. Al salir del ciclo, si la última contraseña escrita no es la correcta, significa que se agotaron los intentos.

</details>

<a id="ejercicio-3"></a>

## 3. Suma con valor centinela

**Objetivo:** repetir hasta que el usuario escriba un valor especial que indica el final.

**Enunciado:** pedir números al usuario y sumarlos hasta que escriba `0`. Los números negativos no se suman: se muestra un aviso y se pide el siguiente.

**Ejemplo de ejecución**

```text
Ingresa un número (0 para terminar): 10
Ingresa un número (0 para terminar): -4
Se ignoran los números negativos.
Ingresa un número (0 para terminar): 25
Ingresa un número (0 para terminar): 5
Ingresa un número (0 para terminar): 0
La suma de los números positivos es: 40
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
suma = 0
numero = None

while numero != 0:
    numero = int(input("Ingresa un número (0 para terminar): "))

    if numero < 0:
        print("Se ignoran los números negativos.")
        continue

    suma += numero

print(f"La suma de los números positivos es: {suma}")
```

**Paso a paso**

1. `numero` empieza en `None` para que la condición `numero != 0` sea `True` en la primera evaluación y el ciclo arranque.
2. En cada vuelta se pide un número y se convierte a entero con `int()`.
3. Si es negativo, `continue` salta la suma y vuelve a evaluar la condición.
4. Si es positivo, se suma al acumulador.
5. Cuando el usuario escribe `0`, se suma `0` (no cambia nada) y la condición `0 != 0` es `False`: el ciclo termina.

> [!TIP]
> Al `0` que marca el final se le llama **valor centinela**: no es un dato, es la señal de que el usuario terminó.

</details>

<a id="ejercicio-4"></a>

## 4. Menú de cajero

**Objetivo:** mostrar un menú que se repite hasta que el usuario elige salir.

**Enunciado:** simular un cajero con un saldo inicial de `$1000` y este menú: `1. Ver saldo`, `2. Depositar` y `3. Salir`. El menú se repite después de cada operación. Si la opción no existe, mostrar un mensaje de error.

**Ejemplo de ejecución**

```text
1. Ver saldo
2. Depositar
3. Salir
Elige una opción: 2
Cantidad a depositar: 500
Depósito realizado.

1. Ver saldo
2. Depositar
3. Salir
Elige una opción: 1
Tu saldo es: $1500

1. Ver saldo
2. Depositar
3. Salir
Elige una opción: 3
Hasta pronto.
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
saldo = 1000

while True:
    print("\n1. Ver saldo")
    print("2. Depositar")
    print("3. Salir")
    opcion = input("Elige una opción: ")

    if opcion == "1":
        print(f"Tu saldo es: ${saldo}")
    elif opcion == "2":
        deposito = int(input("Cantidad a depositar: "))
        saldo += deposito
        print("Depósito realizado.")
    elif opcion == "3":
        print("Hasta pronto.")
        break
    else:
        print("Opción no válida.")
```

**Paso a paso**

1. `while True` crea un ciclo que solo termina con `break`.
2. En cada vuelta se muestra el menú (`\n` agrega una línea en blanco para separar las vueltas).
3. La opción se compara como texto (`"1"`, `"2"`, `"3"`), porque `input()` siempre devuelve texto.
4. Con la opción 2, el depósito se suma al saldo, que se conserva entre vueltas.
5. Con la opción 3, `break` termina el ciclo. Cualquier otra opción muestra el error y el menú vuelve a aparecer.

</details>

<a id="ejercicio-5"></a>

## 5. Meta de ahorro

**Objetivo:** repetir una acción sin saber de antemano cuántas veces hará falta.

**Enunciado:** una persona ahorra `$400` cada semana y su meta es juntar `$2500`. Mostrar el ahorro acumulado semana por semana y, al final, en cuántas semanas alcanzó la meta.

**Salida esperada**

```text
Semana 1: $400
Semana 2: $800
Semana 3: $1200
Semana 4: $1600
Semana 5: $2000
Semana 6: $2400
Semana 7: $2800
Meta alcanzada en 7 semanas. Ahorro total: $2800
```

<details>
<summary><strong>Ver solución</strong></summary>

<br>

```python
meta = 2500
ahorro_semanal = 400
ahorro = 0
semanas = 0

while ahorro < meta:
    semanas += 1
    ahorro += ahorro_semanal
    print(f"Semana {semanas}: ${ahorro}")

print(f"Meta alcanzada en {semanas} semanas. Ahorro total: ${ahorro}")
```

**Paso a paso**

1. `ahorro` es el acumulador y `semanas` el contador; ambos empiezan en `0`.
2. Mientras el ahorro sea menor que la meta, se suma una semana y $400.
3. En la semana 6 el ahorro es $2400, todavía menor que $2500, así que el ciclo sigue.
4. En la semana 7 el ahorro llega a $2800; `2800 < 2500` es `False` y el ciclo termina.

> [!TIP]
> Este es el caso típico de `while`: el programa no sabe cuántas vueltas dará, solo sabe **cuándo debe parar**. Si cambias la meta o el ahorro semanal, el número de semanas se ajusta solo.

</details>
