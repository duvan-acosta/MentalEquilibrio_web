# Mental Equilibrio — Web

Landing oficial de **Mental Equilibrio**: motivación directa y cálida en español latino.

Sitio estático (HTML/CSS, sin build) pensado para desplegarse en **Vercel**. Cumple el requisito de *website* + *política de privacidad* para el registro de la app de Pinterest.

## Estructura

```
MentalEquilibrio_web/
├── index.html      # Landing: presentación + redes sociales + contacto
├── privacy.html    # Política de privacidad
└── README.md
```

## Desarrollo local

Es HTML puro: abre `index.html` con doble clic, o sirve la carpeta:

```bash
npx serve .
# o
python -m http.server 8000
```

## Despliegue en Vercel

1. Entra en [vercel.com](https://vercel.com) e inicia sesión con GitHub.
2. **Add New → Project** → importa el repo `MentalEquilibrio_web`.
3. Framework Preset: **Other** (no requiere build). Output: raíz del repo.
4. **Deploy**. Vercel sirve `index.html` automáticamente.

URLs resultantes (para el formulario de Pinterest):

- Website → `https://mentalequilibrio-web.vercel.app/`
- Privacy → `https://mentalequilibrio-web.vercel.app/privacy.html`

## Redes

- Instagram — [@mentalequilibrio18](https://www.instagram.com/mentalequilibrio18)
- TikTok — [@mentalequilibrio91](https://www.tiktok.com/@mentalequilibrio91)
- YouTube — [@EquilibrioMental91](https://www.youtube.com/@EquilibrioMental91)
- Pinterest — [@mentalequilibrio](https://www.pinterest.com/mentalequilibrio)
- Facebook — [/mentalequilibrio18](https://www.facebook.com/mentalequilibrio18)
- X — [@MentalEquilibri](https://twitter.com/MentalEquilibri)

Contacto: **mentalequilibrio18@gmail.com**
