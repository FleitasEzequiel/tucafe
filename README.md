# Astro Template

Este es un template base para crear proyectos web utilizando **Astro**, **React**, y **Tailwind CSS**. 

## Características Principales

- **Astro**: Framework web orientado al rendimiento que envía cero JavaScript por defecto.
- **React Integrado**: Soporte para componentes de React listo para usar.
- **Tailwind CSS (Vite)**: Motor de estilos utility-first preconfigurado utilizando la integración de Tailwind para Vite.


## Tecnologías Incluidas

- [Astro](https://astro.build/)
- [React](https://react.dev/)
- [Tailwind CSS v4](https://tailwindcss.com/)

## Inicio Rápido

1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Inicia el servidor de desarrollo en `localhost:4321`:
   ```bash
   npm run dev
   ```

## Comandos Disponibles

Todos los comandos se ejecutan desde la raíz del proyecto usando `npm`:

| Comando             | Acción                                                 |
| :------------------ | :----------------------------------------------------- |
| `npm install`       | Instala las dependencias del proyecto.                 |
| `npm run dev`       | Inicia el servidor de desarrollo local a [localhost:4321](http://localhost:4321). |
| `npm run build`     | Compila el sitio de Astro optimizado para producción en `dist/`. |
| `npm run preview`   | Previsualiza localmente el sitio compilado.            |

## Estructura de Proyecto

```text
/
├── public/                 # Contenido estático sin procesar (favicon, etc)
├── src/
│   ├── components/         # Componentes Astro y React
│   ├── layouts/            # Plantillas de diseño base (Layout.astro)
│   ├── pages/              # Enrutamiento basado en archivos (index.astro, etc)
│   └── styles/             # Archivos CSS globales
├── astro.config.mjs        # Configuración principal de Astro
└── package.json            # Dependencias y scripts
```

## Despliegue

Este template está configurado para exportar un sitio estático (`output: 'static'` en `astro.config.mjs`). Puedes desplegar la carpeta `dist/` resultante de `npm run build` en cualquier proveedor de hosting estático (Netlify, Vercel, GitHub Pages, Firebase Hosting, etc.). Si necesitas Server-Side Rendering (SSR), solo agrega el [adaptador de Astro correspondiente](https://docs.astro.build/en/guides/server-side-rendering/).
