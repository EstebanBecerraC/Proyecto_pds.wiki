# CrowdStarter

CrowdStarter es una plataforma de financiamiento colectivo que permite a los usuarios crear, publicar y apoyar campañas mediante aportes simulados.

El proyecto fue desarrollado para aplicar conceptos de desarrollo de software, gestión de historias de usuario y pruebas funcionales.

---

## Objetivo del proyecto

Facilitar la publicación y difusión de proyectos, permitiendo que otros usuarios conozcan sus detalles y contribuyan económicamente a su realización.

---

## Funcionalidades principales

- Registro e inicio de sesión de usuarios.
- Creación de campañas.
- Visualización del catálogo de campañas activas.
- Búsqueda por título o descripción.
- Visualización del detalle completo de una campaña.
- Edición de campañas en estado Borrador.
- Eliminación de borradores.
- Cancelación de campañas activas.
- Simulación de aportes en CLP.
- Actualización del progreso de financiamiento.
- Historial de aportes por campaña.

---

## Historias de usuario

| HU | Funcionalidad |
|---|---|
| [[HU-00 Registro e inicio de sesión]] | Autenticación y registro de usuarios |
| [[HU-01 Crear una campaña]] | Creación de campañas como borrador |
| [[HU-02 Listar campañas]] | Catálogo de campañas activas |
| [[HU-03 Visualizar detalle]] | Vista detallada de una campaña |
| [[HU-04 Buscar campañas]] | Búsqueda por título o descripción |
| [[HU-05 Editar campaña]] | Edición de campañas en borrador |
| [[HU-06 Eliminar o cancelar campaña]] | Eliminación y cancelación de campañas |
| [[HU-07 Realizar aporte]] | Simulación de aportes en CLP |
| [[HU-08 Historial de aportes]] | Listado de aportes por campaña |

---

## Tecnologías utilizadas

### Frontend

- Vue.js
- Vite
- HTML
- CSS
- JavaScript

### Backend

- Bun
- JavaScript
- SQLite

### Pruebas

- Bun Test
- Cypress
- Pruebas funcionales manuales en navegador

### Control de versiones

- Git
- GitHub
- GitHub Wiki

---

## Estados de una campaña

Las campañas pueden encontrarse en los siguientes estados:

| Estado | Descripción |
|---|---|
| `Borrador` | La campaña todavía puede ser editada o eliminada por su creador |
| `Activa` | La campaña aparece en el catálogo y puede recibir aportes |
| `Cancelada` | La campaña fue retirada y ya no puede recibir aportes |

---

## Flujo principal

1. El usuario crea una cuenta o inicia sesión.
2. El usuario crea una campaña.
3. La campaña queda guardada como `Borrador`.
4. El creador puede editarla, eliminarla o activarla.
5. Al activarse, aparece en el catálogo público para usuarios autenticados.
6. Otros usuarios pueden revisar su detalle y realizar aportes.
7. Cada aporte actualiza el progreso de financiamiento.
8. Los aportes aparecen en el historial de la campaña.
9. El creador puede cancelar una campaña activa.

---

## Instalación y ejecución

### Requisitos

- Git
- Bun

### Clonar el repositorio

```bash
git clone https://github.com/EstebanBecerraC/Proyecto_pds.git
cd Proyecto_pds
