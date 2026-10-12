# Itzan Kanak Hotel

Sistema académico de reservas de hotel con interfaz web, API Express y persistencia en SQL Server o PostgreSQL.

## Funciones actuales

- Consulta de habitaciones y cálculo de reservas.
- Registro, acceso e historial de reservas.
- Flujo de pago simulado.
- Panel administrativo para habitaciones y reservas.
- Cancelación con devolución de disponibilidad.

## Requisitos

Node.js 22 LTS y npm, además de una instancia de SQL Server o PostgreSQL. El código selecciona PostgreSQL cuando existe `DATABASE_URL`; en caso contrario usa SQL Server.

## Instalación

```bash
git clone https://github.com/DonMilo-22/Itzan-Kanak-Hotel.git
cd "Itzan-Kanak-Hotel/Itzan Kanak Hotel/backend"
npm ci
```

Crea un archivo `.env` en esa carpeta. Para SQL Server con usuario y contraseña:

```env
PORT=5000
NODE_ENV=development
DB_SERVER=localhost
DB_DATABASE=HotelBookingDB
DB_USER=tu_usuario
DB_PASSWORD=tu_contrasena
DB_PORT=1433
DB_ENCRYPT=false
```

Crea primero la base `HotelBookingDB` y ejecuta [database/schema.sql](Itzan%20Kanak%20Hotel/database/schema.sql). El script es para SQL Server.

Para PostgreSQL, configura en cambio:

```env
PORT=5000
DATABASE_URL=postgresql://usuario:contrasena@servidor:5432/base
```

El backend inicializa las tablas y habitaciones de muestra de PostgreSQL al conectarse. La configuración actual activa SSL con `rejectUnauthorized: false`; la instancia debe admitir esa conexión. No ejecutes el script de SQL Server en PostgreSQL.

Inicia el servidor desde la carpeta `backend`:

```bash
npm start
```

Abre [http://localhost:5000](http://localhost:5000). El backend también sirve la interfaz. El panel administrativo se encuentra en `/admin.html`.

## Estructura

El código está en la subcarpeta `Itzan Kanak Hotel/`:

- `index.html` y `admin.html`: vistas.
- `assets/`, `css/` y `js/`: recursos de interfaz.
- `backend/server.js`: rutas HTTP y servidor.
- `backend/database.js`: conexión y operaciones de base de datos.
- `database/schema.sql`: esquema inicial de SQL Server.

## Almacenamiento y límites

Las habitaciones, usuarios y reservas se guardan en la base configurada. El pago es una simulación académica. La disponibilidad actual se administra como existencias de habitaciones; no debe asumirse un motor comercial completo de disponibilidad por fechas. No se ha verificado aquí un despliegue público.

## Comprobaciones

Desde `backend/`, `node --check server.js` y `node --check database.js` comprueban sintaxis. Para revisar el flujo completo se necesita una base de pruebas y ejecutar registro, consulta, reserva y cancelación con datos ficticios.

## Autor y licencia

Desarrollado por [DonMilo-22](https://github.com/DonMilo-22). No se declara una licencia explícita del código en el repositorio.
