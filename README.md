# Sílabas Mágicas

Juego web para aprender a leer en español, pensado para niños de 4 a 7 años que ya reconocen las letras
pero todavía no juntan sílabas.

Combina el **método fonético estructurado** (escuchar el sonido antes de leerlo, que es lo que recomienda
la investigación actual sobre la ciencia del aprendizaje) con el **método silábico** del silabario
hispanoamericano, y termina cada lección con frases con significado, al estilo del método global.

## Qué incluye

- **32 lecciones en 5 etapas** — 160 sílabas, 96 palabras y 96 frases.
  - Vocales y consonantes suaves: M, P, S, L, T, N
  - D, F, B, V, C fuerte + QUE/QUI, R suave, RR
  - J, G + GUE/GUI, Ñ, LL, CH, Z y C suave
  - H muda, Y, K, W, X
  - Sílabas trabadas (bl, br, cl, cr, fl, fr, gl, gr, pl, pr, tr, dr) y diptongos
- **Tres mini-juegos por lección**: escuchar y elegir la sílaba, armar la palabra con fichas, completar la frase.
- **Voz en español** configurable: elegir voz, velocidad (0,5× a 1,3×) y tono.
- **Tres niveles de dificultad**: Fácil (2 opciones y pistas), Normal (3 opciones), Desafío (4 opciones, sin pistas ni audio automático).
- **19 logros** con trofeos y barras de progreso.
- **Funciona sin internet** una vez abierto, y se puede instalar como app en el celular o la tablet.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (puede ser público o privado; para GitHub Pages gratis debe ser **público**).
2. Sube todos los archivos de esta carpeta a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En *Source* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Al cabo de uno o dos minutos el juego queda en:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

No hace falta compilar nada: es HTML, CSS y JavaScript sin dependencias ni pasos de build.

## Cómo instalarlo como app

- **Android / Chrome**: abre la dirección y toca *Instalar app* (o menú ⋮ → *Agregar a pantalla principal*).
- **iPhone / iPad / Safari**: botón Compartir → *Agregar a pantalla de inicio*.
- **Computador / Chrome o Edge**: ícono de instalar en la barra de direcciones.

Queda con su propio ícono y se abre a pantalla completa, sin barra del navegador.

## El progreso y los varios dispositivos

Las estrellas, los logros y las estadísticas se guardan en **cada dispositivo por separado**
(en el almacenamiento del navegador), no en un servidor. No hay cuentas ni datos que salgan del dispositivo.

Para pasar el avance de un aparato a otro: **Ajustes → Varios dispositivos → Copiar código**, y pegar
ese código en el otro con **Pegar código**. El progreso se fusiona, conservando lo mejor de cada lado.

Nota: si se borran los datos del navegador, el progreso de ese dispositivo se pierde. El código de
respaldo también sirve para guardarlo por si acaso.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El juego completo: contenido, estilos y lógica en un solo archivo |
| `manifest.json` | Datos de instalación como app (nombre, íconos, colores) |
| `sw.js` | Service worker: permite jugar sin internet |
| `icon-*.png`, `maskable-*.png` | Íconos de la app en todos los tamaños, incluidos los *maskable* de Android |
| `favicon.ico` | Ícono de la pestaña del navegador |
| `.nojekyll` | Le dice a GitHub Pages que publique los archivos tal cual |

## Personalizar el contenido

Todo el material de lectura está en un solo lugar dentro de `index.html`, en el arreglo `STAGES`.
Cada lección tiene esta forma:

```js
{ id:'f', chip:'F', title:'La letra F', syl:['fa','fe','fi','fo','fu'],
  w:[['foca','🦭',['fo','ca']], ...],                    // palabra, emoji, sílabas
  s:[['La ___ nada en el mar.','foca'], ...] }           // frase con ___, respuesta
```

Para agregar una lección basta con copiar ese bloque y cambiar los datos. Los logros están en `ACHIEVEMENTS`
y los mensajes de ánimo en `PRAISE` y `MISSES`.

Si editas el juego y quieres que los dispositivos ya instalados vean los cambios de inmediato, cambia
también el número de versión en la primera línea de `sw.js` (`const CACHE = 'silabas-magicas-...'`).

## Licencia

MIT — úsalo, modifícalo y compártelo libremente.
