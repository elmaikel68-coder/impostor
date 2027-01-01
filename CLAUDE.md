# Cobaya Infiltrada
(Antes "El Impostor". El enlace, el repositorio y las claves internas siguen con "impostor" a propósito: no cambiarlos.)
Juego de fiesta en español, para familia y amigos. App web instalable (PWA), sin servidor ni cuentas.

- `juego/index.html`: todo el juego (estilos, palabras y lógica).
- `juego/manifest.webmanifest`, `juego/sw.js`, `juego/icon-*.png`: lo que lo hace instalable y sin internet.

## Cómo funciona con varios móviles
El código de sala (8 caracteres) lleva dentro jugadores, impostores, pista, categorías y azar. `deal(sala, ronda)` reparte
de forma determinista: con el mismo código y ronda, todos los móviles calculan lo mismo. No hay comunicación entre ellos.

## Normas
- Las palabras están en `CATS`. Son 16 categorías, el máximo que cabe en el código (16 bits), siempre en el mismo orden. Sin palabras repetidas.
- `S.used` recuerda las palabras jugadas y `pick()` elige un reparto que no las repita.
- Si cambian las palabras o el reparto, sube `V` en `sw.js` y avisa: todos los móviles deben tener la misma versión.
- Civil e impostor ven la misma tarjeta (mismo color) para que nadie lo note de reojo. No cambiarlo.
- Lo juegan niños: palabras aptas para todos en `CATS`.
- `ACATS` es la versión para adultos (código especial `ADULT_KEY`). Nunca mezclarla con `CATS`. Se cierra sola al volver a abrir el juego.
- El azar del código de sala es par en salas normales e impar en las de adultos.
- Si cambian las palabras o el reparto, cambia también la clave `k3` del código, para que un móvil sin actualizar lo rechace.
- Ronda trampa: 1 de cada 8 al azar, todos son impostores. No se avisa hasta destapar.
- Nombre y avatar se guardan solo en el móvil de cada uno. La música la genera el móvil; en una sala suena por defecto solo en quien la crea.
- El usuario no es programador: explícale los pasos en español y sin tecnicismos.

## Encargo pendiente
Publicar la carpeta `juego` en una web gratuita con https (GitHub Pages, por ejemplo), comprobar que se instala
en Android y iPhone, y darle al usuario el enlace y un QR para compartir. Pide permiso antes de crear nada público.
