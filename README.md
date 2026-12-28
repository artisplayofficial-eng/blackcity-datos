# blackcity-datos

Paquetes de datos de **BlackCity Lugo** (ArtiGames): zonas de la ciudad que el juego descarga aparte del APK.

- `datos.json`: lista de paquetes que lee el juego (id, nombre, archivo, url, tamaño, SHA-256, versión mínima del juego) y `retirar` (paquetes que el juego borra del móvil).
- `paquetes/*.pck`: paquetes de recursos de Godot 4.6. El juego los carga sin reemplazar nada de lo que ya trae.

Paquetes:
- `comun`: materiales y texturas de los edificios de las zonas nuevas.
- `norte_c`: Lugo norte, parte central (unos 400 m al norte del borde de la ciudad).
- `sur_a` … `sur_e`: Lugo sur (San Roque, Avenida de Madrid, As Fontiñas, Ronda das Mercedes, Ronda das Fontiñas).
- `sur_f` … `sur_i`: el lado del río (Parque Rosalía, Fingoi, Magoi, N-VI, río Miño y A Ponte). Necesitan el juego v15.01.
- `mino`: Ponte Vella y los dos cruces a distinto nivel de la N-VI. Necesita `sur_h` y `sur_i`.
- `rato_a` … `rato_l`: Lugo este (O Portiño, Galegos, viaducto da Chanca, San Eufrasio, valle del río Rato, Montirón, Veterinaria). Necesitan el juego v15.02.
- `rato`: viaducto da Chanca, puentes, pasarelas y pasos inferiores del lado este. Necesita `mino` y las doce `rato_*`.
- `edificios`: edificios a medida de las zonas nuevas (Ronda das Mercedes 43). Necesita `sur_d`.
- `edificios2`: más edificios a medida (edificio de teléfonos de la Rúa Dinán con su torre de antenas y residencia de la Rúa das Hermanitas / San Roque con su jardín). Necesita el juego v15.04.
- `edificios3`: más edificios a medida (fila de la Rúa San Roque, del n.º 56 al solar de la esquina, pegada a la residencia). Necesita el juego v15.04.
- `coches`: coches propios de BlackCity (Trebón, súper SUV). Necesita el juego v15.08.

Datos del mapa: © OpenStreetMap contributors (ODbL).
