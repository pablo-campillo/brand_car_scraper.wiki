# Autores
* Pablo Campillo Sánchez (pablocampillo@uoc.edu)
* Pedro Uceda Martínez (pucedam@uoc.edu)

# Contenido
El código se compone principalmente de dos ficheros:
* **bin/scrap**: Comando para lanzar la herramienta desde consola. Se basa en la librería para desarrollar comandos click.
* **brand_car_scraper/main.py**: Contiene toda la lógica del parserador repartido en 3 clases:
    * **MilanunciosScraper**: gestiona todo el flujo de ir parseando páginas y guardándolas en el fichero de salida tipo csv.
    * **SeleniumBrowser**: Clase que gestiona la obtención de todo el contenido de una página aceptando las cookies y haciendo scroll para que se cargue todo el contenido.
    * **MilAnunciosPageParser**: Dato el html de una página, obtiene todas las características de todos los anuncios de la página en una lista de diccionarios.

El fichero con la memoria del trabajo se encuentra en: [https://github.com/pablo-campillo/brand_car_scraper/blob/main/memoria/memoria.pdf](https://github.com/pablo-campillo/brand_car_scraper/blob/main/memoria/memoria.pdf)