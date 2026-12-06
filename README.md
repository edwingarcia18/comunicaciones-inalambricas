# Comunicaciones Inalámbricas

Portafolio de herramientas interactivas para el curso de Comunicaciones Inalámbricas. Cada herramienta es una página HTML independiente y autocontenida (sin dependencias externas ni paso de compilación).

## Estructura

```
.
├── index.html            # Portafolio — punto de entrada
├── propagacion.html       # Clase 2 · Propagación de ondas
├── ruido.html              # Clase 3 · Ruido y figura de ruido
├── interferencia.html      # Clase 4 · Interferencia y parámetros de rendimiento
└── favicon.svg              # Favicon vectorial (navegadores modernos)
```

## Ejecutar localmente

No requiere instalación ni build. Basta con abrir `index.html` en el navegador, o servir la carpeta con cualquier servidor estático, por ejemplo:

```bash
python3 -m http.server 8000
```

y visitar `http://localhost:8000`.

## Desplegar en Vercel

1. Sube esta carpeta a un repositorio de GitHub.
2. En Vercel, **Add New → Project** e importa el repositorio.
3. Framework Preset: **Other** (sitio estático). No se necesita build command ni output directory personalizados — Vercel sirve los `.html` directamente desde la raíz.
4. Deploy.

Los enlaces entre páginas son relativos (`href="ruido.html"`, etc.), así que funcionan igual en local, en GitHub Pages o en Vercel sin ningún ajuste adicional.
