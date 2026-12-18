# El Aprendiz Eléctrico Academy — EAE · Portada oficial

Página principal de **El Aprendiz Eléctrico** (`https://elaprendizelectrico.com/`), publicada con GitHub Pages (gratis, $0/mes).

- `index.html`: portada completa (HTML + CSS, sin dependencias salvo las fuentes Anton y Montserrat de Google Fonts, igual que la Academia EAE).
- `fotos/portada-eae2.webp`: arte de portada (el mismo de la Academia EAE).
- `portada.jpg`: imagen de vista previa para WhatsApp y redes (1200×630).
- `icono-*.png`: favicon e icono de pantalla de inicio.

## Redes sociales
En la sección `#redes` hay cuatro elementos `<li data-red="youtube|tiktok|instagram|facebook">` sin enlace (marcados «Próximamente»). Cuando existan los enlaces reales, cambia cada `<li>` por `<li><a href="URL_REAL" target="_blank" rel="noopener">…</a></li>` y quita la etiqueta «Próximamente».

## Dominio propio
`CNAME` contiene `elaprendizelectrico.com`: la portada se publica en `https://elaprendizelectrico.com/`.

## Idioma
La portada y las páginas legales tienen un selector **EN / ES** en la barra superior. El idioma predeterminado es inglés; la preferencia se guarda en `localStorage` (`eae_lang`) y también se puede elegir con `?lang=es` o `?lang=en`. Los textos de ambos idiomas están en el mismo HTML dentro de `<span data-l="en">` / `<span data-l="es">`.

## Páginas legales y SEO
- `privacy.html`: Privacy Policy / Política de Privacidad (EN/ES).
- `terms.html`: Terms & Conditions / Términos y Condiciones (EN/ES).
- `robots.txt` y `sitemap.xml`: SEO básico.
- `index.html` incluye datos estructurados Schema.org (`EducationalOrganization`).
- `fotos/cara_instructor.png`: foto del instructor en la sección «Sobre el instructor».
