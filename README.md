# blackcity-datos

Paquetes de datos de **BlackCity Lugo** (ArtiGames): zonas de la ciudad que el juego descarga aparte del APK.

- `datos.json`: lista de paquetes que lee el juego (id, nombre, archivo, url, tamaño, SHA-256, versión mínima del juego) y `retirar` (paquetes que el juego borra del móvil).
- `paquetes/*.pck`: paquetes de recursos de Godot 4.6. El juego los carga sin reemplazar nada de lo que ya trae.

Paquetes:
- `comun`: materiales y texturas de los edificios de las zonas nuevas.
- `norte_c`: Lugo norte, parte central (unos 400 m al norte del borde de la ciudad).
- `edificios`: edificios a medida de las zonas nuevas (Ronda das Mercedes 43). Necesita `sur_d`.

Datos del mapa: © OpenStreetMap contributors (ODbL).
