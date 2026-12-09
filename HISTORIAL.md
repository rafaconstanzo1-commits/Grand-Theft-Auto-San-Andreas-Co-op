# Historial del proyecto

Mod cooperativo propio para GTA San Andreas, basado en SA:COOP 0.3.5 y con funciones inspiradas en SA:United.

**Estado actual (2026-12-09):** la base funciona en solitario. Los pasos 2, 3 y 4 (este sin Steam) y los vehículos personales del paso 5 están terminados e instalados en la copia de pruebas; falta que el usuario los pruebe, y jugar con un amigo por internet.

Estados: ⬜ pendiente · 🔨 en curso · 🧪 hecho, falta probar en el juego · ✅ probado en el juego

## Características

### Paso 1: base
- ✅ SA:COOP 0.3.5 compilado sin cambios
- ✅ Prueba en solitario (2026-12-08)
- ⬜ Prueba con un amigo, en las misiones que crasheaban con SA:United

### Paso 2: primeros cambios
- 🧪 Comando `/goto x y [z]`: sin z busca el suelo o el agua; sin números muestra la posición actual; también lleva el vehículo
- 🧪 Opacidad del menú: deslizador en F9, Ajustes, pestaña Juego (25–100 %)
- 🧪 Rueda de gestos (F10) con 8 huecos; en la ventana de animaciones (U), las teclas 1 a 8 ponen la animación elegida en un hueco
- 🧪 Skins propias con nombre y retrato, leídos de sus `.ini` y `.rgba`
- 🧪 Límite de skins propias ampliado de 64 a 512
- 🧪 Menú de personajes (F4): buscador (basta con escribir, sin importar las tildes), favoritos (estrella o Tab) y categorías

Para agrupar una skin propia en una categoría, añadir `category = Nombre` a su `.ini`.

### Paso 3: archivos entre jugadores
- 🧪 Descarga automática de la skin propia que cada jugador lleva puesta en ese momento, host y clientes, sin reiniciar. Es temporal: se borra al salir de la partida
- 🧪 Pestaña "Jugadores" ("Players") en F4, con las skins temporales: "Keep" guarda la elegida para siempre y "Keep all" las guarda todas
- 🧪 Botón "Host's pack" en esa pestaña: descarga para siempre todas las skins del host que falten. Se puede parar; las que ya llegaron se quedan
- 🧪 Apagar la descarga y el envío de skins: F9, Ajustes, pestaña Juego, "Skins de otros"
- 🧪 Comprobación de los mods de modloader al entrar: si falta alguno del host, no deja entrar y dice cuáles son. La lista completa queda en `coop\missing-mods.txt`
- 🧪 Casilla "My mods are required" al crear la partida: desmarcada, solo avisa y deja entrar

Todos los jugadores necesitan esta versión del mod para que funcione el paso 3.

### Idioma
- 🧪 Interfaz en español: ventanas, chat, avisos, animaciones, armas y mensajes del servidor. Se elige en F9, arriba a la derecha (RU, EN, ES)

### Paso 4: conexión e interfaz
- 🧪 Reconexión automática: si se corta la conexión, el juego vuelve a entrar solo durante un máximo de 3 minutos, al mismo lugar y con la misma vida, dinero y armas. Se cancela en F9
- 🧪 Panel de grupo a la izquierda: nombre, vida, chaleco, distancia y quién habla de cada compañero
- 🧪 Voz: volumen y silencio por jugador (F2, botón del altavoz), que se recuerdan por nombre
- 🧪 Ajustes de voz en F9: modo, distancia, volumen general, altavoces, micrófono, ganancia y nivel del micrófono
- 🧪 El botón "Teclas" de F9 pasa a ser "Ajustes", con tres pestañas: Teclas, Voz y Juego
- ⬜ Invitaciones y conexión por Steam

