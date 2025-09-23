🌎 Lista de Países y Estados del Mundo
Este repositorio es una base de datos completa y actualizada que contiene información detallada sobre todos los países del mundo. Cada país incluye una lista de sus estados o divisiones administrativas, junto con la capital de cada uno.

El objetivo es proporcionar un recurso de datos estructurado y fácil de usar, ideal para desarrolladores, analistas de datos o cualquier persona que necesite información geográfica de forma programática.

📦 Estructura de los Datos
Los datos están organizados por país en archivos JSON. Cada archivo sigue una estructura consistente que facilita su consumo.

country.json: Contiene una lista de todos los países.

states/country-states.json: Para cada país, encontrarás un archivo con la lista de sus estados.

🚀 Acceso al Contenido (como una API REST)
Puedes acceder a la información de forma estática directamente desde GitHub Pages. Simplemente realiza una solicitud GET a la URL del archivo JSON que necesites.

Ejemplo de Acceso a un País Específico
Para obtener los datos de un país, solo necesitas el nombre del archivo JSON del país.

URL de ejemplo: https://raw.githubusercontent.com/dan0788/repocountries/main/countries.json


Ejemplo de Acceso a los Estados de un País
Para ver los estados de un país, accede al archivo correspondiente en la carpeta states/.

URL de ejemplo: https://raw.githubusercontent.com/dan0788/repocountries/main/nombre_del_pais.json

⚙️ Uso
Puedes consumir esta "API" en cualquier aplicación, ya sea web, móvil o de escritorio, usando una simple llamada HTTP.

fetch('https://raw.githubusercontent.com/dan0788/repocountries/main/countries.json')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));

🤝 Contribuciones
¡Las contribuciones son bienvenidas! Si encuentras un error o tienes datos más actualizados, no dudes en abrir un issue o enviar un pull request.

Recuerda reemplazar tucodigo y tu-repo con tu nombre de usuario de GitHub y el nombre del repositorio, respectivamente. 
