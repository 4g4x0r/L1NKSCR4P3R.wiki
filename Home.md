Proyecto: L1nKScr4p3r - Wiki Home Page
Descripción del proyecto
El proyecto L1nKScr4p3r es una herramienta de búsqueda web desarrollada en Node.js. La función principal de esta herramienta es realizar rastreos y extracciones de URLs de páginas web basándose en una palabra clave proporcionada por el usuario. El programa utiliza las bibliotecas Fastify, Puppeteer y Rate Limiter Flexible para llevar a cabo estas tareas.

Estructura del código
El código del proyecto se encuentra en un archivo llamado index.js. A continuación, se presenta una descripción de las secciones clave del código:

Configuración del servidor: Se utiliza el framework Fastify para crear un servidor web. Se registran los complementos necesarios, como el módulo @fastify/static para servir archivos estáticos. También se configura un punto final para la ruta principal.

Rutas: La ruta principal (/L1nKScr4p3r) es manejada por una función asíncrona que realiza la extracción de URLs y filtra los resultados según la palabra clave proporcionada. Luego, se genera una respuesta HTML dinámica con los resultados obtenidos.

Web Scraping: Se utiliza la biblioteca Puppeteer para realizar el web scraping. La función scrapeUrls se encarga de abrir una página web y extraer todas las URLs encontradas en dicha página, así como enlazarse a otras páginas para extraer más URLs. Los resultados se devuelven como un conjunto de URLs únicas.

Interfaz de usuario: La respuesta HTML generada incluye un formulario con dos campos de entrada para que el usuario proporcione la web a rastrear y la palabra clave a buscar. También se muestra una lista de URLs filtradas que coinciden con la palabra clave.

Estilos CSS: Los estilos CSS se definen en un archivo separado llamado style.css. Se aplican estilos personalizados a los elementos HTML para mejorar la apariencia y la experiencia del usuario.

Funcionamiento del programa
Cuando el servidor se inicia, se carga el navegador Puppeteer en modo no visible para realizar el web scraping. El programa espera peticiones en la ruta principal (/L1nKScr4p3r), donde el usuario puede proporcionar la web a rastrear y la palabra clave. Al enviar el formulario, se realiza el web scraping de la página proporcionada y se filtran las URLs que coinciden con la palabra clave. A continuación, se generará una respuesta HTML dinámica con los resultados y se mostrará al usuario.

Uso del programa
Inicia el servidor ejecutando el archivo index.js.
Abre un navegador web y accede a la dirección http://localhost:991/L1nKScr4p3r.
En el formulario, introduce la web que deseas rastrear y la palabra clave a buscar.
Haz clic en el botón "Submit" para enviar el formulario.
El programa realizará el web scraping y mostrará una lista de URLs filtradas que coinciden con la palabra clave.
Puedes hacer clic en cada URL para abrir la página en una nueva pestaña.

![](https://i.imgur.com/ekt3Cll.png)