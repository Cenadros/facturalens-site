# facturalens-site

Páginas públicas de FacturaLens (soporte y privacidad, ES/EN) servidas con GitHub Pages.
HTML estático sin build; el diseño sigue los tokens «Cercano» de la app
(crema `#F7F3EC`, tinta `#33302B`, terracota `#C4633E`, Bricolage Grotesque).

| Página | ES | EN |
|---|---|---|
| Inicio | `/` | `/en/` |
| Soporte | `/soporte.html` | `/en/support.html` |
| Privacidad | `/privacidad.html` | `/en/privacy.html` |

Estas URLs se referencian desde `fastlane/metadata/` en el repo principal de
FacturaLens (`support_url` y `privacy_url` de la ficha del App Store).

Desarrollo local: `python3 -m http.server` y abrir `http://localhost:8000`.