### Paso 5: vehículos y más jugadores
- 🧪 Vehículos personales (F5), hasta 4 por jugador: al guardar un vehículo en un garaje, una ventana pregunta si se quiere como personal
- 🧪 Placa con el nombre del jugador, o con el texto que escriba (8 caracteres)
- 🧪 Sale en la calle más cercana, uno a la vez; si se saca otro, el anterior se guarda solo
- 🧪 Tuneo, color, daños y estado se guardan solos
- 🧪 Destruido: nombre en rojo y botón "Recuperar" por $1000
- 🧪 Icono en el mapa según el tipo de vehículo, con el color del jugador. Los de los demás se ocultan en F9, Ajustes, Juego, "Vehículos de otros"
- 🧪 En misiones peligrosas no sale: "No puedes llamar a tu vehículo en esta misión"
- 🧪 Aeronaves personales: 2 espacios aparte, un solo vehículo fuera a la vez. Se guardan en el hangar del aeropuerto de Las Venturas (solo aeronaves) o en el de Verdant Meadows (también coches)
- 🧪 Zonas de hangar en Los Santos y San Fierro, frente a un hangar (sus puertas son pintadas y no se puede entrar): una aeronave dejada ahí se guarda
- 🧪 Los helicópteros se guardan también en cualquier H del mapa, aterrizando en su centro (anillo de 6 m)
- 🧪 Al aterrizar en una H o detenerse en una zona de hangar con el jugador al mando, pregunta: si no es personal, si se quiere quedar (o reemplazar otra); si ya es la personal, se abre F5 para guardarla o ir al taller. Si el jugador se baja y se aleja 15 m, se guarda o se ofrece igual
- 🧪 Al guardarla con el jugador adentro, el personaje se baja primero y queda de pie en el suelo junto a ella, sobre la misma superficie
- 🧪 Señal en el mundo en las zonas de hangar y en las H: anillo celeste en el suelo y flecha encima, el marcador de las misiones del juego
- 🧪 Iconos: los hangares y zonas llevan el avión del radar del juego; el avión de cada jugador usa ese mismo símbolo con su color (los helicópteros mantienen su icono)
- 🧪 Taller en las zonas de hangar y en los hangares de Las Venturas y Verdant Meadows: los 128 colores del juego para el color principal y el secundario ($150 por cambio) y reparación ($500). En el juego las aeronaves no tienen piezas de taller
- 🧪 Los aviones salen en la pista del aeropuerto más cercano que esté desbloqueado (Los Santos, San Fierro, Las Venturas o Verdant Meadows). Se pueden pedir desde cualquier lugar: el icono sale en el mapa y la aeronave aparece al llegar. Se puede cancelar
- 🧪 Los helicópteros salen en el centro de la H a la que se llega a pie más cercana: aeropuertos de Los Santos y San Fierro, Bayside y Verdant Meadows; en Las Venturas, donde el juego estaciona su Leviathan en el aeropuerto (no hay H en el suelo). Si el jugador está parado encima, avisa que se corra
- 🧪 Si se llega a la pista en el vehículo personal, la aeronave aparece al bajarse, y el vehículo se guarda solo
- 🧪 H de techo (torres de Las Venturas, K.A.C.C. y biblioteca de Los Santos): un marcador amarillo en el techo lleva a la entrada del edificio y otro en la calle lleva al techo, con la pantalla fundida a negro. Los helicópteros también salen en esas H
- 🧪 Si un jugador sale de la partida, su vehículo personal se queda en el mundo, abierto para todos, y nadie puede guardarlo como propio. Si ese jugador vuelve, el vehículo se cierra, saca a quien esté adentro y desaparece a los 30 s. Con el spawner libre activado se queda como un vehículo más
- 🧪 Guardar el vehículo desde F5 funciona aunque haya gente adentro: desaparece y cada ocupante queda en el lugar donde estaba
- 🧪 El vehículo de quien salió se ve en el mapa con un icono gris
- 🧪 Las bajadas de los techos con H se ven en el radar y el mapa con una H amarilla, en su entrada de la calle
- 🧪 Spawner libre (pestaña "Todos los vehículos"), solo si el host marca "Permitir sacar cualquier vehículo" al crear la partida
- ⬜ Más de 4 conectados, con un número limitado de personajes visibles a la vez

### Extras
- 🧪 Paracaídas para quien sube a una aeronave, como piloto o pasajero (también parado sobre ella). Si tenía gafas de visión nocturna o térmicas (comparten el espacio del paracaídas), se devuelven al volver al suelo
- 🧪 Interiores: en línea, los locales con horario (bares, clubes, tiendas de noche) abren a cualquier hora en todos los juegos, así cualquier jugador entra con o sin el host. Al terminar la partida vuelven sus horarios. Las casas compradas por otro jugador ya se podían abrir
- 🧪 `/tp` y `/tphere` también hacia y desde interiores: se entra como por la puerta del edificio, y quien está en un vehículo se baja antes
- 🧪 Estadísticas en F2 (botón "Estadísticas"): de cada jugador en esta sesión, tiempo conectado, muertes, asesinatos, vehículos destruidos, kilómetros a pie, al volante y en el aire, y dinero ganado

