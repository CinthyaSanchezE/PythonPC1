# PythonPC1
Solucionario Clase 1 - Datux
# EJERCICIO MÓDULO 1
# NOMBRE COMPLETO: Cinthya Sanchez
# FECHA: 12/09/2025


### TEMA: VARIABLES
# PROBLEMA 1: Escribir un programa que solicite su nombre de usuario por consola y después de que el usuario lo introduzca muestre por pantalla la cadena “¡Hola <nombre>!”, donde <nombre> es el nombre que el usuario haya introducido.
nombre = input("Por favor, introduce tu nombre de usuario: ")
print(f"¡Hola {nombre}!")

# PROBLEMA 2: En los Estados Unidos, se acostumbra dejar una propina a su mesero después de cenar en un restaurante, generalmente una cantidad igual al 15% o más del costo de su comida. Escriba un programa que pregunte al usuario cuánto fue su consumo en el restaurante y que porcentaje de propina desea dejar al mesero. Su programa debe devolver la cantidad de dinero a dejar como propina.
consumo = float(input("Hola Srta ¿Cuál fue el costo de su comida? "))
porcentaje_propina = float(input("¿Qué porcentaje de propina desea dejar?: "))
if porcentaje_propina < 15:
    respuesta = input("Disculpe, el porcentaje de la propina no puede ser menor que el 15%. ¿Desea dejar propina? (si/no): ").strip().lower()
    if respuesta == "no":
        print("Gracias por su visita. la esperamos pronto")
    elif respuesta == "si":
        porcentaje_propina = float(input("¿Qué porcentaje de propina desea dejar?: "))
        propina = consumo * (porcentaje_propina / 100)
        print(f"La cantidad de dinero a dejar como propina es: ${propina:.2f}")
    else:
        print("Por favor, responda con 'si' o 'no'.")
else:
    propina = consumo * (porcentaje_propina / 100)
    print(f"La cantidad de dinero a dejar como propina es: ${propina:.2f}")

# PROBLEMA 3: Una juguetería tiene mucho éxito en dos de sus productos: payasos y muñecas. Suele hacer venta por correo y la empresa de logística les cobra por peso de cada paquete así que deben calcular el peso de los payasos y muñecas que saldrán en cada paquete a demanda. Cada payaso pesa 112 g y cada muñeca 75 g. Escribir un programa que lea el número de payasos y muñecas vendidos en el último pedido y calcule el peso total del paquete que será enviado.
Titulo_pedido = "CÁLCULO DEL PESO TOTAL DEL PAQUETE A ENVIAR. PEDIDO 123:"
print(Titulo_pedido)
num_payasos = int(input("Por favor ingrese el número de payasos vendidos: "))
num_munecas = int(input("Ahora ingrese el número de muñecas vendidas: "))
peso_payaso = 112  # en gramos
peso_muneca = 75   # en gramos
peso_total = (num_payasos * peso_payaso) + (num_munecas * peso_muneca)
print(f"El peso total del paquete que será enviado es: {peso_total} gramos")

# PROBLEMA 4: Escribir un programa que lea un entero positivo, N, introducido por el usuario y después muestre en pantalla la suma de todos los enteros desde 1 hasta N. La suma de los N primeros enteros positivos puede ser calculada de la siguiente forma: (n(n+1))/2
N = int(input("Por favor, ingrese un entero positivo N: "))
while N <= 0:
    print("Por favor, ingrese un número entero positivo.")
    N = int(input("Por favor, ingrese un entero positivo N: "))
suma_enteros = (N * (N + 1)) // 2
print(f"La suma de todos los enteros desde 1 hasta {N} es: {suma_enteros}")
print("Resultado obtenido con éxito.")


### TEMA: CONDICIONALES
# PROBLEMA 5: Escribir un programa que solicite al usuario que ingrese cuántos shows musicales ha visto en el último año y almacene ese número en una variable. A continuación, mostrar en pantalla un valor de verdad (True o False - tipo de datos booleanos) que indique si el usuario ha visto más de 3 shows.
shows_vistos = int(input("¿Cuántos shows musicales has visto en el último año? "))
Cant_shows_vistos = shows_vistos > 3
print(f"¿Has visto más de 3 shows musicales en el último año? Respuesta: {Cant_shows_vistos}")

# PROBLEMA 6: Escribir un programa para una empresa que tiene salas de juegos para todas las edades y quiere calcular de forma automática el precio que debe cobrar a sus clientes por entrar. El programa debe preguntar al usuario la edad del cliente y mostrar el precio de la entrada. Si el cliente es menor de 4 años puede entrar gratis, si tiene entre 4 y 18 años debe pagar $5 y si es mayor de 18 años, S10.
edad_cliente = int(input("Por favor, ingrese su edad: "))
if edad_cliente < 4:
    precio_entrada = 0
elif 4 <= edad_cliente <= 18:
    precio_entrada = 5
else:
    precio_entrada = 10
print(f"El precio de la entrada es: ${precio_entrada},¡Disfruta de los juegos!")

