# Título
Análisis de datos turísticos para visualizar histogramas informativos sobre clima y ganancias generadas por país, mediante herramientas libre y colaborativas.

### Marco Vinicio Guapi Guapi
 
# 1. Introducción

En la actualidad la modernización tecnología en todos los ámbitos se encuentra en un auge de crecimiento debido al crecimiento in medido de la Inteligencia artificial y las herramientas que han surgido a partir de estos, Debido a ello es fundamental incursionar e incluir soluciones basadas en AI o con herramientas que permitan aprovechar los recursos datos que poseen las empresas para generar valor mediante el análisis y visualización estadísticas de datos relevantes permitan tomar decisiones de negocio que encaminan en el bienestar de la entidad que lo aplique. El turismo es el ámbito de estudio objetivo para nuestro proyecto ya que es un ámbito crucial en el Ecuador ya que a partir de estos muchos sectores generan economía que sostiene familias y ciudades enteras. Por ello, para nuestro proyecto se utilizan fuentes de datos turísticos y climas con el cual realizaremos el proceso pertinente desde la selección, limpieza, procesamiento y análisis de datos. Además, realizaremos la visualización estadística de información útil.

## Palabras clave: Histogramas, Turismo, Colab, Pandas

**Objetivo general**
Análisis de datos turísticos para visualizar histogramas informativos sobre clima y las ganancias generadas por país, mediante herramientas libres y colaborativas

# 2. Marco Teórico
Para el desarrollo del presente trabajo de análisis y visualización de datos se utilizó un conjunto de herramientas de software libre. A continuación, se describe cada una de ellas:
# 2. 1. Entorno de desarrollo
Para el desarrollo de este proyecto se optó por la plataforma de Google Colab debido a su facilidad de uso el cual es basado en cuadernos de Jupyterlab. Además, es un servicio en la nube gratuito de Google. Permite escribir y ejecutar código de Python en el navegador sin la necesidad de configuraciones adicionales previas. Así también, facilita el acceso a recursos computacionales de manera dinámica. Es decir, si requerimos mayor capacidad computacional podemos ampliar los recursos de hardware como GPU (Google, 2026).
# 2. 2. Base de datos y CSV
Se ha planteado la utilización de dos fuentes de datos para nuestro proyecto, la primera fuente de datos es originaria de un archivo CSV y por otro lado una base de datos. Por esta razón, es necesario analizar cómo funciona cada uno de estos. 

**SQLite3:** es una biblioteca que provee una base de datos relacional ligera, al ser una biblioteca basada en disco no requiere de un proceso de servidor por lo que funciona de manera independiente. El almacenamiento lo realiza de manera local mediante archivos que permiten el acceso a los datos mediante consultas SQL, es ideal para la creación de prototipos de aplicaciones que necesiten almacenamiento interno. Además, esta biblioteca es fácil de instalar y en Python suele venir instalado por defecto (Python, 2026). 

**CSV:** Es un formato de archivo de texto plano que es utilizado para el almacenamiento de datos, números y textos. Donde, cada línea representa una fila de datos, los valores en este registro están separados por un carácter delimitador, por lo general es una coma (,) o en otros casos mediante punto y coma(;)  (Deutsche Nationalbibliothek, 2019).

# 2. 3. Manipulación y análisis de datos

Al ser nuestro proyecto enfocado al análisis de datos es requerido la utilización de una herramienta de código abierto (Open Source) y dentro del ecosistema de Python. Por esta razón, analizando el abanico de opciones se establece el uso de la librería más popular y soportada por la comunidad que es Pandas.

**Pandas:** Es una herramienta de código abierto (Open Source) para el análisis y manipulación de datos construido sobre el lenguaje de programación Python. Es preciso destacar, que esta librería se ha consolidado como estándar en la industria para trabajar con datos estructurados. Esta herramienta permite trabajar con DataFrames que son estructuras de datos de alto rendimiento, permite trabajar con datos de múltiples fuentes desde archivos CSV hasta base de datos relacionales.
Su característica principal destaca es su gran vertibilidad para el manejo eficiente de datos y la facilidad para remodelar, filtrar y agrupar grandes volúmenes de datos. Así también, se destaca por permitir realizar operaciones avanzadas entre fuentes de datos como el fusionar o unir (The pandas development team, 2025).
# 2. 4. Visualización de datos
Para la etapa de visualizar el análisis de los datos es necesario la implementación de una herramienta moderna, interactiva e intuitiva para la fácil interacción del usuario e interpretación de los resultados obtenidos. Por lo tanto, se planteó el uso de la Liberia Bokeh.

