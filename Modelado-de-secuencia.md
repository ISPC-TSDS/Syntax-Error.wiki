# Modelo de Componentes

> 📄 **Documento de referencia:** [Modelado EA 6](https://docs.google.com/document/d/1V-YodAQ1NsEdtZeyp6yJ7YEmFt1J1fmBBydJKR42IZY/edit?tab=t.0)
***

[Modelado EA 6.pdf](https://github.com/user-attachments/files/33646547/Modelado.EA.6.pdf)
***

## Tabla de Componentes

| Componente | Responsabilidad | Interfaces proporcionadas | Interfaces requeridas | Dependencias |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Angular** | Interfaz de usuario. Consume la API del backend. | Ninguna (es el cliente). | API `/api/v1/` y `/api/` (HTTP / JSON). | `config` |
| **config** | Enruta las peticiones a cada app (`urls.py`) y define la configuración global: apps instaladas y conexión a la base de datos (`settings.py`). | API `/api/v1/` y `/api/`. | API Usuarios, API Salas, API Reservas y API Reportes (`include`). | `usuarios`, `salas`, `reservas`, `reportes` |
| **usuarios** | CRUD de usuarios, login y registro. Define el modelo Usuario con rol admin o docente. | API Usuarios: `/usuarios/`, `/usuarios/{id}/`, `/auth/login/`, `/auth/register/`. Modelo: `IUsuario`. | `IPersistencia` | `ORM` |
| **salas** | CRUD de salas y laboratorios. Define el modelo Sala (nombre único, ciclo, capacidad, activa). | API Salas: `/salas/`, `/salas/{id}/` y alias `/labs/`. Modelo: `ISala`. | `IPersistencia` | `ORM` |
| **reservas** | CRUD de reservas. Define el modelo Reserva (confirmada, finalizada, cancelada) y valida que el fin sea posterior al inicio y que no haya solapamiento en la misma sala. | API Reservas: `/reservas/`, `/reservas/{id}/` y alias `/reservation/`, `/reservations/`. Modelo: `IReserva`. | `IUsuario` y `ISala` (clave foránea con `CASCADE`), `IPersistencia` | `usuarios`, `salas`, `ORM` |
| **reportes** | Calcula estadísticas globales: total de reservas, docentes registrados, salas activas y reservas por sala. | API Reportes: `GET /reportes/`. | `IReserva`, `IUsuario`, `ISala`, `IPersistencia` | `reservas`, `usuarios`, `salas`, `ORM` |
| **ORM de Django** | Traduce los modelos a consultas SQL y gestiona el acceso a la base de datos. | `IPersistencia` | Parámetros `DATABASES` de `settings.py` | `MySQL`, `config` (lee la configuración) |
| **MySQL** | Base de datos relacional donde se guardan usuarios, salas y reservas. | Acceso SQL (lo usa solo el ORM). | Ninguna | Ninguna |

## Diagrama de Componentes

* Ver archivo del diagrama en Draw.io: [diagrama_componentes_backend.drawio](https://drive.google.com/file/d/1LXkcvA07ZnlFs09nBxmrF1g742JdSPkZ/view?usp=sharing)

***
