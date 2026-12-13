def busqueda_binaria(lista, objetivo):
    
    izquierda = 0
    derecha = len(lista) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        if lista[medio] == objetivo:
            return medio
        elif lista[medio] < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1
    return -1

cantidad = int(input("Ingresa la cantidad de elementos: "))
numeros = []

for i in range(cantidad):
    num = int(input(f"Ingresa el número {i + 1}: "))
    numeros.append(num)

numeros.sort()
print("Lista ordenada:", numeros)

objetivo = int(input("Ingresa el número a buscar: "))
posicion = busqueda_binaria(numeros, objetivo)

if posicion != -1:
    print(f"El número {objetivo} se encuentra en la posición {posicion+1}.")
else:
    print(f"El número {objetivo} no está en la lista.")
