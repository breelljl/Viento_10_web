# Cambios de texto en inglés

**Fecha:** 21 de diciembre de 2026
**Origen:** cotejo de `Contenido_Viento10_web_traducido.md` contra el HTML publicado
**Commit:** `ec01546`, fusionado en `main` con `c334e2c`

Nueve textos cambiados, **todos en la versión inglesa**. El español no se ha
tocado en ninguno de los nueve: donde se cita, es solo como referencia, para
que se vea la pareja.

Se cambia el texto, nunca la etiqueta ni la clase: no hay cambios de
maquetación, de CSS ni de JavaScript.

| Página | Sección | Elemento | Cambios |
|---|---|---|---|
| Inicio | Hero | `p.hero__tagline` | 1 |
| Inicio | Bienvenida | `img[alt]` | 1 |
| Inicio | Habitaciones | `p.statement__text` | 1 |
| Inicio | Habitaciones · pase de fotos | `img[alt]` | 1 |
| Inicio | Experiencia | `p` | 1 |
| Inicio | Experiencia · carrusel de servicios | `img[alt]` | 1 |
| El hotel | Una casa que acoge | `h2.care__title` | 1 |
| Vivir Viento 10 | Pase de fotos | `section[aria-label]` | 1 |
| Vivir Viento 10 | Hammam y masaje | `video[aria-label]` | 1 |

---

## Inicio · `src/en/index.html`

### Hero

**Reclamo** · `p.hero__tagline`

- **Antes:** A hotel in Córdoba\<br\>made of light and silence
- **Ahora:** A hotel in Córdoba\<br\>**woven from** light and silence

> El documento lo escribía con mayúscula inicial, «Woven from light and
> silence». Va en minúscula porque es la segunda mitad de la frase, igual que
> en el español.

*Español, sin cambios:* Un hotel en Córdoba hecho\<br\>de luz y silencio

### Bienvenida

**Texto alternativo de la foto de la piscina** · `img[alt]`
(`img_hotel_home_1.jpg`)

- **Antes:** Guest floating in the saltwater of our pool
- **Ahora:** Guest floating **carefree** in the saltwater of our pool

*Español, sin cambios:* Huésped suspendido en las aguas saladas de nuestra alberca

### Habitaciones

**Entradilla** · `p.statement__text`

- **Antes:** Each of our rooms is a corner of calm. There is no template and no
  copy: every room has its own character and a simple intimacy that **goes
  straight to the heart.**
- **Ahora:** Each of our rooms is a corner of calm. There is no template and no
  copy: every room has its own character and a simple intimacy that **soothes
  the modern heart.**

*Español, sin cambios:* Cada una de nuestras habitaciones es un rincón de
serenidad. No existe un molde prefabricado, no hay copia. Hay carácter, hay una
intimidad sencilla que llega al corazón.

**Texto alternativo de la Junior suite calle, en el pase de fotos** · `img[alt]`
(`img_hab207-suite-junior-calle_05.jpg`)

- **Antes:** Street-facing junior suite
- **Ahora:** Street junior suite

> Solo cambia el `alt`. El nombre que se ve en la cinta del pase
> (`data-name="Street Junior Suite"`) ya era el del listado y no se ha tocado.

*Español, sin cambios:* Habitación Junior suite calle

### Experiencia

**Texto** · `p` dentro de `.experience__text`

- **Antes:** …Each morning, a homemade breakfast beside the colonnaded patio
  **swaps the energy you've spent for fresh.** Our massages are there too…
- **Ahora:** …Each morning, a homemade breakfast beside the colonnaded patio
  **renews the energy you've spent for a fresh one.** Our massages are there too…

*Español, sin cambios:* …y el desayuno casero reponga las energías gastadas con
otras nuevas cada mañana junto al patio de columnas…

**Texto alternativo del desayuno, en el carrusel de servicios** · `img[alt]`
(`img_experiencia_desayuno_10.jpg`)

- **Antes:** Breakfast served with croissant, jams and freshly squeezed juice
- **Ahora:** Breakfast served with croissant, jams and freshly squeezed **orange** juice

*Español, sin cambios:* Desayuno servido con cruasán, mermeladas y zumo recién exprimido

---

## El hotel · `src/en/hotel.html`

### Una casa que acoge

**Ladillo** · `h2.care__title`

- **Antes:** A house that welcomes and **enchants**
- **Ahora:** A house that welcomes and **charms you**

> El documento daba como punto de partida «A house that welcomes and wins
> hearts», que no es lo que había en la web. Lo que se ha aplicado es el texto
> de llegada del documento, «charms you».

*Español, sin cambios:* Una casa que acoge y enamora

---

## Vivir Viento 10 · `src/en/vivir.html`

### Pase de fotos

**Nombre del carrusel para lectores de pantalla** · `section[aria-label]`

- **Antes:** Spaces **in** the house
- **Ahora:** Spaces **of** the house

> Con el cambio, el inglés dice lo mismo que el español.

*Español, sin cambios:* Espacios de la casa

### Hammam y masaje

**Descripción del vídeo del masaje** · `video[aria-label]`

- **Antes:** Masseur's hands on the **treatment** table
- **Ahora:** Masseur's hands on the **massage** table

*Español, sin cambios:* Manos del masajista sobre la camilla

---

## Lo que no se ha cambiado

**Sobre Córdoba se queda como está.** El inglés publicado no es una variante de
la traducción del documento: es otra traducción entera, hecha por otra mano. De
sus 31 textos, 28 difieren. La diferencia de fondo es un criterio, no una
palabra: la web traduce los nombres propios (Holy Week, Mosque-Cathedral, the
Jewish Quarter, oxtail) y el documento los conserva en español con glosa entre
paréntesis (Semana Santa (Holy Week), Mezquita-Cathedral, la Judería, rabo de
toro (oxtail)). Se decidió el 20 de diciembre de 2026 mantener la versión
publicada.

**El hotel está en la misma situación**, y sin decidir: de sus 27 textos en
inglés solo coinciden 4. Pendiente de elegir qué versión manda. Los nueve
cambios de arriba son los que se podían aplicar sin esa decisión.

**Hay un error de contenido en el documento, no en la web: no lo copiéis.** La
Fiesta de los Patios es Patrimonio Cultural Inmaterial de la Humanidad, y la
UNESCO tiene dos listas distintas: Patrimonio Mundial para los bienes
materiales (en Córdoba, la Mezquita-Catedral y el casco histórico) y Patrimonio
Cultural Inmaterial para las prácticas vivas, donde la Fiesta de los Patios
está inscrita desde 2012.

La web acierta en los dos idiomas y se queda como está:

- Español: «la Fiesta de los Patios, **Patrimonio Cultural Inmaterial de la
  Humanidad** por la UNESCO»
- Inglés: «the Festival of the Patios, **listed by UNESCO as Intangible
  Cultural Heritage of Humanity**»

El documento falla en los dos: «Patrimonio de la Humanidad por la UNESCO» se
queda corto y «a UNESCO World Heritage tradition» la mete en la lista
equivocada. Está en Sobre Córdoba, en el párrafo de la Semana Santa y los
Patios.

El detalle completo del cotejo, página por página y sección por sección, está
en [`cotejo-textos-traduccion.md`](cotejo-textos-traduccion.md).