# PROBLEMA 7: Realiza un programa que lea dos números por teclado y permite elegir entre 3 opciones en un menú:
# - Mostrar una suma de los dos números
# - Mostrar una resta de los dos números (el primero menos el segundo)
# - Mostrar una multiplicación de los dos números
# - En caso de introducir una opción inválida, el programa informará de que no es correcta.
num1 = float(input("Ingrese el primer número: "))
num2 = float(input("Ingrese el segundo número: "))
print("Elija una opción del menú:")
print("1. Sumar los dos números")
print("2. Restar los dos números (el primero menos el segundo)")
print("3. Multiplicar los dos números")
opcion = input("Ingrese el número de la opción deseada (1, 2 o 3): ")
if opcion == "1":
    resultado = num1 + num2
    print(f"La suma de {num1} y {num2} es: {resultado}")
elif opcion == "2":
    resultado = num1 - num2
    print(f"La resta de {num1} menos {num2} es: {resultado}")
elif opcion == "3":
    resultado = num1 * num2
    print(f"La multiplicación de {num1} y {num2} es: {resultado}")
else:
    print("Opción inválida. Por favor, elija una opción correcta (1, 2 o 3).")
print("Ejercicio finalizado")

# PROBLEMA 8: Supongamos que estás en un país donde se acostumbra desayunar entre las 7:00 y las 8:00, 
# almorzar entre las 12:00 y las 13:00 y cenar entre las 18:00 y las 19:00. Implemente un programa que 
# solicite al usuario una hora y le indique si es la hora del desayuno, la hora del almuerzo o la hora de la cena. 
# Si no es hora de comer, no envíes nada. Suponga que la entrada del usuario se formatea en formato de 24 horas 
# como #:## o ##:##. Y suponga que el rango de tiempo de cada comida es inclusivo. Por ejemplo, ya sean las 7:00, 
# las 7:01, las 7:59 o las 8:00, o en cualquier momento intermedio, es hora de desayunar.
hora = input("Por favor, ingrese una hora en formato 24 horas (H:MM o HH:MM): ")
try:
    horas, minutos = map(int, hora.split(':'))
    if (horas == 7 and 0 <= minutos <= 59) or (horas == 8 and minutos == 0):
        print("Es hora del desayuno.")
    elif (horas == 12 and 0 <= minutos <= 59) or (horas == 13 and minutos == 0):
        print("Es hora del almuerzo.")
    elif (horas == 18 and 0 <= minutos <= 59) or (horas == 19 and minutos == 0):
        print("Es hora de la cena.")
    else:
        print("No es hora de comer.")
except ValueError:
    print("Formato de hora inválido. Por favor, use el formato H:MM o HH:MM.")
print("Ejercicio 8 terminado")

# PROBLEMA 9: Imagina que acabas de abrir una nueva cuenta de ahorros que te ofrece el 4% de interés al año.
# Estos ahorros debido a intereses, que no se cobran hasta finales de año, se te añaden al
# balance final de tu cuenta de ahorros. Escribir un programa que comience leyendo la cantidad
# de dinero depositada en la cuenta de ahorros, introducida por el usuario. Después el programa
# debe calcular y mostrar por pantalla la cantidad de ahorros tras el primer, segundo y tercer años.
# Redondear cada cantidad a dos decimales. Cf = C(1+(r/100))^t, donde Cf es el capital final, C es la capital, r es el interés o crédito y t es el tiempo en años.
capital_inicial = float(input("Ingrese la cantidad de dinero depositada en la cuenta de ahorros: "))
tasa_interes = 4  # 4% de interés anual
for año in range(1, 4):
    capital_final = capital_inicial * (1 + (tasa_interes / 100)) ** año
    print(f"Cantidad de ahorros tras el año {año}: ${capital_final:.2f}")
print("Cantidad de ahorros calculado finalizado.")

# PROBLEMA 10: Escriba un programa que pida los coeficientes de una ecuación de segundo grado (a x² + b x + c = 0) y escriba la solución.
# Se recuerda que una ecuación de segundo grado puede no tener solución, tener una solución única, tener dos soluciones o que todos los números sean solución.
# Su programa debe indicar:
# ● En caso la ecuación cuadrática tenga solución real, su programa debe brindar la solución
# ● En caso su ecuación no tenga solución real, su programa debe brindar un mensaje que diga "Ecuación no presenta solución real"
import cmath
a = float(input("Ingrese el coeficiente a (debe ser diferente de 0): "))
while a == 0:
    print("El coeficiente 'a' no puede ser 0 en una ecuación de segundo grado.")
    a = float(input("Ingrese el coeficiente a (debe ser diferente de 0): "))
b = float(input("Ingrese el coeficiente b: "))
c = float(input("Ingrese el coeficiente c: "))
discriminante = b**2 - 4*a*c
if discriminante > 0:
    raiz1 = (-b + cmath.sqrt(discriminante)) / (2*a)
    raiz2 = (-b - cmath.sqrt(discriminante)) / (2*a)
    print(f"La ecuación tiene dos soluciones reales: {raiz1.real:.2f} y {raiz2.real:.2f}")
elif discriminante == 0:
    raiz = -b / (2*a)
    print(f"La ecuación tiene una solución real única: {raiz:.2f}")
else:
    print("Ecuación no presenta solución real")
print("Calculo de ecuación terminado.")

