# Casilla Electrónica · Colegio Remigio Silva

Aplicación web para que un colegio envíe **comunicados y documentos** a padres de familia, docentes y personal, con **acuse de lectura**: el colegio sabe quién leyó cada comunicado y cuándo.

> Proyecto académico (tesis de pregrado en Ingeniería de Computación, UNPRG, 2026) desplegado en **Microsoft Azure**.

![Bandeja del padre de familia con acuse de lectura](docs/bandeja-padre.png)

---

## 🔗 Demo en vivo

**https://mango-ocean-04ee86d0f.5.azurestaticapps.net**

| Rol | Usuario (DNI) | Contraseña |
|---|---|---|
| Docente | `99000001` | `Demo2026*` |
| Padre de familia | `99000002` | `Demo2026*` |

- Prueba el flujo completo: entra como **Docente**, envía un comunicado a *6.° B Primaria*; luego entra como **Padre** y ábrelo; vuelve al docente y revisa en **Enviados** que figura como leído.
- La demo usa **solo datos ficticios**. Por favor, no ingreses datos personales reales.
- Corre en planes gratuitos de Azure: el **primer acceso puede tardar ~30 segundos** mientras el servidor se activa.

---

## 🎯 Problema que resuelve

En muchos colegios los comunicados se envían en papel (agenda, cuaderno de control) o por grupos de WhatsApp: se pierden, llegan tarde y no hay forma de saber quién los leyó. La casilla electrónica centraliza la comunicación institucional en una sola plataforma, con registro de lectura y documentos adjuntos.

**Usuarios:** dirección y personal administrativo, docentes y padres de familia.

---

## ✨ Funcionalidades

**Padres de familia**
- Bandeja de entrada con comunicados leídos / no leídos y prioridad (normal o urgente).
- Acuse de lectura automático al abrir un comunicado.
- Descarga de documentos adjuntos e historial con filtros.
- Diseño adaptable para celular.

**Docentes y personal administrativo**
- Redacción de comunicados a una persona, a una o varias secciones o a toda la comunidad.
- Adjuntos (PDF, Word, Excel, imágenes; hasta 10 MB) y borradores.
- Seguimiento de lectura por comunicado (quién leyó y cuándo) y anulación con motivo.

**Administrador**
- Gestión de usuarios y estudiantes, con **carga masiva desde Excel**.
- **Roles y permisos** configurables por opción de menú.
- Reportes de lectura por sección y tiempo hasta la lectura, exportables a PDF y Excel.

**Seguridad**
- Autenticación con tokens (Laravel Sanctum) y expiración de sesión.
- Bloqueo temporal tras 5 intentos fallidos.
- Recuperación de contraseña por correo.
- Validaciones en el frontend, en la API y en la base de datos (restricciones CHECK).

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Angular 22 (signals, componentes standalone), TypeScript, SCSS |
| Backend | Laravel 13 · PHP 8.4 · API REST · Laravel Sanctum |
| Base de datos | Microsoft SQL Server (Azure SQL Database): 23 tablas, vistas, función y procedimiento almacenado |
| Pruebas | Pruebas automatizadas de backend (PHPUnit, más de 40) y de frontend (15 pruebas unitarias) |
| CI/CD | GitHub Actions |
| Nube | Azure Static Web Apps · Azure App Service (Linux) · Azure SQL Database |
| Diseño | Figma (prototipos) · FigJam (procesos y modelo de datos) |
| Metodología | Scrum: 9 historias de usuario en 4 sprints |

---

## ☁️ Arquitectura de despliegue

```mermaid
flowchart LR
    U["👤 Usuarios<br/>navegador / celular"] -->|HTTPS| SWA

    subgraph AZ["Microsoft Azure"]
        SWA["Azure Static Web Apps<br/>Frontend Angular"]
        APP["Azure App Service (Linux)<br/>API REST Laravel · PHP 8.4"]
        DB[("Azure SQL Database<br/>SQL Server")]
        SWA -->|"API REST + token"| APP
        APP -->|"consultas parametrizadas"| DB
    end

    APP -.->|"SMTP"| MAIL["✉️ Correo<br/>recuperación de contraseña"]

    subgraph GH["GitHub"]
        REPO["Repositorio privado"] --> GA["GitHub Actions<br/>pruebas · build · deploy"]
    end

    GA -->|"despliegue continuo"| SWA
    GA -->|"despliegue continuo"| APP
```

- **CI/CD:** cada *push* a la rama principal ejecuta las pruebas, compila el frontend y publica frontend y backend en Azure.
- **Configuración segura:** credenciales y cadenas de conexión como variables de entorno del App Service; nunca en el código.
- **Costo controlado:** planes gratuitos (Static Web Apps Free, App Service F1, oferta gratuita de Azure SQL con pausa automática) y alerta de presupuesto.

---

## 📸 Cómo usarlo

**1. Iniciar sesión** con DNI o correo.

![Inicio de sesión](docs/login.png)

**2. El docente redacta el comunicado** y elige los destinatarios por persona, sección o toda la comunidad.

![Redactar comunicado](docs/redactar.png)

**3. El padre lo recibe en su bandeja.** Al abrirlo, se registra el acuse de lectura.

![Inicio del padre de familia](docs/inicio-padre.png)

**4. El docente ve quién leyó y cuándo.**

![Seguimiento de lectura](docs/enviados-lectura.png)

**5. También desde el celular.**

<img src="docs/bandeja-celular.png" alt="Bandeja en celular" width="300">

---

## 🔒 Sobre el código fuente

El código fuente se mantiene en un **repositorio privado** porque es un proyecto académico desarrollado en equipo como parte de una tesis. Este repositorio es una vitrina del proyecto: documenta su funcionamiento, la arquitectura y el despliegue, y enlaza a la demo en vivo.

---

## 👤 Autor

**Henrry D. Monge Castro** — Senior Software Engineer (full stack)

[LinkedIn](https://www.linkedin.com/in/henrrymongecastro/)
