El sistema se despliega en un entorno local de desarrollo compuesto por:

Cliente (Postman/Insomnia o navegador): envía solicitudes HTTP a la API.

Servidor de Aplicaciones (Node.js + Express): implementa la arquitectura en capas (presentación, aplicación/servicios, acceso a datos).

Base de Datos (SQLite o archivo JSON): almacena la información persistente.
Todo se ejecuta en el mismo equipo del desarrollador, pero la arquitectura permite desplegar la API en un servidor remoto o contenedor en el futuro.