**Bokeh:** es una librería de visualización interactiva diseñada para la presentación en navegadores modernos. Por lo tanto, su principal objetivo es permitir la creación de gráficos versátiles, elegantes e interactivos manteniendo la rapidez y el alto rendimiento aun con conjuntos de datos de gran volumen.
Entre sus características principales destaca el permitir la construcción de visualizaciones estadísticas complejas, dashboards y aplicaciones de datos interactivas utilizando únicamente código Python (Bokeh Development Team, 2026). 
# 2. 5. Control de versiones
El control de versiones es fundamental en cualquier desarrollo al permitir tener un rastro de modificaciones y garantizar que nuestros cambios sean recuperables o restaurables aun punto requerido en caso de ser necesario.
Es preciso destacar que para nuestro proyecto se analizó desde dos puntos de vista diferente los cuales son el almacenamiento de todos los recursos del proyecto en este caso encaja la utilización de GitHub. Por otro lado, es requerido tener un historial de cambios de nuestro notebook, en este caso nos ayuda Google Colab ya que integra una funcionalidad que registra un historial de cambios.

**Google Colab:** Esta herramienta aparte de las características mencionadas previamente tiene muchas funcionalidades integradas a ella, la más relevante en esta sección es el registro histórico de cambios al cual podemos acceder desde su menú. Esta funcionalidad tiene la capacidad de mostrar un historial de cambios el mismo en caso de ser necesario podemos selección a nuestro criterio y abrirlo en un nuevo Colab o restaurar a esa versión. Por otra parte, nos permite el versionamiento directo de nuestro notebook con el repositorio de Github.

**GitHub:** Es una plataforma de alojamiento en la nube orientada al desarrollo de software colaborativo y al control de versiones, construida sobre el sistema Git. Además, permite a los desarrolladores almacenar el código fuente de sus proyectos en repositorios, registrar el historial detallado de cambios y facilitar el trabajo en equipo de manera estructurada (GitHub, 2026).
# 3. Dataset Utilizado
Para el cumplimiento de nuestro objetivo, se realizó una búsqueda en diferentes repositorios de conjuntos de datos (datasets) libres, habilitados por la comunidad de ciencia de datos e inteligencia artificial. El desarrollo de nuestro proyecto se enfocó en la búsqueda de datos relacionados con el turismo y, como segundo punto, con el clima, ambos categorizados por país. Para ello, consultamos repositorios de datos de acceso libre como Kaggle y Hugging Face. Como resultado, en Kaggle se encontraron las dos fuentes de datos necesarias para el proyecto, a las cuales se accedió mediante la creación de una cuenta.
# 3. 1. Dataset Turism
Este dataset se encuentra publicado en la plataforma Kaggle el cual es de libre acceso y cuenta con un archivo CSV para su descarga. Además, este dataset está estructurado por las siguientes siete columnas. Es importante recalcar que es data generada aleatoriamente. Es decir, es data sintética (Kaggle, 2026; Shaik, 2024):
* **Location:** Cadenas de texto aleatorias de 10 caracteres.
* **Country:** País seleccionado al azar desde una lista predeterminada.
* **Category:** Categorías turísticas (por ejemplo: histórico, playa, etc.).
* **Visitors:** Números enteros aleatorios que representan la cantidad de visitantes.
* **Rating:** Números decimales (flotantes) aleatorios entre 1.0 y 5.0 para la calificación.
* **Revenue:** Números decimales aleatorios que representan los ingresos.	Accommodation_Available: Valores de texto (Sí/No) que indican la disponibilidad de alojamiento.
# 3. 2. Dataset World Wheater Repository
La segunda fuente de datos hace referencia a datos climáticos segmentados por país, de igual manera esta dataset se ubicó en la plataforma de Kaggle publicado por la comunidad. Este conjunto de datos documenta las condiciones meteorológicas de las capitales mundiales desde el 29 de agosto de 2023. Su valor principal radica en que permite analizar patrones climáticos globales, explorar tendencias ambientales y comprender cómo interactúan distintos fenómenos meteorológicos.El dataset estructura su información en más de 40 variables o tipos de datos específicos. Entre las características se incluyen la temperatura, la velocidad, dirección del viento, la presión atmosférica, las precipitaciones, la humedad, la visibilidad y diversos indicadores de calidad del aire (Kaggle, 2026; Nidula, 2026).
# 4. Descripción de los pasos realizados
## Creación de ambiente para nuestro proyecto
Al centrarnos en la portabilidad, replicabilidad y el trabajo colaborativo de nuestro proyecto se definió el uso de Google colab para el desarrollo de nuestra solución. 
Comenzamos creando una cuenta en Google si no lo disponemos. A continuación procedemos a realizar la creación de un notebook como se muestra a continuación. 
<img width="1508" height="760" alt="img_new_colab" src="https://github.com/user-attachments/assets/5e0ab7c6-9baf-4de9-a10a-1ded4aa3dc99" />

