<p align="center">
  <img src="docs/banner-en.svg" alt="Tecno Casas, real estate platform" width="100%" />
</p>

# Tecno Casas

[Español](README.es.md)

Real estate platform for houses and farms in Costa Rica. Live at **[tecnocasascr.com](https://tecnocasascr.com)**.

Visitors browse the catalog, save favorites, compare properties and contact the agency on WhatsApp. The owner publishes and edits listings from a private admin panel. The source code is private because it belongs to a client; this repository documents the project.

![Home page](docs/home.png)

## What it does

- **Catalog and search** by operation (rent or sale), property type and free text.
- **Property pages** with photo gallery, location and a one-tap WhatsApp inquiry with a prefilled message.
- **Favorites and comparison** stored in the browser, no account needed.
- **Two languages**, Spanish and English. Texts the owner edits are translated automatically and cached.
- **Two currencies**: prices in colones with the dollar equivalent, using the official exchange rate with fallbacks.
- **Share previews**: a light 1200x630 image is generated per property so links look right on WhatsApp.
- **Photo handling**: large uploads are resized before they are stored.
- **Mobile first**: dedicated layout with a sticky contact bar on property pages.
- **Admin panel** to create, edit and delete properties and photos and to edit page content.

| Property page | Mobile |
|---|---|
| ![Property page](docs/detail.png) | <img src="docs/mobile.png" width="260" alt="Mobile home page"> |

## Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2, Laravel 12 |
| Views | Blade, CSS and JavaScript per module, built with Vite |
| Database | MySQL |
| Maps | MapLibre GL and Leaflet |
| Hosting | DreamHost shared hosting |
| CI/CD | GitHub Actions |

## Architecture

Controllers stay thin and delegate to services:

- `PropiedadService` creates and updates properties and their photos inside a transaction.
- `WhatsappService` builds the inquiry link from one number in the environment config.
- `TipoCambio` reads the official exchange rate, with two fallbacks and a short cache.
- `Traductor` translates owner-edited text to English and caches the result.
- `ImagenCompartir` and `ReducirImagen` generate share previews and shrink uploads.

Form requests validate the admin input, and enums hold the fixed operation and type values.

## Deployment

Every push to `main` runs a workflow that:

1. installs dependencies and runs the test suite,
2. builds the frontend assets,
3. uploads the code to the server over SSH with `rsync`,
4. backs up the database, installs and runs migrations.

Tests use an in-memory database and cover the public site, the admin panel, WhatsApp links and image reduction.

## Author

Designed and built by [Denilson Quesada Chaves](https://github.com/DenilsonCR).
