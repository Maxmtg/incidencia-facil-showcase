# Incidencia Fácil

### Plataforma SaaS para gestionar incidencias mediante códigos QR

[Visitar la web](https://incidenciafacil.com)

Incidencia Fácil permite que comunidades, alojamientos, negocios y equipos de mantenimiento reciban, organicen y sigan incidencias desde un panel privado.

Las personas pueden comunicar un problema escaneando un código QR, sin necesidad de registrarse.

---

## El problema

En muchos entornos, las incidencias se comunican mediante llamadas, mensajes de WhatsApp, notas o conversaciones informales.

Esto provoca:

* pérdida de información;
* falta de seguimiento;
* mensajes duplicados;
* dificultad para asignar responsables;
* ausencia de historial;
* poca visibilidad sobre el estado real de cada incidencia.

## La solución

Incidencia Fácil centraliza el proceso completo:

1. El usuario escanea un código QR.
2. Completa un formulario público.
3. La incidencia aparece en el panel privado.
4. El equipo la clasifica, asigna y actualiza.
5. El usuario puede consultar su evolución mediante un enlace seguro.
6. El sistema conserva el historial y genera informes.

---

## Funcionalidades principales

* Reporte público mediante QR sin registro.
* Formularios adaptados a móvil.
* Subida de fotografías.
* Panel privado de gestión.
* Vistas de lista y Kanban.
* Estados, prioridades y categorías.
* Asignación de responsables.
* Historial de actividad.
* Seguimiento público mediante enlaces seguros.
* Gestión de varias organizaciones.
* Usuarios, roles y permisos.
* Seguridad mediante Row Level Security.
* Notificaciones por correo electrónico.
* Informes PDF y exportaciones.
* Gestión de planes y suscripciones con Stripe.
* Despliegue en Cloudflare.

---

## Arquitectura general

```text
Usuario público
      │
      ▼
Formulario mediante QR
      │
      ▼
Supabase Edge Functions
      │
      ├── Validación y seguridad
      ├── Base de datos PostgreSQL
      ├── Almacenamiento de imágenes
      └── Notificaciones
      │
      ▼
Panel privado React
      │
      ├── Gestión de incidencias
      ├── Usuarios y organizaciones
      ├── Informes
      └── Seguimiento operativo
```

---

## Tecnologías

### Frontend

* React
* JavaScript
* Vite
* CSS responsive

### Backend y datos

* Supabase
* PostgreSQL
* SQL
* Supabase Auth
* Storage
* Edge Functions
* Row Level Security

### Integraciones y despliegue

* Stripe
* Resend
* Cloudflare Pages
* Cloudflare Turnstile
* Git y GitHub

---

## Seguridad

El sistema incorpora:

* separación de datos por organización;
* control de acceso mediante roles;
* políticas Row Level Security;
* validación de formularios públicos;
* protección antiabuso;
* enlaces públicos con tokens seguros;
* secretos y credenciales gestionados únicamente en backend.

---

## Mi participación

He diseñado y desarrollado Incidencia Fácil de extremo a extremo:

* definición del producto;
* arquitectura funcional y técnica;
* diseño de experiencia de usuario;
* desarrollo frontend;
* implementación de backend;
* modelado de datos;
* autenticación y permisos;
* integraciones;
* despliegue;
* pruebas y evolución del producto.

---

## Estado del proyecto

Producto activo y en evolución.

El código fuente principal se mantiene en un repositorio privado porque Incidencia Fácil es un producto SaaS comercial.

Este repositorio público funciona únicamente como caso de estudio y presentación técnica.

---

## Enlaces

* Web: [incidenciafacil.com](https://incidenciafacil.com)
* LinkedIn: [Víctor Fernández Lamela](https://www.linkedin.com/in/v%C3%ADctor-fern%C3%A1ndez-lamela-2245a396/)
* GitHub: [Maxmtg](https://github.com/Maxmtg)

---

## Autor

**Víctor Fernández Lamela**

Desarrollador de Software especializado en productos SaaS, automatización e integración de sistemas.
