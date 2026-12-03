CANDY - Catálogo para GitHub Pages
==================================

QUÉ HAY EN ESTA CARPETA
- index.html   → la app completa (diseño, catálogo y eventos).
- images/      → las fotos, ordenadas en carpetas:
                 mesitas, paneles, fundas, globos, luces, combos, eventos.

SUBIRLO A GITHUB (una sola vez)
1. Crear un repositorio público en GitHub (por ejemplo: candy).
2. Entrar al repo > "Add file" > "Upload files".
3. Arrastrar index.html, README.txt y la carpeta images completa. "Commit changes".
4. Settings > Pages > Source: "Deploy from a branch" > Branch: main / (root) > Save.
5. Esperar 1-2 minutos. Arriba de esa misma pantalla aparece el link público
   (https://TU-USUARIO.github.io/candy/). Ese es el link para compartir.

PONER EL NÚMERO DE WHATSAPP (importante)
Abrir index.html y buscar:   const WHATSAPP = '';
Escribir el número con código de país, sin +, espacios ni guiones.
Argentina: 549 + característica sin el 0 + número sin el 15.
Ejemplo (Córdoba 0351 15 123-4567):   const WHATSAPP = '5493511234567';
Con el número puesto, el botón abre WhatsApp con la consulta ya escrita.
Sin número, el botón copia la consulta para pegarla a mano.

AGREGAR UN PRODUCTO
1. Subir la foto a la carpeta que corresponda (ej: images/fundas/sirenita.jpg).
   Nombre de archivo sin espacios, sin tildes y en minúscula.
2. En index.html, dentro de "const catalog = [", copiar una línea y cambiarla:
   {id: "f13", category: "Fundas temáticas", name: "Sirenita", desc: "Funda para panel redondo.", image: "images/fundas/sirenita.jpg"},
   - id: único, no repetir (m = mesitas, p = paneles, f = fundas, g = globos, l = luces, c = combos).
   - category: tiene que ser EXACTAMENTE igual a una de las categorías de "const cats".
   - No olvidar la coma del final.
3. Para sacar un producto, borrar su línea.

AGREGAR UN EVENTO REALIZADO
Subir la foto a images/eventos/ y agregar una línea en "const events = [":
   {id: "e11", name: "Bautismo", desc: "Panel floral con globos blancos.", image: "images/eventos/bautismo.jpg"},

CAMBIAR LA FOTO DE PORTADA DE UNA CATEGORÍA
La portada es la foto del primer producto de esa categoría en la lista.
Para cambiarla, mover la línea de ese producto más arriba.

TIPS
- Las fotos de WhatsApp ya vienen livianas, se pueden subir tal cual.
- El link público no cambia al actualizar archivos del mismo repositorio.
  Los cambios tardan 1-2 minutos en verse (si no aparecen, recargar la página).
- Lo que cada clienta elige queda guardado en su celular aunque cierre la página.
- Para que aparezca una foto al compartir el link por WhatsApp: en index.html
  buscar "og:image", poner el link real y quitar los signos de comentario.
