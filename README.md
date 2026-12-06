# Portfolio

Código de una versión del portfolio personal de **Alain Joel Tubun Torosina**, Full-Stack Developer junior (Angular, TypeScript, Go).

**Web en producción:** https://atorosina.es

> **Nota:** la web que está publicada en https://atorosina.es es una versión más reciente que no corresponde a este repositorio. Este repo contiene una versión anterior hecha con Angular 20.

*Source of an earlier version of my personal portfolio (Angular 20). The live site at https://atorosina.es is a newer version.*

## Qué contiene este repositorio

- Angular 20 (CLI 20.3.5) con TypeScript 5.9
- Tailwind CSS 4 y PrimeNG (tema Aura)
- Internacionalización con `@ngx-translate` (ES/EN, ficheros en `src/assets/i18n/`)
- Carga diferida de secciones con `@defer`
- Dockerfile multi-etapa (build con Node 22 y servido con Nginx) y `nginx.conf` con gzip, caché de estáticos y fallback de SPA
- `robots.txt` y `sitemap.xml`

## Requisitos

- Node.js 22 y npm
- Docker (opcional)

## Desarrollo

```bash
npm install
npm start          # ng serve → http://localhost:4200/
```

## Build

```bash
npm run build      # build de producción en dist/porfolio/browser
```

## Con Docker

```bash
docker build -t portfolio .
docker run --rm -p 8080:80 portfolio
```

Después abre http://localhost:8080/.

## Tests

```bash
npm test           # Karma + Jasmine (ng test)
```

## Contacto

- Web: https://atorosina.es
- LinkedIn: https://www.linkedin.com/in/joelsitovs/