## Configuración de ambiente para el almacenamiento de datos
Para el desarrollo de nuestra solución, procesamos diversas fuentes de datos y contamos con componentes que requieren almacenar información de manera persistente. Sin embargo, los recursos computacionales asignados a los proyectos de Google Colab (como el almacenamiento en disco y la memoria) son de naturaleza temporal, lo que significa que solo están disponibles mientras nuestro notebook se mantiene abierto y en ejecución.

Debido a esto, es necesario buscar alternativas de almacenamiento externo. Afortunadamente, Google Colab permite extender sus funcionalidades integrándose con herramientas de terceros. Para cumplir nuestro objetivo, aprovecharemos la conexión directa con el almacenamiento de Google Drive. Para configurar esta integración, únicamente se requiere disponer de una cuenta de Google y, como buena práctica para trabajar de manera organizada, crear una carpeta específica a la cual accederemos directamente desde nuestro notebook.

En el apartado izquierdo de nuestro notebook en Colab tenemos la opción de configurar la conexión.
<img width="1032" height="498" alt="img_google_drive" src="https://github.com/user-attachments/assets/b21c1ed6-723b-45ea-8a7b-1cf3c8e90c11" />

Por último copiamos y definimos todos los path donde requerimos realizar la lectura y escritura de nuestra solución.

* /content/drive/MyDrive/ToolsAIProject/weather/wather.db
* /content/drive/MyDrive/ToolsAIProject/weather/GlobalWeatherRepository.csv
* /content/drive/MyDrive/ToolsAIProject/tourism_dataset.csv

# Instalación de dependencias 
Como punto de partida requerimos instalar las siguientes librerías las cuales son fundamentales para la ejecución de nuestro código.

* **Pandas:** Librería utilizado para la lectura y modificación de nuestras fuentes de datos
* **Bokeh :** Librería utilizado para mostrar los gráficos de barras

<img width="399" height="79" alt="Screenshot 2026-05-28 at 8 53 41 AM" src="https://github.com/user-attachments/assets/78554363-7a21-4cb3-b711-aa85f69bd831" />

# Importación de Librerías

Se deben importar las siguientes librerías para el desarrollo del proyecto:
* **Sqlite3:** Cabe mencionar que esta librería ya viene integrada en el entorno estándar de Python, por lo que no requiere instalación previa. Será utilizada para la creación y gestión de nuestra base de datos local, permitiendo el almacenamiento de una de nuestras fuentes de datos.
* **Pandas:** Para lectura y escritura de archivos
* **Matplotlib:** Se importan todas las dependencias necesarias de este módulo

<img width="794" height="178" alt="Screenshot 2026-05-28 at 8 54 52 AM" src="https://github.com/user-attachments/assets/add8f326-b03b-4508-9322-c3559673b0a6" />

### Creación de la Base de Datos y Carga de Información

Para cumplir con los requerimientos del proyecto ante la ausencia de una base de datos previa, se procedió a crear una base de datos local utilizando las herramientas que facilita la librería `pandas`. En esta base de datos se alojará una tabla denominada `datos`.

