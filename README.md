# La Blanchett

Web de La Blanchett, hecha con [Astro](https://astro.build) y editable con [Pages CMS](https://pagescms.org).

## Para editar contenido (sin código)

Entra en **https://app.pagescms.org**, elige este repositorio y edita **Planes** o **Datos de la web**. Al guardar, la web se actualiza sola en 1–2 minutos.

## Cómo está organizado

| Qué | Dónde |
| --- | --- |
| Planes (uno por archivo) | `src/content/planes/*.md` |
| Lema, Instagram, correo, feed | `src/data/sitio.json` |
| Carteles y vídeos subidos | `public/media/` |
| Logos y favicon | `public/logos/`, `public/favicon.png` |
| Diseño de la página | `src/pages/index.astro`, `src/estilos.css` |
| Configuración del editor | `.pages.yml` |
| Publicación automática | `.github/workflows/publicar.yml` |
| Página de artistas y formulario Tally | `src/components/Artistas.astro` |
| Navegación y pie compartidos | `src/components/Navegacion.astro`, `src/components/Pie.astro` |

## Propuestas artísticas

«Participar» abre el desplegable del formulario en la portada. También existe `/artistas/` (y `/ca/artistas/`, `/en/artistas/`).
Por defecto se integra https://tally.so/r/jeaVy1 y se ofrece un enlace directo como alternativa.
Las respuestas, las preguntas, el aviso de privacidad y el diseño interno se gestionan en Tally; no se guardan en este repositorio.
En **Datos de la web → Formulario de artistas**, se pueden guardar enlaces distintos para castellano, catalán e inglés.
Para traducir las preguntas, duplicá el formulario en Tally, traducí su contenido y publicá cada copia. En Tally, **Settings → Language** traduce los mensajes automáticos, no las preguntas escritas.
Si no se configura un idioma, se muestra el formulario castellano con un aviso. El formulario solo se carga al abrir el desplegable; sin JavaScript queda disponible el enlace directo.

## Ajustes desde el CMS

- **Datos de la web → Nosotras:** actualizá las cifras de tardeos/fiestas, ediciones de Íntima e Interactiva y asistentes por edición.
- **Álbumes de fotos → Evento y Fecha del evento / edición:** elegí el evento asociado y la fecha real de esa edición. Ambos aparecen en la galería, la cabecera del álbum y el visor. La fecha no se deduce de la fecha actual del plan: un mismo evento puede tener varias ediciones.
- **Planes → Cartel:** se conserva la proporción original, incluidos formatos 1080 × 1350 y 1127 × 2008. Al tocarlo se abre completo; Escape o Cerrar vuelve al evento.
- **Galería:** en el visor se puede deslizar horizontalmente, usar las flechas sobre la foto o las flechas del teclado. El desplazamiento vertical y el zoom con dos dedos no cambian de foto.

## Publicación

GitHub Actions construye y publica la web en GitHub Pages:

- cada vez que hay un cambio en `main`,
- todos los días a las 05:00 UTC, para que los planes pasados desaparezcan solos,
- a mano, desde la pestaña **Actions → Publicar la web → Run workflow**.

En **Settings → Pages**, la opción **Source** tiene que estar en **GitHub Actions**.

> GitHub pausa las tareas programadas de los repositorios sin actividad durante 60 días. Si eso pasa, aparece un aviso en la pestaña Actions para reactivarlas.

## Trabajar en local

```bash
npm install
npm run dev
```
