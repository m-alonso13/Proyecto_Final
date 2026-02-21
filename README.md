1. Título del Proyecto

Análisis de Ventas de Apple - Proyecto Final

2. Descripción del Proyecto

En este proyecto se realiza un EDA sobre un data set de ventas de la empresa apple del año 2020 al 2024. Se estudia su evolución a lo largo del tiempo, los productos y categorías de producto, el resultado de las diferentes tiendas del listado y el uso de garantías del cliente.

3. Estructura del Proyecto

|--- README.md        #Descripción del proyecto
|--- proyecto_final.ipynb/    #Archivo del análisis de los datos en python
|--- data-visualitation.pbix/    #Archivo del dashboard y visualización de datos en power bi
|--- apple-data/    #Carpeta de datos en bruto
    |--- sales.csv/    #Primer archivo .csv del proyecto
    |--- product.csv/    #Segundo archivo .csv
    |--- category.csv/    #Segundo archivo .csv
    |--- stores.csv/    #Segundo archivo .csv
    |--- warranty.csv/    #Segundo archivo .csv

4. Instalación y Requisitos

Para este proyecto se ha utilizado Visual Studio Code como IDE, dentro del mismo se ha instalado las extensiones de Python, Jupyter Notebook y AutoDocString Python. Además de las siguientes librerias: Numpy, Pandas, Matplotlib.pyplot, Seaborn, Statsmodels.api y Scipy.

5. Resultados y Conclusiones

A lo largo del proyecto hemos realizado los siguientes pasos y conclusiones:

    - Hemos limpiado y transformado los datos de los diferentes archivos para su posterior unión. Hemos utilizado diferentes métodos de tratamiento de nulos, eliminado duplicidades y transformado al formato correcto en cada una de las variables.
    - Posteriormente, hemos hecho un análisis descriptivo de los datos para obtener una imagen real del estado y comportamiento de cada una de las variables dentro del modelo.
    - A su vez, hemos representado gráficamente utilizando diferentes métodos para entender de una manera visual cada paso afrontado a lo largo del proyecto. En este paso hemos podido observar la correlación y distribución de cada una de las variables de interés para el proyecto.
    -  Por último, hemos utilizado diferentes conceptos de la estadística inferencial como muestreos, intervalos de confianza y el posterior contraste de hipótesis que nos han servido para llegar a ciertas conclusiones finales.

Conclusiones: Comenzabamos el análisis cargando y limpiando 5 csv referentes a las ventas de Apple de 2020 a 2024. Revisamos los datos, limpiando y transformando aquello que fuese necesario, tratando los datos nulos, duplicados y formatos de cada columna. Posteriormente comenzamos con el análisis descriptivo de los datos, creando las columnas necesarias (como la de ingresos) cuando el análisis lo requería. De este primer análisis extraíamos: 
- Los ingresos se distribuían de manera asimétrica, siendo más común aquellas ventas de un montante menor
- En cuanto a las ventas por país, observabamos que Estados Unidos es el país top ventas con mucha diferencia respecto al resto, seguido a lo lejos por China, Australia y Japón
- En términos de la categoría de productos, los más vendidos son los Smartphone y los accesorios
- El ticket medio es relativamente similar en los diferentes países analizados con una diferencia de 80€ entre el país con un ticket medio que ronda los 6000€
- El top 3 de productos vendidos es el siguiente: Apple Watch Series 7, HomePod y Apple Watch Series 9. El top 3 de tiendas con más ventas son las siguientes: Apple Dubai Mall, Apple Southland y Apple Kyoto
- En términos de la evolución de ingresos a lo largo del tiempo, se mantiene más o menos estable a lo largo del tiempo. Existe una diferencia grande con los ingresos del año 2024, esto se debe a que los datos llegan hasta mitad de noviembre de 2024, por lo que existe un desfase entre los datos de este año y los anteriores.

Continuamos con un análisis a través de estadística inferencial. Realizamos una muestra de los ingresos de forma aleatoria con el 30% de los datos. Comprobamos su efectividad a través de un intervalo de confianza y cumplía con lo que se esperaba. Así como un contraste de hipótesis utilizando la t-student para determinar si el uso de garantías afectaba directamente en los ingresos. De aquí extraíamos que no existen evidencias suficientes para determinar una diferencia entre los ingresos de ambos grupos. 

Por último, desarrollamos un dashboard que nos sirve para visualizar las conclusiones generales extraídas del análisis. Añadiendo también una matriz a modo de reporting donde podemos cruzar y filtrar los datos para extraer la información necesaria.


6. Próximos pasos

Sobre este mismo proyecto se podría mejorar completando el análisis variable por variable y realizando otros contrastes de hipótesis o A/B Testing

7. Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar el proyecto, por favor abre un pull request o una issue.

8. Autores y Agradecimientos

Autores
- Martín Alonso Mora
- [@m-alonso13](https://github.com/m-alonso13)
