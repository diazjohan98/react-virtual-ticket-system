# Ticket Rock Fest - Virtual Queue Client (Frontend) 🎟️

Este repositorio contiene la interfaz de usuario moderna desarrollada en **React** y **TypeScript**. Es el cliente encargado de conectar a los usuarios con el sistema de fila virtual de alta concurrencia, proporcionando una experiencia fluida y en tiempo real durante la espera para la adquisición de boletos.

> ⚙️ **¿Buscas el Backend?** Puedes ver el motor de alta concurrencia en Go en el siguiente repositorio: [go-virtual-ticket-system](https://github.com/diazjohan98/go-virtual-ticket-system.git)

## 🛠️ Tecnologías Utilizadas

- **React (v18+):** Librería principal para la construcción de la interfaz basada en componentes.
- **TypeScript:** Tipado estático para garantizar la robustez del flujo de datos y evitar errores en tiempo de ejecución.
- **Vite:** Herramienta de empaquetado ultra rápida para el entorno de desarrollo y construcción (build).
- **Axios:** Cliente HTTP para la comunicación eficiente con los endpoints del backend en Go.
- **Tailwind CSS:** Framework utilitario para un diseño responsivo, limpio y de alto impacto visual.

## 🔄 Conexión con el Servidor

El cliente consume de forma asíncrona los servicios del ecosistema backend, manejando estados de espera, posiciones en la cola y confirmaciones de compra una vez que el backend procesa la transacción de manera segura.

## 🚀 Cómo Ejecutar el Frontend

### Prerrequisitos

- Node.js (v18 o superior)
- NPM o PNPM

### Pasos

1. Clonar el repositorio en una carpeta independiente.
2. Instalar las dependencias del proyecto:
   ```bash
   npm install
   ```
3. Crear un archivo .env en la raíz del frontend y configurar la URL de la API:

Fragmento de código

```
VITE_API_URL=http://localhost:8080
```

Iniciar el servidor de desarrollo local:

```
Bash
npm run dev
```

La aplicación abrirá por defecto en http://localhost:5173.

## 👨‍💻 Autor

**Johan Sebastian Vasquez Diaz**  
_Desarrollador Fullstack | Tecnólogo en Sistemas de Información_

- **LinkedIn:** [Johan Sebastian Vasquez Diaz](https://www.linkedin.com/in/johan98vdiaz/)
- **GitHub:** [@diazjohan98](https://github.com/diazjohan98)
