# Actividad final · Crea tu propio canal RSS

Van a crear un **canal RSS de temática libre** y una página web que muestre sus publicaciones. Sigan el proceso que hicimos en clase con *Radio Macaronesia*: escribir las entradas en XML, transformarlas en HTML con XSLT y personalizar el resultado con CSS.

No tiene que ser un pódcast. Pueden crear un canal de reseñas de videojuegos, estrenos de cine, rutas por Canarias, recetas, fotografía o cualquier otro tema que les interese. **El canal debe tener al menos 6 entradas diferentes.**

## ¿Qué tienen que hacer?

1. **Crear el canal en `rss.xml`.** Incluyan el título, el enlace y la descripción del canal. Cada entrada (`<item>`) debe tener un título, una descripción, una fecha de publicación y un `guid` único. Incorporen recursos acordes con su temática: pueden usar **imágenes, audios, vídeos u otros recursos**, y combinar varios formatos. Si utilizan `<enclosure>`, indiquen la URL, el tamaño del archivo en bytes y su tipo MIME.
2. **Transformar el RSS con `podcast.xsl`.** Generen una página HTML con una tarjeta por cada entrada. Los títulos, las descripciones y los recursos que se muestren deben salir del RSS, **no escribirse a mano en el HTML generado**. Adapten la plantilla al formato elegido: una imagen puede mostrarse con `<img>`, un audio con `<audio controls>` y un vídeo compatible con `<video controls>`.
3. **Crear una portada y personalizar el diseño.** En `index.html`, presenten el canal e incluyan un enlace al RSS y otro a la página de entradas. Usen una hoja `estilos.css` para darle un diseño propio. **Pueden utilizar herramientas de IA para crear o personalizar el CSS**; revisen el resultado y expliquen en el README qué decisiones de diseño tomaron.
4. **Comprobar que funciona.** Desde la carpeta del proyecto, ejecuten:

   ```bash
   xmllint --noout rss.xml podcast.xsl &&
   xsltproc -o episodios.html podcast.xsl rss.xml
   ```

   Abran la portada con Live Server y comprueben que los enlaces funcionan, que aparecen todas las entradas y que los recursos se ven, se reproducen o se abren según su formato. Como prueba final, cambien un título en `rss.xml` y vuelvan a generar la página: **el cambio debe aparecer sin editar `episodios.html` a mano**.

## Entrega

Suban a su repositorio de GitHub `index.html`, `rss.xml`, `podcast.xsl`, `episodios.html`, `estilos.css`, los recursos locales que utilicen y un **`README.md`**. En el README expliquen la temática, cómo generar y abrir la página, y cómo comprobar los recursos. Incluyan una captura del resultado y, si usaron recursos externos, indiquen su fuente y licencia. Si alguna URL usa `localhost` o `127.0.0.1`, expliquen qué puerto debe usar quien pruebe el proyecto en su equipo.

**Entreguen en el campus el enlace directo a la carpeta de la actividad** y comprueben que la profesora tiene acceso.
