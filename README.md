# ShopFlow: pagina de venta

Pagina estatica de una sola vista. Sin build, sin dependencias, sin CDN.
Todo el CSS y el JS van en linea dentro de `index.html`.

## Archivos

- `index.html` la pagina completa
- `og.png` (1200x630) la imagen que sale al compartir el link
- `_og.html` la fuente de esa imagen. Se abre en el navegador a 1200x630 y se
  captura si hay que regenerarla
- `robots.txt`, `sitemap.xml`

## Reglas que no se rompen

1. **Ningun precio de venta.** La oferta es el piloto gratis de 30 dias.
   No se le cobra a nadie hasta que ShopFlow corra 30 dias seguidos sin
   incidente en el taller propio (ver `Pit Stop/ShopFlow-Ventas/PILOTO-30-DIAS.md`).
2. **Nunca "certificado" ni "licenciado"** ni numero de licencia.
3. **Nada de clientes reales**: ni nombres, ni fotos suyas, ni recibos.
   La orden del hero dice "Ejemplo" a proposito.
4. Nada de superlativos ni comparaciones con otros talleres.

## Probar local

    python -m http.server 8778
    # http://127.0.0.1:8778/

## Publicar

Todavia NO esta publicada. Destino previsto: GitHub Pages en
`Robert30z/shopflow-web` -> https://robert30z.github.io/shopflow-web/
Si se compra dominio propio hay que cambiar `canonical`, los dos `og:url`,
`og:image`, el `sitemap.xml`, `robots.txt` y anadir un `CNAME`.
