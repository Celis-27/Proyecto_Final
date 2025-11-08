# Informe de Seguridad — Proyecto Zero Waste

Fecha: 7 de noviembre de 2025
Repositorio: Proyecto (ruta: raíz)

## Resumen ejecutivo

Este documento resume la auditoría rápida de seguridad realizada sobre el repositorio en su estado actual. Se evaluaron los ficheros principales de autenticación y backend: `backend/server.js`, `package.json` (raíz y `backend/`), y los componentes de frontend relacionados con login/registro (`src/pages/LoginApp.jsx`, `src/pages/Register.jsx`, `src/hooks/useForm.js`).

Conclusión rápida: el proyecto tiene validaciones en el frontend y cierta sanitización (DOMPurify), pero existen problemas críticos en el backend (contraseñas en texto claro y credenciales hardcodeadas) que exponen alto riesgo. Estimación heurística: seguridad actual ~20% completa; falta ~80% para un nivel mínimo aceptable para producción.

---

## Hallazgos clave (detallado)

1. Contraseñas en texto claro (Crítico)
   - Descripción: `backend/server.js` inserta y compara contraseñas directamente en la base de datos (`contraseña = ?`). No hay hashing.
   - Impacto: Compromiso de cuentas si se filtra la base de datos. Riesgo crítico.
   - Recomendación: Usar `bcrypt` (o similar) para hashear contraseñas en el registro y usar `bcrypt.compare()` en el login. No almacenar nunca contraseñas en texto.

2. Credenciales hardcodeadas / sin variables de entorno (Crítico)
   - Descripción: Host, usuario y password de la BD están en `server.js`.
   - Impacto: Exposición en el código fuente; difícil rotación.
   - Recomendación: Usar `dotenv` y variables de entorno (`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`), añadir `.env` a `.gitignore` y proporcionar `.env.example`.

3. Validación/sanitización en el servidor insuficiente (Alto)
   - Descripción: Las validaciones son principalmente del lado cliente; el servidor asume los datos.
   - Impacto: Inyección, datos corruptos o entrada maliciosa. Aunque se usan consultas parametrizadas (`?`), la falta de validación permite payloads no deseados.
   - Recomendación: Añadir validación de entrada en servidor con `express-validator` o `Joi` antes de procesar o insertar datos.

4. Autenticación / sesiones no implementadas (Alto)
   - Descripción: El login devuelve el usuario pero no emite JWT ni cookie de sesión.
   - Impacto: No hay control de acceso ni autorización para rutas protegidas.
   - Recomendación: Implementar JWT (acceso + refresh) o sesiones seguras (cookies httpOnly + Secure), y middleware `auth` para rutas protegidas.

5. CORS y cabeceras de seguridad (Medio-Alto)
   - Descripción: `app.use(cors())` sin configuración deja el backend abierto a cualquier origen.
   - Impacto: Facilita CSRF y accesos no deseados desde orígenes no confiables.
   - Recomendación: Limitar `origin` a la URL del frontend en producción y usar `helmet()` para cabeceras de seguridad (CSP, X-Frame-Options, etc.).

6. Protección contra fuerza bruta / rate limiting (Medio)
   - Descripción: El frontend implementa un bloqueo local (localStorage) para intentos, pero esto es fácilmente evadible por un atacante.
   - Impacto: Vulnerabilidad a ataques de fuerza bruta por IP o scripts.
   - Recomendación: Implementar `express-rate-limit` (o una solución con Redis) server-side para endpoints sensibles.

7. Transporte seguro (Medio)
   - Descripción: En desarrollo el servidor usa HTTP (localhost:3001). En producción se necesita TLS.
   - Recomendación: Forzar HTTPS en despliegue y/o usar proxy inverso con TLS (NGINX, Cloudflare, servicio PaaS con TLS automático).

8. Almacenamiento en cliente (Bajo)
   - Descripción: El proyecto usa `localStorage` únicamente para contar intentos de login, pero no almacena tokens sensibles actualmente.
   - Recomendación: Evitar almacenar tokens JWT en `localStorage`; preferir cookies `httpOnly` para sesiones.

9. Dependencias y auditoría (Bajo-Medio)
   - Descripción: Hay dependencias importantes (`express`, `bcrypt`, etc.). Es necesario auditar versiones.
   - Recomendación: Ejecutar `npm audit`/`pnpm audit` y actualizar dependencias vulnerables.

10. Esquema de base de datos / migración (Medio)
    - Descripción: La base de datos almacena contraseñas en claro.
    - Recomendación: Añadir columna `password_hash`, migrar datos (o forzar reset de contraseñas), y eliminar almacenamiento en texto.

---

## Estimación porcentual

He definido 10 controles/prácticas básicas a cubrir. Según la revisión, sólo 2 están parcial o totalmente implementadas (validación en cliente y uso de consultas parametrizadas). Resultado: ~20% completado; estimación heurística de ~80% de trabajo restante para una versión segura para producción.

