# Programa_Python-

# Administracion de productos de un restaurante

# Matriz: [nombre, categoria, precio_base]

productos = [
    ["Hamburguesa", "Comidas", 25000],
    ["Pizza personal", "Comidas", 18000],
    ["Lasaña", "Comidas", 28000],
    ["Ensalada", "Saludables", 22000],
    ["Jugo natural", "Bebidas", 8000],
    ["Pollo a la plancha", "Comidas", 30000],
    ["Malteada", "Bebidas", 15000]
]

# Parametros de la promocion

categoria_objetivo = "Comidas"
umbral = 20000
porcentaje_descuento = 0.15

# Funcion que calcula el precio final

def calcular_precio_final(categoria, precio_base):

    if categoria == categoria_objetivo and precio_base > umbral:
        valor_descuento = precio_base * porcentaje_descuento
        precio_final = precio_base - valor_descuento
    else:
        precio_final = precio_base

    return precio_final


# Presentacion de los resultados

print("==============================================")
print("       RESTAURANTE DELICIAS DEL SABOR")
print("              PROMOCION DEL 15 %")
print("==============================================")

# Recorrer todos los productos de la matriz

for producto in productos:

    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(categoria, precio_base)

    print("\nProducto:", nombre)
    print("Categoria:", categoria)
    print("Precio base: $", format(precio_base, ",").replace(",", "."))
    print("Precio final: $", format(round(precio_final), ",").replace(",", "."))

    if precio_final < precio_base:
        print("Promocion aplicada: SI")
    else:
        print("Promocion aplicada: NO")

    print("==============================================")

print("FIN DEL INFORME")
print("==============================================")
