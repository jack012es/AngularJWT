# AngularJWT - Autenticación JWT en Angular 20

<div align="center">

![Angular](https://img.shields.io/badge/Angular-20.3.6-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

## Descripción

Aplicación web desarrollada en **Angular 20** que implementa un sistema completo de autenticación utilizando **JSON Web Tokens (JWT)**. Este proyecto demuestra las mejores prácticas para gestionar autenticación y autorización en aplicaciones modernas de Angular.

## Características

- **Autenticación JWT completa**
  - Login de usuarios
  - Registro de nuevos usuarios
  - Gestión segura de tokens
  - Persistencia de sesión

- **Arquitectura moderna**
  - Standalone Components (sin NgModules)
  - Angular Signals para estado reactivo
  - Nuevo sistema de control flow (@if, @for)
  - Functional Guards y Interceptors
  - Lazy loading de componentes

- **Seguridad**
  - HTTP Interceptor para inyección automática de tokens
  - Guards de autenticación para protección de rutas
  - Verificación de expiración de tokens
  - Manejo seguro de errores 401

- **UI/UX**
  - Diseño moderno y responsive
  - Validación de formularios en tiempo real
  - Feedback visual de errores
  - Gradientes y animaciones suaves

## Tecnologías Utilizadas

- **Angular 20.3.6** - Framework principal
- **TypeScript 5.7** - Lenguaje de programación
- **@auth0/angular-jwt** - Biblioteca para manejo de JWT
- **RxJS** - Programación reactiva
- **Angular Signals** - Gestión de estado

## Estructura del Proyecto

```
src/
├── app/
│   ├── components/           # Componentes standalone
│   │   ├── home/            # Página principal protegida
│   │   ├── login/           # Formulario de login
│   │   └── register/        # Formulario de registro
│   ├── services/            # Servicios
│   │   └── auth.service.ts  # Servicio de autenticación
│   ├── guards/              # Guards de rutas
│   │   └── auth.guard.ts    # Guards de autenticación y guest
│   ├── interceptors/        # Interceptors HTTP
│   │   └── auth.interceptor.ts  # Interceptor de JWT
│   ├── app.config.ts        # Configuración de la app
│   ├── app.routes.ts        # Definición de rutas
│   └── app.ts               # Componente raíz
└── ...
```

## Instalación

### Prerrequisitos

- Node.js (v18 o superior)
- npm o yarn

### Pasos de instalación

1. Clonar el repositorio:
```bash
git clone <url-del-repositorio>
cd AngularJWT
```

2. Instalar dependencias:
```bash
npm install
```

3. Configurar el backend:

Editar `src/app/services/auth.service.ts` y cambiar la URL del API:

```typescript
private readonly API_URL = 'http://tu-backend.com/api/auth';
```

4. Iniciar el servidor de desarrollo:
```bash
npm start
# o
ng serve
```

5. Abrir el navegador en `http://localhost:4200`

## Uso

### Endpoints del Backend Requeridos

El servicio de autenticación espera los siguientes endpoints:

#### POST /api/auth/login
```json
// Request
{
  "email": "usuario@ejemplo.com",
  "password": "contraseña123"
}

// Response
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "123",
    "email": "usuario@ejemplo.com",
    "name": "Usuario Ejemplo"
  }
}
```

#### POST /api/auth/register
```json
// Request
{
  "name": "Usuario Nuevo",
  "email": "nuevo@ejemplo.com",
  "password": "contraseña123"
}

// Response
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "124",
    "email": "nuevo@ejemplo.com",
    "name": "Usuario Nuevo"
  }
}
```

### Flujo de Autenticación

1. **Usuario no autenticado** → Redirigido a `/login`
2. **Login exitoso** → Token guardado en localStorage → Redirigido a home
3. **Peticiones HTTP** → Token agregado automáticamente en header Authorization
4. **Token expirado** → Usuario deslogueado automáticamente
5. **Error 401** → Redirección a login

## Características Técnicas

### AuthService

Servicio principal que gestiona:
- Login y registro
- Almacenamiento de tokens
- Verificación de autenticación
- Decodificación de tokens JWT
- Observable del usuario actual

### AuthGuard

Protege rutas que requieren autenticación:

```typescript
{
  path: '',
  component: HomeComponent,
  canActivate: [authGuard]  // Solo usuarios autenticados
}
```

### GuestGuard

Protege rutas de login/registro (usuarios ya autenticados no pueden acceder):

```typescript
{
  path: 'login',
  component: LoginComponent,
  canActivate: [guestGuard]  // Solo usuarios NO autenticados
}
```

### HTTP Interceptor

Agrega automáticamente el token JWT a todas las peticiones HTTP:

```typescript
Authorization: Bearer <token>
```

## Scripts Disponibles

```bash
# Desarrollo
npm start              # Inicia servidor de desarrollo
ng serve              # Alternativa

# Build
npm run build         # Build de producción
ng build              # Alternativa

# Tests
npm test              # Ejecutar tests unitarios
ng test               # Alternativa

# Linting
npm run lint          # Verificar código
```

## Personalización

### Cambiar colores del tema

Editar los archivos CSS de los componentes y modificar los gradientes:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Agregar nuevos campos al usuario

1. Actualizar la interfaz `User` en `auth.service.ts`
2. Modificar los formularios de login/registro
3. Actualizar el componente home para mostrar los nuevos campos

## Consideraciones de Seguridad

- Los tokens se almacenan en `localStorage` (considera usar `httpOnly cookies` para mayor seguridad)
- Implementa refresh tokens en producción
- Usa HTTPS en producción
- Configura CORS adecuadamente en el backend
- Implementa rate limiting en endpoints de autenticación
- Valida y sanitiza todas las entradas del usuario

## Próximas Mejoras

- [ ] Implementar refresh tokens
- [ ] Agregar "Recordarme" en login
- [ ] Recuperación de contraseña
- [ ] Verificación de email
- [ ] Autenticación con OAuth (Google, GitHub, etc.)
- [ ] Tests unitarios y E2E
- [ ] Internacionalización (i18n)
- [ ] PWA (Progressive Web App)

## Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit de tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## Autor

Desarrollado con Angular 20 y JWT

## Soporte

Si tienes preguntas o encuentras algún problema, por favor abre un issue en el repositorio.

---

**Nota**: Este proyecto requiere un backend compatible con JWT. Asegúrate de tener tu API configurada correctamente antes de usar esta aplicación.