### Paso 6: actividades
- ⬜ Desafíos para más de dos jugadores
- ⬜ Carrera PvP en la ciudad
- ⬜ Convoy de pandilla

## Decisiones

### Pedidas por el usuario
- Trabajar en una carpeta aislada, sin tocar el juego instalado.
- Admitir más de 4 jugadores, aunque el juego solo atienda a una cantidad limitada.
- Descargar y activar automáticamente las skins que falten al host o al cliente. Cambiado el 2026-12-08: solo las que se llevan puestas y de forma temporal, con opción de guardarlas o de descargar el pack del host.
- No descargar vehículos ni texturas de modloader: avisar de lo que falta y pedir que se instale antes de entrar.
- Llevar este historial.
- Vehículos personales: guardados en el PC de cada jugador, en la calle más cercana, uno fuera por jugador, sin spawner libre salvo que el servidor lo active. Con los 4 espacios llenos se pregunta cuál reemplazar. Se pueden sacar en misiones, menos en las peligrosas. Los vehículos de misión no se pueden guardar.

### Tomadas al hacer el paso 3 (se pueden cambiar)
- Para ponerse una skin temporal hay que guardarla antes.
- Una skin temporal sigue disponible hasta salir de la partida, aunque su dueño se cambie. Si se cambia antes de que termine de bajar, esa descarga se cancela.
- Las skins puestas tienen prioridad sobre el pack; el pack baja de menor a mayor tamaño.
- Nunca se sobrescribe una skin: si dos jugadores tienen una distinta con el mismo nombre, se avisa y cada uno conserva la suya.
- Límites: 64 MB por archivo, 2 GB por sesión y 512 skins.
- Los mods del host son obligatorios por defecto, incluidas las texturas. Si solo cambia el tamaño de un archivo, se avisa y se deja entrar.
- No cuentan como mods obligatorios los de interfaz, efectos, sonidos, scripts y programas.
- No se transfieren nunca programas (`.asi`, `.cs`, `.dll`, `.exe`).

### Tomadas al hacer el paso 4 (se pueden cambiar)
- No se vuelve a entrar si el host cierra la partida, si te expulsan o si te rechazan por versión, contraseña o mods.
- Conduciendo, se vuelve a pie junto al coche. Desde un avión, helicóptero, barco o tren, o si se está muerto, se aparece junto al host.
- Cargar otra partida mientras se reconecta cancela los intentos.
- El panel de grupo y la reconexión vienen activados.

### Tomadas al hacer los vehículos personales (se pueden cambiar)
- Sacarlo es gratis, y se puede con estrellas de búsqueda. En interiores no.
- Hundirse en el agua cuenta como destruido.
- Otro jugador puede conducirlo; al bajarse, vuelve a ser de su dueño. Cuando el dueño sale de la partida, se lleva el vehículo.
- Responder "No" lo guarda en el garaje normal.

### Aeronaves (pedidas por el usuario el 2026-12-09)
- Guardar solo en el hangar de Las Venturas y en el de Verdant Meadows; salir solo en aeropuertos con pista, nunca en uno de una ciudad sin desbloquear.
- Pedirlas desde cualquier lugar, 2 espacios aparte y un solo vehículo fuera. El spawner libre no cambia.
- Decisiones mías: el hangar de Las Venturas no acepta coches; el Vortex cuenta como coche; una aeronave que volaba cuando se cortó la conexión vuelve a su hangar; la placa de las aeronaves solo se ve en la ventana.

### Hangares, helipuertos y taller (pedidos por el usuario el 2026-12-09)
- Zona frente al hangar de Los Santos y de San Fierro con la salida más despejada a la pista; helicópteros en cualquier H y salida en la H a pie más cercana; taller en cada punto de guardado de aviones; pregunta al aterrizar; el personaje siempre en el suelo al guardarla; señal visible en el mundo; aparición y guardado en el centro de la H.
- Medido en el juego: los hangares de Los Santos (10) y San Fierro (8) son edificios cerrados. Zona de Los Santos frente al hangar central de la fila sur (1754, -2620; 60 x 38 m); de San Fierro, frente al del extremo oeste (-1272, -614). Suelo plano y salida libre en ambas.
- Centros de las H medidos desde arriba: varios modelos del juego están corridos respecto de la H (hasta 26 m). En Las Venturas hay una sola H en las torres (73,6 m de altura) y la de K.A.C.C.
- Decisiones mías: precios del taller ($150 por color, $500 la reparación); taller solo en los puntos de aviones, no en las H; una aeronave recién llamada no se guarda sola hasta que el jugador la maneja; los helicópteros siguen pudiendo guardarse en los hangares.

