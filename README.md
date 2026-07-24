# Disc Golf LATAM

Revista digital mensual, en español, dedicada al disc golf en toda Latinoamérica — un proyecto de **Desde La Línea (DLL)**, con el respaldo del programa Marco Polo de la PDGA.

🔗 **Sitio en vivo:** https://desdelalinea.github.io/disc-golf-latam/

Cada edición reúne entrevistas a jugadores, TDs y coordinadores de país; resultados y agenda de torneos; noticias de canchas nuevas; reglamento explicado sin jerga; y una sección de comunidad construida con lo que envía la propia audiencia.

## Estructura del sitio

| Archivo | Qué es |
|---|---|
| `index.html` | La edición **en curso**. Se reemplaza cada mes. |
| `archivo.html` | Índice — conecta la edición actual con el archivo retrospectivo y las ediciones mensuales pasadas. |
| `disc-golf-latam-archivo-2021.html` … `2025.html` | Retrospectiva anual 2021–2025: el precedente documentado sobre el que arrancó esta revista, con fuentes públicas de la PDGA citadas en cada edición. |
| `edicion-AAAA-MM.html` | Ediciones mensuales ya cerradas, archivadas a medida que se publican (todavía no hay ninguna). |
| `images/` | Fotos usadas en las ediciones, organizadas por mes. |

Todas las páginas comparten el mismo menú de navegación (**☰ Ediciones**, arriba a la derecha) para moverse entre la edición actual, el archivo anual y las ediciones mensuales.

## Cómo funciona el contenido

Cada página tiene, cerca del final del HTML, un objeto `EDICION` en JavaScript con todo el contenido de esa edición (historias, resultados, canchas, corresponsales, etc.). El resto del archivo es la plantilla — no cambia de mes a mes. Editar una edición es editar ese objeto, no el diseño.

## Contribuir contenido

Este repositorio no recibe pull requests externos. La forma de aportar contenido es a través del formulario de corresponsales de cada país — escribí a **desdelalinea.tv@gmail.com** si querés ser corresponsal de tu país.

## Créditos y fuentes

- Diseño, desarrollo y edición: Desde La Línea (DLL) — Medellín, Colombia.
- Contenido retrospectivo 2021–2025: construido con fuentes públicas de la PDGA (pdga.com) y medios especializados, citadas en cada edición correspondiente.
- Programa Marco Polo — Professional Disc Golf Association (PDGA).

## Licencia

Todo el contenido editorial (texto, datos de las ediciones) es © Desde La Línea. El código de la plantilla puede reutilizarse citando la fuente; escribí antes de reutilizarlo para un proyecto comercial.
