# Modulo Operador y Control de Acceso - LAIKA Club (laika-operador)

Terminal web de control de acceso, validacion optica de codigos QR, registro de accesos e incidencias en campo para el personal de staff y operadores de LAIKA Club.

---

## 1. Descripcion General

`laika-operador` esta disenada para dispositivos moviles, tablets y estaciones de trabajo en puertas y torniquetes. Permite leer codigos QR mediante camara (`html5-qrcode`) o entrada manual, verificar el estado de cada boleto contra `laika_tickets` a traves de Pilgrim API Gateway (puerto 8000), consultar el historial de accesos, reportar incidencias y visualizar eventos asignados.

---

## 2. Stack Tecnologico

Versiones exactas declaradas en `laika-operador/package.json`:

- **Framework Web**: `react` `^19.2.8`, `react-dom` `^19.2.8`
- **Empaquetador y Servidor**: `vite` `^8.2.2`, `@vitejs/plugin-react` `^6.1.0`
- **Escaneo Optico QR**: `html5-qrcode` `^2.3.8`
- **Enrutamiento**: `react-router-dom` `^7.18.3`
- **Visualizacion de Metricas**: `recharts` `^3.10.1`, `plotly.js` `^4.0.0`, `react-plotly.js` `^4.1.0`
- **Tiempo Real**: `socket.io-client` `^4.8.3`
- **Estilos**: `styled-components` `^6.5.3`
- **Autenticacion OAuth**: `@react-oauth/google` `^0.13.5`
- **Cliente HTTP**: `axios` `^1.20.0`
- **Iconografia**: `lucide-react` `^1.41.0`
- **Linter**: `oxlint` `^1.79.0`

---

## 3. Arquitectura, Puerto y Rutas

- **Puerto Local**: `3030` (`vite --port 3030 --host`).
- **Gateway**: `http://localhost:8000` (Pilgrim API Gateway -> `laika_tickets` en 8202, `laika_stats` en 8103 y `laika_admin` en 8102).
- **Control de Acceso**: `ProtectedRoute` valida roles `['operador', 'admin']` dentro de `DashboardLayout` (`src/App.jsx`). Incluye `MaintenanceGuard`, `SessionManager` y `useLBS`.

### Mapa Real de Rutas (`src/routes/index.js`)

| Ruta | Vista / Componente | Roles | Descripcion |
| :--- | :--- | :--- | :--- |
| `/login` | `Login` | Publico | Inicio de sesion del operador |
| `/auth-sync` | `AuthSync` | Publico | Sincronizacion de sesion |
| `/staff/dashboard` | `StaffTerminalDashboard` | `operador`, `admin` | Panel principal del staff |
| `/staff` | `StaffTerminal` | `operador`, `admin` | Lector optico y terminal de validacion de entradas |
| `/staff/history` | `StaffHistory` | `operador`, `admin` | Registro historico de accesos validados |
| `/staff/incidents` | `StaffIncidents` | `operador`, `admin` | Reporte y gestion de problemas en puerta |
| `/staff/events` | `AssignedEvents` | `operador`, `admin` | Eventos asignados al operador |

### Estados de Validacion de Boletos
La terminal procesa las respuestas de verificacion y canje del microservicio de boletos (`VALID_ACCESS`, `ALREADY_REDEEMED`, `INVALID_CODE`, `REVOKED_TICKET`, `TRANSFERRED_TICKET`, `PENDING_CLAIM`), bloqueando reingresos duplicados cuando el boleto pasa de `active` a `used`.

---

## 4. Estructura del Proyecto

```text
laika-operador/
├── src/
│   ├── assets/                     # Recursos estaticos
│   ├── components/                 # Componentes UI, Guards (ProtectedRoute, MaintenanceGuard, SessionManager), notificaciones
│   ├── context/                    # AuthProvider, ThemeProvider, NotificationProvider, SystemProvider, SkeletonProvider, CartProvider
│   ├── core/                       # Configuracion y nucleo
│   ├── features/                   # Modulos por dominio
│   ├── hooks/                      # Custom hooks (incluye useLBS)
│   ├── layouts/                    # MainLayout, DashboardLayout
│   ├── pages/
│   │   ├── AuthSync.jsx            # Sincronizacion de autenticacion
│   │   ├── Login/                  # Vista de acceso
│   │   └── staff/
│   │       ├── StaffDashboard.jsx  # Dashboard operativo
│   │       ├── StaffTerminal.jsx   # Terminal de escaneo
│   │       ├── StaffHistory.jsx    # Historial de accesos
│   │       ├── StaffIncidents.jsx  # Incidencias
│   │       ├── components/         # QRScanner, Scanner/, StaffBoxOffice, StaffHelpDesk, StaffHistoryList, StaffStats, StatusMessage, TicketInfo, bento/, Layout/
│   │       ├── hooks/              # useOperatorDashboard, useStaffTerminal
│   │       └── views/              # AssignedEvents, StaffIncidents, StaffTerminalDashboard
│   ├── routes/
│   │   └── index.js                # Configuracion de rutas del operador
│   ├── services/                   # Clientes HTTP
│   ├── styles/                     # Hojas de estilo y tokens
│   ├── utils/                      # Utilidades
│   ├── App.jsx                     # Composicion principal
│   └── index.jsx                   # Punto de entrada
├── package.json
└── vite.config.js
```

---

## 5. Instalacion y Ejecucion

### Prerrequisitos
- Node.js 18 o superior.
- Navegador con permisos de camara (`localhost` o HTTPS) para escaneo QR.
- Pilgrim API Gateway activo en el puerto `8000`.

### Comandos Disponibles (`package.json`)
```bash
cd laika-operador
npm install

# Servidor de desarrollo en http://localhost:3030
npm run dev

# Analisis estatico con Oxlint
npm run lint

# Compilacion de produccion (salida en dist/)
npm run build

# Previsualizacion del build
npm run preview
```