### Techos, vehículos de quien sale, paracaídas, interiores y estadísticas (pedidos por el usuario el 2026-12-09)
- Marcador en cada techo con H que lleva a la entrada del edificio y viceversa, con fundido a negro; helicópteros también en esos techos.
- El vehículo de quien sale queda abierto y no se puede guardar como propio; si su dueño vuelve, se cierra, echa a quien esté adentro y desaparece a los 30 s, excepto con el spawner libre.
- Guardar el vehículo propio lo hace desaparecer aunque haya alguien adentro, que queda donde estaba.
- Tiendas de noche y casas compradas por otros, accesibles para todos; paracaídas para piloto y pasajeros; estadísticas en F2; interiores con o sin el host.
- Decisiones mías: entradas de la calle en la biblioteca (1538, -1311), en las torres de Las Venturas (2093, 2445) y en el estacionamiento de K.A.C.C. (2589, 2729); las casas de robo mantienen sus horarios (así el juego cierra las que no se roban); el vehículo del que sale lo conserva el juego que lo manejaba o el que hereda sus vehículos; el dueño se reconoce por su apodo; las estadísticas cuentan desde que se entra a la partida y no se guardan; una aeronave guardada en vuelo deja al jugador en el aire, donde el paracaídas sirve.

### /tp a interiores e iconos (pedidos por el usuario el 2026-12-09)
- `/tp` y `/tphere` a interiores; icono gris para el vehículo de quien salió; icono de las bajadas de techo.
- Decisiones mías: el icono de techo es una H amarilla propia (el juego no tiene uno de helipuerto) y va solo en la entrada de la calle; el vehículo de quien salió se ve en gris para todos, salvo para quien va dentro.

### Propuestas, por confirmar
- Jugadores: hasta 8 conectados, con 3 visibles además de uno mismo.

## Comentarios de las pruebas

Cada entrada lleva la fecha, la versión, qué se hacía, qué pasó y cómo se resolvió.

- **2026-12-08, base sin cambios, en solitario (usuario):** funciona.
- **2026-12-08, paso 2, prueba automática en solitario:** correctos el menú de personajes, la rueda, la opacidad, `/goto` a pie y en coche, y el cierre del juego. Sin probar con dos jugadores.
- **2026-12-08, paso 3, prueba automática con dos juegos en el mismo PC:** sin crashes.
  - Skins: 53 recibidas (244,5 MB) en unos 2 min 20 s mientras se jugaba, con modelos y texturas idénticos a los originales; el host también recibió la que le faltaba.
  - Corte a mitad: al volver a entrar se conservaron las skins completas y se descargó el resto.
  - Mods: sin el mod no deja entrar; con el mod en una carpeta de otro nombre, sí; en modo aviso entra y muestra la lista.
  - Servidor de SA:COOP original, con esta versión en ambos juegos: las skins llegan más despacio (unos 400 KB/s) y no se comprueban los mods.
  - Sin probar: internet real, más de dos jugadores, y que una skin recién puesta interrumpa la descarga de otra grande.
- **2026-12-08, skins temporales, prueba automática con dos juegos en el mismo PC:** sin crashes.
  - Cada juego bajó solo la skin puesta del otro; al cambiarse el host, llegó la nueva. Al salir se borraron las temporales en ambos.
  - Guardar una skin y descargar el pack del host (53 skins en unos 2 min 15 s): archivos idénticos a los del host.
  - Con el pack a medias, la skin recién puesta por el host pasó delante, y la que se quitó antes de llegar se canceló.
  - Sin probar: más de dos jugadores, internet real, el botón de parar el pack y "Keep all".