Para llevar a cabo este proceso, se definieron las rutas (*paths*) de almacenamiento donde se guardará la base de datos y desde donde se leerá el archivo original de clima. El flujo consiste en cargar los datos provenientes del archivo `.csv` directamente hacia la base de datos estructurada.
<img width="871" height="261" alt="Screenshot 2026-05-28 at 8 59 06 AM" src="https://github.com/user-attachments/assets/32a9a7d8-e04e-4e88-9d97-f4a9d4be3623" />

### Consultas a la Base de Datos con Pandas

Una vez culminada la carga de datos, es posible acceder y realizar consultas estructuradas a la base de datos `SQLite`. Para este propósito, se vuelven a utilizar los métodos que nos facilita la librería `pandas`, los cuales optimizan y simplifican las tareas de extracción y manipulación de información directamente en DataFrames.
<img width="759" height="393" alt="Screenshot 2026-05-28 at 9 00 11 AM" src="https://github.com/user-attachments/assets/7b7d4c83-fb22-497e-9ebc-f2cc341fce75" />

### Preparación y Limpieza de Datos para la Unión

Con el fin de cumplir con los criterios de aceptación, se procedió a identificar los identificadores (IDs) o variables clave que permitan realizar la unión (*merge*) de los conjuntos de datos. Para este proyecto, se determinó que las columnas de enlace serán `country` del dataset de climas y `Country` del dataset de turismo.

Antes de ejecutar la unión, se realizó una depuración para eliminar filas duplicadas utilizando la columna `country` como criterio. Finalmente, se imprimieron las primeras 2 filas del conjunto de datos resultante para validar que la modificación se haya implementado correctamente.
<img width="767" height="231" alt="Screenshot 2026-05-28 at 9 01 00 AM" src="https://github.com/user-attachments/assets/22b11786-7062-4010-92f9-db247ba8dab9" />


### Lectura de la Segunda Fuente de Datos

A continuación, se procedió a realizar la lectura de la segunda fuente de datos. A diferencia del dataset anterior, este conjunto de información no requiere de procesos adicionales de almacenamiento o gestión en la base de datos local. Asimismo, para los fines de este análisis, no es un requisito que el campo `Country` contenga valores únicos en esta etapa.

<img width="822" height="212" alt="Screenshot 2026-05-28 at 9 02 59 AM" src="https://github.com/user-attachments/assets/6e4799e1-4114-4301-8109-98479832d31e" />

### Integración de Fuentes de Datos (*Merge*)

Se realizó la unión de ambos conjuntos de datos utilizando el método `merge` de la librería `pandas`. En los parámetros de la función, se especificó en primer lugar el dataset climáticos y, en segundo lugar, el dataset de turismo; posteriormente, se definieron las columnas clave que el algoritmo debe considerar para efectuar el acoplamiento. Como resultado de esta operación, se obtuvo un nuevo `DataFrame` unificado.
<img width="744" height="640" alt="Screenshot 2026-05-28 at 9 03 47 AM" src="https://github.com/user-attachments/assets/3d9f522c-25bf-4dc6-ae29-5fcc0650fe91" />

### Visualización de Datos con Bokeh

A partir de este punto, se dispone de una única fuente de datos consolidada mediante la operación de acoplamiento (*merge*). En esta sección, se procederá a realizar la visualización de los datos aplicando gráficos bajo criterios personales.


# 5. Visualizaciones generadas

Como primer elemento visual, se presenta una tabla interactiva que consolida la lista de datos turísticos junto con las variables climáticas, implementada mediante la librería `Bokeh`.

```python
output_notebook()
source = ColumnDataSource(result_merge_df)
columns = [
    TableColumn(field="Location", title="Ubicación", width=150),
    TableColumn(field="Country", title="País", width=100),
    TableColumn(field="Category", title="Categoría", width=120),
    TableColumn(field="Visitors", title="Visitantes", width=100),
    TableColumn(field="Rating", title="Rating", width=80),
    TableColumn(field="Revenue", title="Ingresos", width=120),
    TableColumn(field="temperature_celsius", title="Temperatura", width=120)
]

data_table = DataTable(source=source, columns=columns, width=800, height=400)

show(data_table)
```

Gráfico 

<img width="796" height="414" alt="Screenshot 2026-05-28 at 9 12 24 AM" src="https://github.com/user-attachments/assets/8f308fa6-f708-4094-a5bd-ed38739222b0" />

