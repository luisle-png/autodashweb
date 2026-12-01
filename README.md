# AutoDash Web

Aplicación web de tablero y navegación para vehículos.

## Desarrollo local

```sh
npm ci
npm run dev
```

Para validar la compilación de producción:

```sh
npm run build
```

## Publicación en GitHub Pages

El workflow de GitHub Actions publica automáticamente `dist/` cada vez que se actualiza la rama `main`. La ruta base de Vite está configurada para este repositorio.

La primera vez, en GitHub abre **Settings → Pages → Build and deployment**, selecciona **GitHub Actions** como fuente y guarda. Después de que finalice correctamente la acción, la aplicación estará en:

<https://luisle-png.github.io/autodashweb/>