- **2026-12-08, español, prueba automática con dos juegos:** revisadas las ventanas F2, F4, F9, U y la rueda, y el chat con mensajes del servidor. Sin crashes. Los textos de misiones, trabajos y competencias están traducidos, pero no se han visto en el juego.
- **2026-12-08, paso 4, prueba automática con dos juegos en el mismo PC:** correcto, salvo un cuelgue al cerrar (ver problemas conocidos).
  - Cuatro cortes reales de la conexión, dos a pie y dos conduciendo: el corte se detecta a los 15 s y se vuelve a entrar unos 2,5 s después de recuperar la línea, al mismo lugar y con la misma vida, chaleco y dinero. El coche reaparece al lado, a veces abollado, y con el puño en vez del arma que se llevaba en la mano.
  - Al cerrar el host, el compañero ve "El host terminó la partida" y no reintenta.
  - Voz: silenciar y volver a oír a un jugador, cambiar de micrófono y altavoces en plena partida, y elegir uno que no está conectado (usa el de Windows).
  - Sin probar: internet real, código de invitación, más de dos jugadores, un corte durante una misión, la reconexión del propio host y cancelar los intentos.
- **2026-12-09, vehículos personales, cinco rondas automáticas con dos juegos en el mismo PC (la cuarta se cortó):** sin crashes.
  - Correctos: guardar (coche y moto), placa automática y escrita, sacar y guardar, tuneo y daños conservados, destruido y recuperado, reemplazo con los 4 llenos, coche prestado y devuelto, reconexión conduciendo, salida del dueño, iconos, y spawner.
  - Corregidos por el camino: coche duplicado al reconectarse, motos que salían encima de techos bajos, Enter sin efecto tras elegir cuál reemplazar, y diseño de la placa y color del icono.
  - El aviso de misión peligrosa solo se probó en una misión de la cantera.
  - Sin probar: barcos, aviones y helicópteros como personales, otros garajes que el de Grove Street, hundirse en el agua, internet real y más de dos jugadores.
- **2026-12-09, aeronaves, prueba automática con dos juegos y una corta con uno:** sin crashes.
  - Correctos: ciudades bloqueadas (desde Las Venturas manda a Los Santos, San Fierro o Las Venturas según lo abierto), el AT-400 nivelado y alineado en las cuatro pistas, los dos hangares (también desde el juego del compañero), el coche que no se ofrece en el hangar de Las Venturas, el reemplazo con 2 llenos, el traslado de un avión que estaba en un espacio de coche, llegar en el coche personal y bajarse, cancelar, y destruido.
  - Sin probar: volar de verdad, el Andromada en el hangar, llegar de lejos por carretera (la prueba teletransporta) y las puertas de los aeropuertos sin licencia de piloto.

- **2026-12-09, hangares, helipuertos y taller, siete rondas automáticas con un juego:** sin crashes.
  - Correctos: oferta del Maverick en la H de San Fierro y del Shamal en la zona de Los Santos, al aterrizar y al alejarse; nada fuera del centro de la H; helicóptero llamado a la H del aeropuerto de Los Santos y de San Fierro, en su centro exacto; guardado al alejarse y desde F5 estando adentro, con el personaje en el suelo; ventana F5 al aterrizar con el propio; taller por clic (color $150, reparación $500 y salud a 1000); señales e iconos.
  - Corregidos por el camino: el helicóptero recién llamado se guardaba solo al aparecer; el botón del taller tapaba el estado; centros de varias H corridos.
  - Sin probar: volar y aterrizar de verdad (la prueba teletransporta), las H de techo de Las Venturas y de la biblioteca, el icono teñido en el mapa de pausa, dos jugadores.

- **2026-12-09, techos, paracaídas, interiores y estadísticas, una ronda automática con un juego:** sin crashes.
  - Correctos: subir y bajar por los marcadores de los tres techos, con fundido; paracaídas al subir a un helicóptero; 14 locales con horario abiertos a toda hora; panel de estadísticas en F2.
  - Sin probar: llamar un helicóptero a una H de techo (el juego de prueba no tenía ninguno guardado), el vehículo de quien sale y guardar con otro jugador adentro (hacen falta dos juegos), las gafas devueltas, y las estadísticas de otro jugador.
