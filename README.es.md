<p align="center">
  <img src="docs/banner-es.svg" alt="Tecno Casas, plataforma inmobiliaria" width="100%" />
</p>

# Tecno Casas

[English](README.md)

Plataforma inmobiliaria de casas y fincas en Costa Rica. En línea en **[tecnocasascr.com](https://tecnocasascr.com)**.

Los visitantes exploran el catálogo, guardan favoritos, comparan propiedades y contactan a la agencia por WhatsApp. El dueño publica y edita desde un panel privado. El código es privado porque pertenece a un cliente; este repositorio documenta el proyecto.

![Página de inicio](docs/home.png)

## Qué hace

- **Catálogo y búsqueda** por operación (alquiler o venta), tipo de propiedad y texto libre.
- **Ficha de propiedad** con galería, ubicación y consulta por WhatsApp con mensaje prellenado.
- **Favoritos y comparación** guardados en el navegador, sin cuenta.
- **Dos idiomas**, español e inglés. Los textos que edita el dueño se traducen solos y se guardan en caché.
- **Dos monedas**: precios en colones con su equivalente en dólares, usando el tipo de cambio oficial con respaldos.
- **Vista previa al compartir**: se genera una imagen liviana de 1200x630 por propiedad para que los enlaces se vean bien en WhatsApp.
- **Fotos**: las imágenes grandes se reducen antes de guardarse.
- **Pensado para celular**: diseño propio con barra de contacto fija en la ficha.
- **Panel de administración** para crear, editar y borrar propiedades y fotos, y editar el contenido de la página.

| Ficha de propiedad | Celular |
|---|---|
| ![Ficha de propiedad](docs/detail.png) | <img src="docs/mobile.png" width="260" alt="Inicio en celular"> |

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | PHP 8.2, Laravel 12 |
| Vistas | Blade, CSS y JavaScript por módulo, compilados con Vite |
| Base de datos | MySQL |
| Mapas | MapLibre GL y Leaflet |
| Hosting | DreamHost compartido |
| CI/CD | GitHub Actions |

## Arquitectura

Los controladores son delgados y delegan en servicios:

- `PropiedadService` crea y actualiza propiedades y sus fotos dentro de una transacción.
- `WhatsappService` arma el enlace de consulta desde un solo número en la configuración.
- `TipoCambio` lee el tipo de cambio oficial, con dos respaldos y una caché corta.
- `Traductor` traduce al inglés el texto que edita el dueño y guarda el resultado.
- `ImagenCompartir` y `ReducirImagen` generan las vistas previas y reducen las subidas.

Los form requests validan lo que entra por el panel y los enums guardan los valores fijos de operación y tipo.

## Despliegue

Cada push a `main` ejecuta un flujo que:

1. instala dependencias y corre las pruebas,
2. compila los recursos del frontend,
3. sube el código al servidor por SSH con `rsync`,
4. respalda la base de datos, instala y ejecuta las migraciones.

Las pruebas usan una base en memoria y cubren el sitio público, el panel, los enlaces de WhatsApp y la reducción de imágenes.

## Autor

Diseñado y construido por [Denilson Quesada Chaves](https://github.com/DenilsonCR).
