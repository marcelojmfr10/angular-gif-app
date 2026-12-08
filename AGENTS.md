# AGENTS.md — 03-gifs-app

Buscador de GIFs (Giphy) con tendencias, búsqueda e historial.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.8
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/gifs/pages/` | dashboard, trending, search, history |
| `src/app/gifs/components/` | side-menu y gif-list |
| `src/app/gifs/services/` | `gifs.service.ts`: consumo de Giphy |
| `src/app/gifs/mapper/` | Respuesta Giphy → `Gif` |
| `src/app/shared/` | Estado de scroll |
| `src/environments/` | URL y API key de Giphy |

## Arquitectura

- Organización por feature (`gifs/`). Layout `dashboard` con rutas hijas lazy (`loadComponent`).
- Flujo: página → `GifsService` (HttpClient) → `GifMapper` → componentes.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.
- Estilos con Tailwind 4 (`.postcssrc.json`).

## Precauciones

- La API key de Giphy va en `src/environments/`.

Más detalle en [README.md](./README.md).