- **2026-12-09, techos, vehículos de quien sale, /tp a interiores y estadísticas, cuatro rondas automáticas con dos juegos (el compañero sale y vuelve a entrar):** sin crashes.
  - Correctos: paracaídas al subir al helicóptero y gafas devueltas al bajar; helicóptero llamado al techo de la biblioteca, en el centro de la H, con la H amarilla en el radar; guardar desde F5 con el compañero de pasajero y con el compañero al volante (desaparece en los dos juegos y el compañero queda de pie donde estaba); `/tp` hacia el host dentro de Ammu-Nation y `/tphere` desde adentro; estadísticas de los dos jugadores en F2; el vehículo de quien salió queda abierto, se cierra al volver su dueño, saca al host y desaparece a los 30 s en los dos juegos.
  - Corregidos por el camino: la sincronización de vehículos olvida los coches mientras el host está solo y los vuelve a registrar con otro número, y el vehículo de quien salió quedaba para siempre (ahora se sigue por su número local); la regla que conserva un coche borrado por su dueño junto a otro jugador (pensada para misiones) conservaba también el vehículo guardado o el de quien volvió (ahora se avisa que se borra a propósito); el host no borraba su copia del vehículo guardado con el compañero al volante.
  - Sin probar: más de dos jugadores, internet real, el icono gris en el mapa de pausa.

## Problemas conocidos
- Los kilómetros de las estadísticas salen de los contadores del juego: no cuentan los teletransportes, y el dinero ganado incluye regalos de otros jugadores.
- El marcador del juego es un cilindro: en las zonas de hangar se ve como una columna translúcida alta en el centro, no como el borde de la zona.
- La puerta de los hangares tarda unos 23 segundos en cerrarse después de alejarse, y hasta entonces no sale la pregunta.
- Con un garaje lleno, el juego no abre la puerta si se llega en un vehículo, así que ahí no se puede guardar otro como personal. El de Grove Street admite 2 y los demás, 4. Los personales no ocupan plaza.
- En una de las pruebas del paso 4 un juego se quedó colgado al cerrarse, dentro de DirectInput (`DINPUT8.dll`). No se repitió y no se conoce la causa. Si ocurre, hay que cerrar `gta_sa.exe` desde el Administrador de tareas y conservar `coop\crash.log`.
- Si el juego del host crashea y vuelve a crear la partida, el código de invitación cambia: quien entró con código tiene que usar el nuevo.
- La comprobación de mods solo mira modloader; no detecta lo instalado directamente en `gta3.img` o en las carpetas del juego.
- Con SA:United hubo crashes en misiones cooperativas (`0046952A` y `004082C0`), relacionados con un vehículo nulo. Falta ver si ocurren también con esta base.
- Este mod no es compatible con servidores de SA:United.
- Con dos monitores, el juego muestra "Device Selection" al arrancar. Si se tarda en aceptar, queda un aviso "main thread not responding" en `crash.log`; no es un crash.
- Siguen sin español los comentarios de `coop.ini` y `server.ini` y la consola del servidor (en ruso), y los nombres de las misiones en la lista de partidas (en inglés).

## Cambios

### 2026-12-09: techos, vehículos de quien sale, paracaídas, interiores y estadísticas
- Añadidos los marcadores de techo, el paracaídas en aeronaves, los locales abiertos a toda hora y las estadísticas de F2.
- El vehículo personal de quien sale ya no se borra: lo conserva la partida (antes se lo llevaba su dueño).
- Guardar desde F5 ya no exige que el vehículo esté vacío.
- `/tp` y `/tphere` ya no se rechazan cuando alguien está dentro de un edificio.
- Iconos nuevos en el radar: vehículo de quien salió (gris) y bajadas de techo (H amarilla).
- Sincronización de vehículos: un coche borrado a propósito se borra en todos los juegos, aunque haya un jugador al lado.
- Protocolo: tres mensajes nuevos (vehículo guardado con gente adentro, vehículo de quien salió, estadísticas). Un juego sin esta versión los ignora.

### 2026-12-09: hangares, helipuertos y taller
- Añadidos las zonas de hangar de Los Santos y San Fierro, el guardado y la salida de helicópteros en las H, la pregunta al aterrizar, las señales en el mundo, los iconos de avión y el taller de aeronaves. Sin cambios en el protocolo ni en `coop\vehicles.ini`.

### 2026-12-09: vehículos personales
- Añadidas las aeronaves personales: 2 espacios más en `coop\vehicles.ini` (`vehicle5` y `vehicle6`).
- Añadidos los vehículos personales y el spawner libre. El protocolo sigue siendo el 67; todos necesitan esta versión para ver las placas y los iconos de los demás.
- Se guardan en `coop\vehicles.ini`: no hay que borrarlo al actualizar.
- Opciones nuevas: la tecla de vehículos (F5), los iconos de los demás y `vehicle_spawner`, que también está en el servidor (`--vehicle-spawner`).

