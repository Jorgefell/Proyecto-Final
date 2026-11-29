# Sistema Integral de Gestión de Planillas (Sector Construcción)

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Arquitectura](https://img.shields.io/badge/Clean%20Architecture-CQRS-success)

API RESTful en **.NET 10** que automatiza la gestión de trabajadores, obras, asistencias, préstamos y el cálculo de planillas y boletas de pago para empresas constructoras. Proyecto final de **TECSUP** (Diseño y Desarrollo de Software, Ciclo VI).

## Características

- Autenticación con **JWT** y contraseñas con **BCrypt**; roles `Admin`, `Contador` y `RRHH`.
- CRUD de cargos, obras y trabajadores (pago mensual o jornal diario).
- Registro de asistencias (faltas, tardanzas, horas extras) y préstamos o adelantos.
- Planillas semanales, quincenales o mensuales con boletas desglosadas en ingresos, descuentos y aportes.
- Reportes de costos por obra, resumen de planilla y boleta individual.
- Documentación interactiva con **Swagger**.

## Arquitectura

| Proyecto | Responsabilidad |
|---|---|
| `Planillas.Domain` | Entidades, excepciones e interfaces del negocio |
| `Planillas.Application` | Casos de uso con CQRS (MediatR) y DTOs |
| `Planillas.Infrastructure` | EF Core + MySQL, repositorios, Unit of Work, JWT |
| `Planillas.API` | Controladores REST, middleware y configuración |
| `Planillas.Frontend` | Cliente web ligero (HTML, Bootstrap, JS), fuera del `.sln` |

**Tecnologías:** ASP.NET Core, MediatR 14.3.0, Entity Framework Core con `MySql.EntityFrameworkCore`, BCrypt.Net-Next 4.0.3 y Swashbuckle 7.2.0.

## Ejecución

Requisitos: .NET SDK 10 y MySQL.

```bash
git clone <URL_DEL_REPOSITORIO>
cd <CARPETA_DEL_REPOSITORIO>
dotnet restore Proyecto_Final.sln

# Configurar secretos (no subir credenciales al repositorio)
cd Planillas.API
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=<BD>;User=<USUARIO>;Password=<PASSWORD>;"
dotnet user-secrets set "Jwt:Key" "<CLAVE_LARGA_Y_ALEATORIA>"

dotnet run
```

Al iniciar se crean los roles y el usuario `admin`. Abre `/swagger` para probar los endpoints.

## Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/Auth/login` | Devuelve el JWT, el rol y la expiración |
| CRUD | `/api/Cargos`, `/Obras`, `/Trabajadores`, `/Asistencias`, `/Prestamosadelantos` | Maestros e incidencias |
| POST | `/api/Planillas` | Procesa una planilla |
| PATCH | `/api/Planillas/{id}/estado` | Cambia el estado de la planilla |
| GET | `/api/Reportes/costos-por-obra` | Costo neto por obra |
| GET | `/api/Reportes/resumen-planilla/{id}` | Totales de la planilla |
| GET | `/api/Reportes/boleta/{id}` | Boleta individual |

## Cálculo de la planilla

- **Valor día:** `RemuneracionBase` (jornal) o `RemuneracionBase / 30` (mensual); **valor hora** = valor día / 8.
- **Ingresos:** `valorDia * diasLaborados` + horas extras (`horas * valorHora * 1.25`).
- **Descuentos:** tardanzas, pensión (13 %) y cuota de préstamo o adelanto.
- **Aporte del empleador:** EsSalud (9 %).
- **Neto a pagar:** `max(0, ingresos - descuentos)`.

## Mejoras pendientes

- [ ] Alinear los `ENUM` de MySQL con los estados usados en C#.
- [ ] Controlar saldo y cuotas pagadas de los préstamos.
- [ ] Proteger `POST /api/Auth/register` por rol y retirar credenciales del código.
- [ ] Desarrollar un frontend completo e integrarlo al repositorio.
- [ ] Agregar pruebas, validaciones con FluentValidation y exportación de boletas a PDF o Excel.

## Integrantes

Aguilar Arosquipa, Esteban Blas · Alvarado Álvarez, Piero Jesús · Nina Leandres, Jorge Steven
