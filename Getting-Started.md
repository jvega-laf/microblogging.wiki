# Getting Started

## Prerrequisitos
- .NET 9 SDK
- Node.js 20+
- Docker / Podman

## Clonación
```bash
git clone https://github.com/jvega-laf/microblogging.git
cd microblogging


Levantar en local (sin Docker)

Backend:

cd Microblogging.Api
dotnet run

Frontend:

cd Microblogging.Web
npm install
npm run dev

Levantar con Docker Compose

docker-compose up --build

Accede a:

Frontend: http://localhost:3000

API: http://localhost:5000