### 2026-12-08: paso 4 (sin Steam)
- Añadidos la reconexión, el panel de grupo y los ajustes de voz. El protocolo sigue siendo el 67.
- El servidor avisa ahora cuando se cierra a propósito. Con un host que use SA:COOP original ese aviso no llega, y el compañero reintenta 3 minutos o hasta que cancele.
- Opciones nuevas en `coop.ini`: `reconnect` en `[connect]`, `party_hud` en `[game]`, y `microphone`, `speakers` y `players` en `[voice]`.

### 2026-12-08: español
- Añadido el idioma español (`language = es` en `coop.ini`). En una instalación nueva con Windows en español se activa solo.
- Las traducciones están en `src/client/shared/config/Spanish.cpp`, emparejadas con el texto inglés. `tools/spanish_check.py` avisa si falta alguna: hay que pasarlo al añadir textos nuevos.
- Los mensajes del servidor los traduce cada jugador en su juego, así que funcionan también con servidores de SA:COOP original.
- Ventana F4 algo más ancha, para que quepan las pestañas.

### 2026-12-08: skins temporales
- Ya no se descargan todas las skins al entrar (primera versión del paso 3): solo las puestas, en `coop\skins-temp`.
- Nuevas la pestaña "Players" de F4 y la descarga del pack del host.
- `share` en `[skins]` de `coop.ini` queda en `worn` u `off`; `all` cuenta como `worn`.

### 2026-12-08: paso 3
- Añadidos la descarga de skins y la comprobación de mods. El protocolo sigue siendo el 67: los mensajes nuevos los ignoran las versiones anteriores.
- Opciones nuevas en `coop.ini`: `share` en `[skins]` (`all`, `worn` u `off`) y `mod_check` en `[connect]` (2 obligatorio, 1 avisar, 0 no comprobar).
- Las descargas a medias se guardan en `coop\skins-incoming` y solo pasan a `coop\skins` cuando están completas y verificadas.
- Reordenada la página Keys de F9 para que quepa la opción nueva.

### 2026-12-08: paso 2
- Añadidas las funciones del paso 2. El protocolo de red no cambia (67).
- Opciones nuevas en `coop.ini`: `favourite_skins`, `menu_opacity`, `emote_wheel` y la sección `[wheel]`.
- Corregido un crash de SA:COOP al cerrar el juego con una skin propia puesta (`0040F703` y `005D95CE`): ahora se liberan antes, en `CModelInfo::ShutDown`.
- Admitidos los modelos "bloqueados", que antes se rechazaban: Tio Emilio, Jesse, Kobayashi y Tohru. El archivo no se modifica.
- Copiadas las 55 skins propias a la copia de pruebas.
- Corregida la skin Tio Aceite (`aaceite.dff`), que se rechazaba: la mandíbula y las cejas tenían números de hueso no estándar (5015, 5004 y 5001; ahora 8, 6 y 7). Probada en el menú, a pie, corriendo y en moto. Solo se cambió en la copia de pruebas; el original del juego instalado sigue igual. Hay que usar el archivo corregido al compartirla o volver a copiarla.

### 2026-12-08: preparación
- Proyecto creado en `D:\Proyectos\sa-coop` a partir de SA:COOP 0.3.5 (commit `da08189`).
- Primera compilación correcta, con Python 3.14.7. Sin cambios en el código del mod.
- Copia de pruebas creada en `D:\Proyectos\gta-sa-pruebas`, con sus propias partidas.
- Fuera de la copia: SA:United, CLEO y RZL Trainer, LC Mods, Limit Adjuster, CrashInfo, RepairGTA y las skins propias (copiadas después, en el paso 2).
- Creado este historial.

## Compilar

Desde `D:\Proyectos\sa-coop`, en PowerShell:

```powershell
& "$env:LOCALAPPDATA\Python\bin\python.exe" tools/build.py dist
```

El resultado queda en `dist\SA-COOP` y `dist\SA-COOP.zip`.

## Créditos

SA:COOP es de Karimov-Akbar, con licencia MIT. Hay que conservar su aviso de copyright (`LICENSE`) al distribuir el mod.
