# Piola — Frontend

Frontend de **Piola**, una red social de preguntas y confesiones anónimas. Cada persona tiene un perfil público donde otros le dejan mensajes sin identificarse. Ella elige cuáles responder y publica la respuesta como una historia que desaparece a los 10 minutos.

La API está en **[piola-backend](https://github.com/ignaciooocs/piola-backend)**. Se desplegó en [piola.vercel.app](https://piola.vercel.app).

> Proyecto personal de 2023.

---

## Qué hace

| Página | Qué resuelve |
|---|---|
| Login · Registro | Acceso a la cuenta. |
| Confirmar cuenta | Destino del enlace que llega por correo al registrarse. |
| Home | Los usuarios a los que les diste like, para entrar directo a sus perfiles. |
| Perfil | Datos del usuario, sus historias (a pantalla completa, al estilo Instagram), los mensajes anónimos que recibió y el formulario para dejarle uno. En el perfil propio, cada mensaje se puede responder y publicar como historia. |
| Editar perfil | Nombre de usuario, biografía y foto. Desde el menú del perfil se cambia la contraseña o se borra la cuenta. |
| Búsqueda | Buscar usuarios por nombre de usuario. |
| Notificaciones | Avisos de likes recibidos. |

Detalles de implementación:

- **Sesión silenciosa.** Al abrir la app, el hook `useRefresh` pide un access token nuevo usando el refresh token de la cookie, y lo renueva cada 12 minutos (el token dura 15).
- **Estado global con Redux Toolkit** para la sesión y los modales, y **TanStack Query** para los datos del servidor.
- **Foto de perfil en Firebase Storage.** Se sube desde el navegador y a la API solo llega la URL.

---

## Stack

React 18 · Vite · Redux Toolkit · TanStack Query · React Router · Axios · Firebase Storage · Framer Motion · react-insta-stories · SCSS · Font Awesome

---

## Cómo correrlo

**Requisitos:** Node 18+, la API corriendo (ver [piola-backend](https://github.com/ignaciooocs/piola-backend)) y un proyecto de Firebase con Storage habilitado.

```bash
npm install
npm run dev
```

### Variables de entorno

Crear un archivo `.env` en la raíz:

| Variable | Para qué |
|---|---|
| `VITE_BASE_URL` | URL base de la API, terminada en `/api/v1`. |
| `VITE_apiKey` · `VITE_authDomain` · `VITE_projectId` · `VITE_storageBucket` · `VITE_messagingSenderId` · `VITE_appId` | Configuración web del proyecto de Firebase. |

---

## Estado

Se conserva como quedó a mediados de 2023.
