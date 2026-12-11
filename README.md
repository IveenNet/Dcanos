# Dcanos: API de gestión de citas para peluquería

Backend de **Dcanos**, una aplicación para gestionar las citas de una peluquería. Clientes, estilistas y administradores tienen cada uno su panel, y las citas se actualizan en tiempo real.

➡️ Frontend: [DcanosFront](https://github.com/IveenNet/DcanosFront)

## Funcionalidades

- **Autenticación con JWT** (registro, login, logout con lista negra de tokens y comprobación de sesión).
- **Roles**: `cliente`, `peluquero` y `admin`.
- **Citas**: crear, listar, editar y cancelar, con filtrado según el rol del usuario.
- **Estilistas y especialidades**: catálogo de servicios y profesionales.
- **Tiempo real** con Socket.IO para notificar cambios en las citas.
- Validación de datos con **Zod**, contraseñas cifradas con **bcrypt**, cabeceras de seguridad con **Helmet** y logs con **Winston** y **Morgan**.

## Tecnologías

`Node.js` · `TypeScript` · `Express` · `MongoDB (Mongoose)` · `Socket.IO` · `JWT` · `Zod` · `Jest` · `Supertest`

## Estructura

```
src/
├── config/        # Base de datos, logger, entorno
├── controllers/   # Lógica de cada recurso
├── middlewares/   # Autenticación, subida de archivos
├── models/        # Modelos de Mongoose
├── routes/        # Definición de rutas de la API
├── schemas/       # Validaciones con Zod
├── server/        # App de Express y servidor WebSocket
└── utils/         # Tokens, generación de secretos…
```

## Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/auth/register` | Registro de usuario |
| POST | `/api/auth/login` | Inicio de sesión |
| POST | `/api/auth/logout` | Cierre de sesión 🔒 |
| GET | `/api/auth/check-auth` | Comprobar sesión 🔒 |
| GET/POST/PUT/DELETE | `/api/appointments` | Gestión de citas 🔒 |
| GET/PUT/PATCH/DELETE | `/api/users` | Gestión de usuarios 🔒 |
| GET | `/api/stylist` | Listado de estilistas 🔒 |
| GET/POST | `/api/specialties` | Especialidades 🔒 |

🔒 = requiere token

## Puesta en marcha

1. Clona el repositorio e instala las dependencias:
   ```bash
   git clone https://github.com/IveenNet/Dcanos.git
   cd Dcanos
   npm install
   ```
2. Copia `.env.example` como `.env.development` y rellena tus valores. Para generar un `JWT_SECRET` seguro:
   ```bash
   npm run generate-secret
   ```
3. Arranca en modo desarrollo:
   ```bash
   npm run dev
   ```

> ⚠️ Los archivos `.env` reales no se suben al repositorio. En producción, configura las variables de entorno en tu proveedor de hosting.

## Autor

**Iván David Medina Vallez**: [GitHub](https://github.com/IveenNet) · [LinkedIn](https://www.linkedin.com/in/ivan-david-medina-vallez-656779154)
