# blackcity-datos

Paquetes de datos de **BlackCity Lugo** (ArtiGames): zonas de la ciudad que el juego descarga aparte del APK.

- `datos.json`: lista de paquetes que lee el juego (id, nombre, archivo, url, tamaño, SHA-256, versión mínima del juego).
- `paquetes/*.pck`: paquetes de recursos de Godot 4.6. El juego los carga sin reemplazar nada de lo que ya trae.

Paquete actual: `prueba` (cartel de prueba junto a la casa del jugador).
