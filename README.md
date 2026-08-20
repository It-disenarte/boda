# Pasaporte de Boda — Jesus & Steff

## Estructura

```
/
├── index.html
└── imagenes/
    ├── foto-1-portada.png     ← Sección 1: Hero / portada (cinta izquierda)
    ├── foto-2-historia.jpg    ← Sección 2: A nuestros invitados (chincheta roja)
    ├── foto-3-fecha.jpg       ← Sección 3: Fecha y contador (cinta derecha)
    ├── foto-4-pases.jpg       ← Sección 4: Pases de abordar (chincheta dorada)
    └── foto-5-final.png       ← Sección 5: RSVP / cierre (cinta izquierda)
```

## Cómo cambiar una foto

Reemplaza el archivo en `imagenes/` conservando el mismo nombre y extensión.
Si cambias la extensión (por ejemplo de `.jpg` a `.png`), actualiza también el
`src` correspondiente en `index.html`.

Recomendado: fotos horizontales, mínimo 800×600 px, menos de 500 KB cada una
(se muestran recortadas a 300×230 px aprox. con `object-fit: cover`).

## Subir a hosting

Sube `index.html` y la carpeta `imagenes/` completa a la raíz del sitio,
manteniendo la misma jerarquía. No requiere build ni dependencias locales
(las tipografías y AOS se cargan por CDN).
