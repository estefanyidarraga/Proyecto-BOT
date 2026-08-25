**# Poyecto BOT de ventas**

**## Pregunta 1**

*### ¿Qué hace glob.glob()?*
#glob.glob() se utiliza para buscar archivos dentro de una carpeta.
#Ejemplo: archivos_csv = glob.glob("data/sucursal_*.csv")
#Aquí estoy diciendo que quiero buscar en la carpeta data el archivo sucursal_ que sea csv.
 
**## Pregunta 2**

*### ¿Qué hace pd.concat()?*
#pd.concat() se utiliza para unir varias tablas que hayamos cargado en Python.

*### ¿Por qué se ejecuta dos veces?*
#Se ejecuta la primera vez para unir las tablas y la segunda vez para crear la tabla definitiva luego de realizar los cambios en el nombre de las columnas.

**## Pregunta 3**

*### ¿Qué hace enumerate()?* 
#enumerate() se utiliza para recorrer la lista, es decir, nos dice en qué posición estoy y qué tablas hay ahí.

*### ¿Por qué se necesita aqui (i)?*
#(i) sirve para decirle a Python en qué posición de la lista debe guardar la tabla modificada.

**## Pregunta 4**

*### ¿Qué hace drop_duplicates()?* 
#drop_duplicates() sirve para eliminar filas repetidas.

*### ¿Qué hace fillna()?*
#fillna() sirve para rellenar valores que están vacíos.

**## Pregunta 5**

*### ¿Qué hace groupby()?* 
#groupby() sirve para agrupar los datos que tienen algo en común.

*### ¿Cuál es la diferencia entre el gráfico de barras y el de torta, cuándo usar cada uno?*
#El gráfico de barras ayuda a comparar valores/cantidades entre diferentes categorías. Ejemplo: qué vendedor vendió más.
#El gráfico de torta nos muestra qué porcentaje del total representa cada valor.
#Ejemplo: qué porcentaje de las ventas corresponde a cada vendedor.