> Nota: este porcentaje es orientativo y resume priorización técnica, no sustituye una auditoría formal.

---

## Plan de acción priorizado (tareas sugeridas)

1. Implementar hashing de contraseñas con bcrypt (Crítico)
   - Instalar `bcrypt` (ya está en `backend/package.json`, confirmar uso correcto).
   - Cambios en `/register`: hashear contraseña antes de INSERT.
   - Cambios en `/login`: comparar con `bcrypt.compare()`.
   - Prueba: registrar, verificar DB guarda hash; login funciona.

2. Mover credenciales a variables de entorno (Crítico)
   - Añadir `dotenv` (ya está en `package.json`), usar `process.env` para config DB.
   - Añadir `.env.example` y asegurar `.env` en `.gitignore`.

3. Validación en servidor (Alto)
   - Añadir `express-validator` o `Joi`.
   - Validar campos esperados y tamaños antes de usar.

4. Autenticación con JWT o sesiones y middleware `auth` (Alto)
   - Decidir entre JWT (stateless) o sesiones (stateful con cookies).
   - Implementar emisión de token/cookie con `httpOnly` y expiración.
   - Añadir middleware para proteger rutas.

5. Cabeceras y CORS (Medio)
   - Añadir `helmet()`.
   - Configurar `cors({ origin: process.env.FRONTEND_URL, credentials: true })`.

6. Rate limiting (Medio)
   - Añadir `express-rate-limit` para rutas de login y register.

7. Migración de base de datos (Medio)
   - Añadir columna `password_hash` y script de migración o proceso para invalidar contraseñas anteriores.

8. Auditoría de dependencias (Operacional)
   - Ejecutar `pnpm audit` o `npm audit` y resolver vulnerabilidades.

9. Forzar HTTPS en producción (Operacional)
   - Configurar TLS en hosting o proxy inverso.

10. Pruebas y verificación (Operacional)
    - Escribir tests de integración: registro, login, ruta protegida.

---

## Cambios concretos propuestos (ejemplos rápidos)

- En `backend/server.js`:
  - Reemplazar credenciales estáticas por `process.env.DB_HOST`, etc.
  - Añadir import y uso de `dotenv/config` o `dotenv` y `config()`.
  - Importar `helmet`, `express-rate-limit`, `bcrypt` y `express-validator`.
  - Cambiar la lógica de `/register` para hashear la contraseña y almacenar `password_hash`.
  - Cambiar la lógica de `/login` para obtener el hash y usar `bcrypt.compare()`.
  - Configurar CORS con `origin` restringido y `credentials: true`.

- Frontend:
  - Si se emite JWT, usar cookies `httpOnly` desde el backend; no almacenar tokens en `localStorage`.
  - Mantener validación y sanitización pero considerarla un respaldo (server-side authoritative).

---

## Comandos útiles y verificación local (PowerShell)

Ejecutar auditoría y dependencias:

```powershell
# Desde la raíz del proyecto
pnpm install
pnpm -w audit || npm audit

# En la carpeta backend
cd backend; pnpm install
pnpm audit || npm audit
```

Probar servidor tras cambios (ejemplo):

```powershell
# En backend
cd backend
# Instalar nodemon si se desea: pnpm add -D nodemon
node server.js
# o para desarrollo
pnpm run dev
```

Pruebas manuales básicas (post-implementación):
1. Registrar un usuario y comprobar que la DB contiene `password_hash` (no texto). 
2. Hacer login y verificar que el servidor retorna cookie `Set-Cookie` con `HttpOnly` (si se usa cookie) o un JWT con expiración corta.
3. Acceder a ruta protegida con/ sin credenciales (sin credenciales debe fallar con 401).

---

## Pasos siguientes que puedo ejecutar por ti

Si autorizas, puedo aplicar ahora los cambios críticos directamente en el repo:
- Editar `backend/server.js` para: usar dotenv, helmet, rate-limit, bcrypt (hash/compare) y CORS restricto.
- Añadir `SECURITY_REPORT.md` (este archivo) a la raíz (ya creado).
- Crear un `backend/.env.example` y actualizar `.gitignore`.

Indica si quieres que implemente los cambios críticos ahora (haré los edits y ejecutaré pruebas locales básicas). Si prefieres revisar el plan o cambiar prioridades, dime qué ajustar.

---

## Resumen final

- Estado actual: seguridad básica en frontend, pero fallas críticas en backend (contraseñas en texto, credenciales hardcodeadas). 
- Estimación: ~20% completado, ~80% faltante.
- Acción recomendada inmediata: hashear contraseñas y mover secretos a variables de entorno; luego añadir autenticación segura (JWT/cookies), validación server-side, Helmet y rate-limiting.


---

Archivo generado automáticamente: `SECURITY_REPORT.md`.

