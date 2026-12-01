# MiTec

Sitio académico de la Unidad 2 de DevOps sobre el Instituto Tecnológico Superior Zacatecas Norte. Reúne en un mismo portal información institucional, oferta educativa, servicios y preguntas frecuentes.

## Abrir el sitio

Abre [`index.html`](index.html) en el navegador y usa el menú para recorrer las secciones. La referencia del proyecto es el [sitio del ITSZN](https://www.itszn.edu.mx/).

## Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| [`index.html`](index.html) | Portada y navegación principal. |
| [`conocenos.html`](conocenos.html) | Filosofía institucional y directorio. |
| [`oferta.html`](oferta.html) | Carreras y modalidades. |
| [`servicios.html`](servicios.html) | Control Escolar, Moodle y Bolsa de Trabajo. |
| [`faq.html`](faq.html) | Preguntas frecuentes. |
| [`cvu-brayan.html`](cvu-brayan.html) | Página del CVU que se integró en el ejercicio de pull requests. |
| [`css/estilos.css`](css/estilos.css) | Estilos compartidos por el sitio. |
| `README.md` | Estructura, convenciones y proceso de revisión. |

## Estándar de uso

### Nombres de archivos y ramas

- Usa minúsculas y guiones para separar palabras en archivos y ramas. Conserva la extensión que corresponda. Por ejemplo, `cvu-brayan.html`.
- Usa abreviaturas reconocibles como `cvu`, `faq` y `sce`. Añade una palabra que indique la sección o su propósito si hace falta.
- Trabaja cada sección en una rama `feature/<seccion>`, por ejemplo `feature/oferta`. Usa `fix/<tema>` para correcciones y `docs/<tema>` para documentación.

### Versiones

Identifica las entregas aprobadas con etiquetas `vMAYOR.MENOR.PARCHE`, según [Versionado Semántico 2.0.0](https://semver.org/lang/es/).

- **Mayor.** Cambios que rompen rutas o enlaces existentes.
- **Menor.** Secciones o funciones nuevas que conservan las rutas existentes.
- **Parche.** Correcciones de enlaces, texto o estilos sin cambios incompatibles.

Por ejemplo, `v1.0.1` identifica una corrección de `v1.0.0`. El CCB asigna la etiqueta a un commit integrado en `main` al preparar una entrega.

### Mensajes de commit

Usa un cambio por commit y un mensaje breve con el formato `tipo: acción`, con un verbo en imperativo que describa el cambio.

- `feat: agrega la sección de modalidades`
- `fix: corrige el enlace a Control Escolar`
- `docs: documenta el flujo de revisión`

## Flujo de control de cambios

1. Actualiza `main` y crea la rama de tu sección.
2. Haz commits pequeños y sube tus avances al final de cada sesión de trabajo.
3. Abre un pull request hacia `main`. Explica qué cambió, qué páginas afecta y cómo lo probaste.
4. El Comité de Control de Cambios (CCB) revisa el cambio y la navegación. Si pide ajustes, agrégalos a la misma rama y avisa en el pull request.
5. El CCB fusiona el cambio aprobado. Si rechaza la solicitud, registra el motivo en el pull request. Resuelve los conflictos en la rama antes de integrar.

## Verificación y evidencias

- Abre Inicio y navega por Conócenos, Oferta educativa, Servicios y FAQ. Comprueba que cada página carga sus estilos y que el menú conserva el acceso a las demás.
- En **Commits**, muestra el autor y el historial del cambio. En **Pull requests**, abre la solicitud para mostrar la rama, los archivos afectados y el estado de la integración.
- [Pull request #1 · CVU de Brayan](https://github.com/ThailyAguilar/MiTec/pull/1).
- [Pull request #2 · Sitio MiTec](https://github.com/ThailyAguilar/MiTec/pull/2).
