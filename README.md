# Matriz con la información del inventario
inventario = [
    ["A001", "Cuaderno", 10, 20],
    ["A002", "Lápiz", 50, 30],
    ["A003", "Borrador", 8, 15],
    ["A004", "Regla", 25, 25],
    ["A005", "Marcador", 12, 20]
]
# Función para calcular la cantidad a solicitar
def calcular_pedido(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0
print("LISTA DE REABASTECIMIENTO")
print("--------------------------")
for articulo in inventario:
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]
    pedido = calcular_pedido(stock_actual, stock_minimo)
    print("Artículo:", nombre,
          "- Cantidad a pedir:", pedido)
