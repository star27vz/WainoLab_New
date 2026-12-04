# WainoLab — Sitio web

Sitio estático construido con [Astro](https://astro.build).

## Comandos

| Comando           | Acción                                   |
| :---------------- | :--------------------------------------- |
| `npm install`     | Instala dependencias                     |
| `npm run dev`     | Servidor local en `localhost:4321`       |
| `npm run build`   | Genera el sitio en `./dist/`             |
| `npm run preview` | Previsualiza la build antes de publicar  |

## Estructura

```text
public/logo.png            Logo (también usado como favicon)
src/assets/images/         Fotos e imágenes (Astro las optimiza a WebP)
src/styles/global.css      Paleta, tipografía, botones y animaciones
src/layouts/Layout.astro   <head>, header, footer y animaciones de aparición
src/components/            Header y Footer
src/pages/                 index, team (Miembros), servicios, blog
```

## Añadir la foto de un miembro

1. Copia la foto en `src/assets/images/`.
2. En `src/pages/team.astro`, impórtala (`import ana from "../assets/images/ana.jpg";`).
3. Asígnala en el campo `image` del miembro. Si `image` es `null` se muestran sus iniciales.
