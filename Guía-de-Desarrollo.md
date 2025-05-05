📚 # Guía de Desarrollo

**Requisitos**

* .NET 9 SDK
* Docker / Docker Compose
* (Opcional) Node.js para el frontend

**Primeros pasos**

`# Clonar el repo`
`git clone https://github.com/jvega-laf/microblogging.git`
`cd <repo>`
``
`# Ejecutar la API`
`cd Microblogging.Api`
`dotnet run`
``
`# (Opcional) Ejecutar Frontend`
`cd ../Microblogging.Web`
`npm install`
`npm run dev`

**Ejecutar tests**

`cd Microblogging.IntegrationTests`
`dotnet test`

**Ejecutar con Docker Compose**

`docker-compose up --build`

🌟 Para más información, visitá cada página de esta Wiki o abrí un Issue.