### Análisis de Visitantes por País (Histograma)

Para la segunda representación visual, se analizó la distribución de países en función de su número de visitantes. Con el fin de cumplir con este requerimiento, se procedió a crear un nuevo `DataFrame` mediante el agrupamiento (*group by*) de los datos por la variable país, aplicando una función de agregación para sumar el total de visitantes de cada uno. Posteriormente, esta información consolidada se proyectó en el gráfico correspondiente.

```python
visitors_by_country = result_merge_df.groupby('Country')['Visitors'].sum().reset_index()

source_pais = ColumnDataSource(visitors_by_country)

p = figure(x_range=visitors_by_country['Country'],
           title="Visitantes por Ubicación",
           x_axis_label="Ubicación",
           y_axis_label="Visitantes",
           height=400,
           width=600)

p.vbar(x='Country', top='Visitors', source=source_pais,
       width=0.5, color='steelblue', legend_label="Visitantes")

p.xaxis.major_label_orientation = 45
p.legend.location = "top_right"

show(p)
```
Gráfico

<img width="599" height="397" alt="Screenshot 2026-05-28 at 9 14 37 AM" src="https://github.com/user-attachments/assets/23b65ca1-ae0d-49c1-ba1f-b0a06cff7bc7" />

### Análisis de Temperatura por País

Por último, se realiza una visualización para comparar las temperaturas registradas en los diferentes países.

```python
temp_by_country = result_merge_df.groupby('Country')['temperature_celsius'].mean().reset_index()
temp_by_country = temp_by_country.sort_values('temperature_celsius', ascending=False)

print("Temperatura promedio por país:")
print(temp_by_country)

# Crear gráfico
source = ColumnDataSource(temp_by_country)

p = figure(x_range=temp_by_country['Country'],
           title="Temperatura Promedio por País",
           x_axis_label="País",
           y_axis_label="Temperatura Promedio (°C)",
           height=400,
           width=700,
           )

p.vbar(x='Country', top='temperature_celsius', source=source,
       width=0.5, color='coral', alpha=0.8)

p.xaxis.major_label_orientation = 45

show(p)
```

Gráfico

<img width="699" height="400" alt="Screenshot 2026-05-28 at 9 16 06 AM" src="https://github.com/user-attachments/assets/e67f3331-db59-4dcb-9c6e-b388f44600f3" />

# 6.  Conclusiones

En conclusión, se utilizaron diferentes herramientas libres y de trabajo colaborativo que nos sirvieron durante todo el flujo del análisis de datos, desde la selección de los archivos hasta la visualización final. Además, se integraron dos fuentes de información provenientes de distintos orígenes (un archivo CSV y una base de datos): una con datos de turismo y otra con datos climáticos. A partir de estas dos fuentes realizamos una unión (merge) para efectuar análisis enfocados por país. Como resultado, obtuvimos tres gráficos que nos ayudan a entender de manera visual tendencias importantes, como el clima y las ganancias generadas.

Finalizo este trabajo con mucha motivación, ya que me enfrenté a retos como la búsqueda de datos, el trabajo con formatos diferentes y la consolidación de los mismos. Recalco que las herramientas utilizadas y el desarrollo de este proyecto me servirán de mucha ayuda, formando una gran base de conocimiento para futuros proyectos.


# 7. Bibliografía

Bokeh Development Team. (2026). Boken. https://bokeh.org/
Deutsche Nationalbibliothek. (2019). CSV Comma separated values. https://www.dnb.de/EN/Professionell/Metadatendienste/Exportformate/CSV/csv.html?nn=58378#doc316472bodyText1
GitHub. (2026). GitHub. https://github.com
Google. (2026). Google Colab. https://colab.research.google.com/?hl=es
Kaggle. (2026). Kaggle. Tourism Dataset. https://www.kaggle.com
Nidula, E. (2026). World Weather Repository. https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository
Python. (2026). SqLite3. https://docs.python.org/es/3/library/sqlite3.html
Shaik, M. (2024). Tourism Dataset. https://www.kaggle.com/datasets/umeradnaan/tourism-dataset?resource=download
The pandas development team. (2025). Python Data Analysis Library. https://pandas.pydata.org/
