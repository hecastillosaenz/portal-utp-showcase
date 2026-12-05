# Portal de Trabajo UTP

**Una bolsa de empleo que conecta a estudiantes de la Universidad Tecnológica de Panamá con empresas.**

Los estudiantes exploran ofertas, se postulan y siguen el estado de cada postulación. Los administradores gestionan empresas, ofertas y postulaciones desde un panel propio. Fue un MVP académico, desarrollado entre julio y diciembre de 2025.

Este repositorio es una vitrina: **no contiene el código fuente**.

> Las capturas muestran datos de demostración. Las ofertas y los salarios son ficticios; las empresas que aparecen no participaron ni respaldan el proyecto.

![Página de inicio con el buscador y las últimas oportunidades](capturas/inicio.png)

## Para estudiantes

| Búsqueda de ofertas | Seguimiento de postulaciones |
|---|---|
| ![Lista de ofertas con el detalle de la seleccionada](capturas/ofertas.png) | ![Postulaciones con su estado](capturas/mis-postulaciones.png) |

## Para administradores

![Panel administrativo con indicadores y acciones rápidas](capturas/panel-admin.png)

| Gestión de ofertas | Gestión de postulaciones |
|---|---|
| ![Tabla de ofertas](capturas/gestion-ofertas.png) | ![Tabla de postulaciones](capturas/gestion-postulaciones.png) |

## Cómo está hecho

```mermaid
flowchart LR
    N["Navegador<br/>Bootstrap y JavaScript"] --> A["PHP con arquitectura MVC"]
    A --> D[("MySQL<br/>9 tablas")]
```

**Stack:** PHP (MVC, sin framework) · MySQL · Bootstrap · JavaScript

## Mi rol

Lideré un equipo de 5 personas hasta entregar el MVP. Diseñé el modelo relacional, con una relación de muchos a muchos entre ofertas y habilidades, y definí la arquitectura MVC y la gestión del desarrollo. La mayor parte del SQL se programó con asistencia de IA.

## Qué aprendí

El modelo de datos y la arquitectura son lo que sostiene un MVP, la trazabilidad debe estar en el diseño desde el inicio, y liderar un equipo pide estrategia de gestión además de la parte técnica.

---

**Helio Castillo** · [GitHub](https://github.com/hecastillosaenz) · [LinkedIn](https://linkedin.com/in/castillohelio)
