# Historial del proyecto

Mod cooperativo propio para GTA San Andreas, basado en SA:COOP 0.3.5 y con funciones inspiradas en SA:United.

**Estado actual (2026-12-09):** el mod se llama SA:Together. La base funciona en solitario. Están terminados e instalados en la copia de pruebas los pasos 2, 3, 4 (sin Steam) y 5 (vehículos y aeronaves personales, hangares, helipuertos y taller), los extras (techos, paracaídas, interiores, estadísticas, `/tpm`, `/tpq` y búsqueda compartida) y la interfaz propia. Falta que el usuario los pruebe y jugar con un amigo por internet. Lo próximo por hacer es el resto del paso 6 (carrera PvP y convoy). Límite fijo: 4 jugadores.

Estados: ⬜ pendiente · 🔨 en curso · 🧪 hecho, falta probar en el juego · ✅ probado en el juego · ❌ descartado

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

### Paso 5: vehículos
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
- ❌ Más de 4 conectados: descartado el 2026-12-09, el límite queda en 4 jugadores

### Extras
- 🧪 Paracaídas para quien sube a una aeronave, como piloto o pasajero (también parado sobre ella). Si tenía gafas de visión nocturna o térmicas (comparten el espacio del paracaídas), se devuelven al volver al suelo
- 🧪 Interiores: en línea, los locales con horario (bares, clubes, tiendas de noche) abren a cualquier hora en todos los juegos, así cualquier jugador entra con o sin el host. Al terminar la partida vuelven sus horarios. Las casas compradas por otro jugador ya se podían abrir
- 🧪 `/tp` y `/tphere` también hacia y desde interiores: se entra como por la puerta del edificio, y quien está en un vehículo se baja antes
- 🧪 `/tpm`: lleva al punto marcado en el mapa de pausa, sobre el suelo o el agua, con el vehículo si se conduce. Mismas reglas que `/goto`
- 🧪 `/tpq`: lista de viajes rápidos (Grove Street, hangares de Los Santos y San Fierro, aeropuerto de Las Venturas, Verdant Meadows y los 5 talleres de tuning: `tfls`, `loco`, `tfsf`, `waa`, `tflv`); `/tpq 2` o `/tpq ls` lleva al elegido. Salen también en `/help`
- 🧪 Búsqueda compartida: al ir en el mismo vehículo que un jugador más buscado, o si un compañero a menos de 60 m y en el mismo interior gana estrellas, se sube al nivel más alto del grupo. Nunca baja: perderlas sigue siendo de cada uno
- 🧪 Estadísticas en F2 (botón "Estadísticas"): de cada jugador en esta sesión, tiempo conectado, muertes, asesinatos, vehículos destruidos, kilómetros a pie, al volante y en el aire, y dinero ganado

### Paso 6: actividades
- 🧪 Desafíos para más de dos jugadores: hasta 4 en baloncesto, casino, baile, lowriders, estadios, carreras y triatlones. Quien lanza el desafío (U) acepta a todos los que digan que sí (Y) en sus 20 s; al terminar, cada juego muestra la clasificación del 1.º al 4.º. El billar sigue siendo de dos (la partida para dos del juego)
- ⬜ Carrera PvP en la ciudad
- ⬜ Convoy de pandilla

### Paso 7: vida ambiental
- 🧪 Los peatones del juego cerca del jugador (45 m) llevan objetos según quiénes son, la hora y la lluvia: maletín, bolso o café los ejecutivos (7–19 h); caja de herramientas los obreros; cigarrillo o botella las pandillas y de noche (20–4 h); bolsas de compras, periódico o vaso de día (8–20 h); paraguas con lluvia. Nunca a corredores, patinadores, ciclistas ni gente de playa
- 🧪 Rutinas ocasionales: mirar el reloj, fumar (apoyado si hay una pared detrás) y beber. Se cortan al instante con un disparo, una pelea o si el jugador apunta cerca
- 🧪 El objeto sigue en la mano tras un empujón, un choque, un golpe, un disparo, una huida o la muerte del peatón (también en el suelo). Solo se quita cuando el peatón desaparece del juego, a más de 55 m o con una pausa (misión, apagada)
- 🧪 Bares: Ten Green Bottles, Welcome Pump, Lil' Probe'Inn, Misty's, The Craw Bar, Gaydar Station y una calle de El Quebrados. A menos de 65 m, de 2 a 5 coches del barrio en plazas medidas de antemano (estacionamientos, banquinas y explanadas, nunca la vereda ni la calzada), cada una revisada justo antes: suelo real debajo y ningún vehículo ni jugador a menos de 3,5 m. Hasta 6 personas del barrio (más de 18 a 4 h) en puntos medidos a 3 m o más de la calzada y de la entrada y salida de los coches, con actividades según la zona: en el campo y el desierto, borrachos sentados o tumbados contra la pared con una botella, fumadores apoyados, dos charlando junto a una moto o una camioneta y uno orinando detrás del bar, sin música ni baile; en Ganton, un radiocasete junto a los lowriders con uno rapeando y otro bailando, un grupo bebiendo y fumando y uno orinando en el callejón; en la ciudad de noche, una pareja en la puerta, fumadores en la vereda, un borracho apoyado en la fachada y música solo en el club (Gaydar). Dentro, de 4 a 8 clientes según el mueble: en la barra (pidiendo o bebiendo), en las mesas altas, sentados en las sillas, uno con el taco en el billar y otro mirando, en las máquinas, y 2 o 3 bailando solo en Ten Green Bottles, The Craw Bar y Gaydar; en los bares de campo, más gente en la barra y las mesas bebiendo. Con un disparo o un arma apuntada, se agachan o corren a la salida; afuera huyen. Se quitan al salir, a más de 80 m o con cualquier pausa. Los coches de afuera están abiertos: si el jugador se sube, se lo lleva o lo golpea, el bar responde una vez. En Ten Green Bottles uno del barrio corre al coche, saca al jugador del asiento y se va manejando hacia la calle, sin armas; si el coche queda encerrado entre los otros, lo deja ahí cerrado y vuelve a la puerta. En Gaydar Station 1 o 2 lo atacan con los puños o con juguetes sexuales (armas 10 a 13). En los bares de campo y desierto, uno con bate, pala o cuchillo y otro con escopeta, recortada o pistola. En Misty's y The Craw Bar, pistola, pistola con silenciador, Micro-SMG o Tec-9, o cuchillo o puños. El coche que el jugador se lleva deja de ser del bar: no desaparece al alejarse y se sincroniza como cualquier otro. Los atacantes se quitan a más de 100 m, al morir el jugador o con las pausas
- 🧪 Se pausa sola, y quita todo, en misiones, en interiores, en escenas y con más de 85 peatones. Todo es local: no manda nada por la red
- 🧪 F9, Ajustes, Juego, "Vida ambiental": apagada, baja, media (por defecto) o alta. En `coop.ini`, `[game]` `living_world` = 0 a 3
- 🧪 Ratas junto a contenedores y bolsas de basura (a 35 m como mucho, sin nadie a menos de 8 m): de 1 a 3 por contenedor según el nivel, el triple de probables de 21 a 5 h, como mucho 3, 6 o 9 a la vez. Dan vueltas cerca de su contenedor; si el jugador, otro jugador, alguien que corre o un coche en marcha se acerca a menos de 7 m, huyen hacia la pared más cercana. Desaparecen a más de 25 m o al salir de la vista
- 🧪 Bandadas de 3 a 5 palomas en sitios abiertos (sin techo, árboles, paredes ni coches a 5 m; nunca sobre el agua), de día y sin lluvia, a 20–40 m del jugador; como mucho 4, 7 o 10 a la vez. Picotean el suelo; con alguien a menos de 9 m o un disparo a menos de 40 m sale volando toda la bandada. Al subir 2 m ya no chocan con nada, así que nunca se quedan atascadas. Desaparecen a más de 45 m o al salir de la vista
- ⬜ Casco y bastón (el paquete no trae esos modelos), zonas industriales por nombre de zona

### Pendientes (pedidos por el usuario el 2026-12-09)
- 🧪 Revisar las zonas de aterrizaje de helicópteros para que todas queden marcadas en el mapa: las H del suelo llevan una H celeste en el radar y el mapa (las de techo ya tenían la amarilla en su entrada)
- 🧪 Que todos los marcadores de helipuertos estén donde corresponden, y eliminar los que sobren: revisado en el código, una sola tabla de 8 H sin repetidas; falta mirarlas en el juego
- 🧪 Que todos los marcadores de helipuertos donde se guarda también sirvan para sacar el helicóptero: la misma tabla sirve para guardar, sacar, la señal y el icono
- 🧪 Personalización de helicópteros: el taller (colores y reparación) también en cualquier H, con el helicóptero propio aterrizado en su centro
- 🧪 Revisar que todos los hangares con el icono de avión tengan el marcador que abre la ventana de guardado y/o personalización: los hangares con puerta de Las Venturas y Verdant Meadows tienen ahora señal en el suelo, y detenerse dentro con la aeronave propia abre F5
- 🧪 Teletransporte al punto marcado en el mapa (`/tpm`) y teletransportes rápidos (`/tpq`)
- 🧪 Interfaz propia: nombre "SA:Together" y colores propios (gris oscuro con acento ámbar)
- ⬜ Logo gráfico propio de SA:Together

## Decisiones

### Pedidas por el usuario
- Trabajar en una carpeta aislada, sin tocar el juego instalado.
- Como máximo 4 jugadores (cambiado el 2026-12-09: antes se pedía admitir más de 4).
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

### Desafíos de 2 a 4 jugadores (pedidos por el usuario el 2026-12-09)
- Todos los jugadores, hasta 4, pueden unirse a un desafío dentro de la espera de 20 s; puestos del 1.º al 4.º según cada actividad; empates y abandonos sin congelar a los demás.
- Decisiones mías: el billar sigue siendo de dos; el mismo resultado comparte puesto (1, 1, 3) y una carrera o un triatlón sin terminar va al final; quien lanzó el desafío puede irse y los demás siguen; entre dos jugadores, los textos de siempre ("ganas", "gana X", "empate"), y con más, el puesto ("puesto 2 de 4").

### Helipuertos, teletransportes, interfaz y búsqueda (pedidos por el usuario el 2026-12-09)
- Taller también para helicópteros en las H (antes solo en los puntos de aviones). Límite de 4 jugadores sin cambios.
- Decisiones mías: `/tpm` y `/tpq` son comandos del chat, como `/goto`, y el host los bloquea igual que `/goto`; los viajes rápidos van a puntos ya medidos para las aeronaves; la búsqueda compartida solo sube el nivel, nunca lo baja.

### Vida ambiental (pedida por el usuario el 2026-12-09)
- Pedido: objetos y animaciones de Busy Pedestrians en `assets\living\`, sin reemplazos de skins, vehículos ni `.asi`/`.cleo`; feature `living-world` local, con pausa en misiones, interiores y con más de 85 peatones; ajuste en F9.
- Fauna (pedida el 2026-12-09): ratas y palomas de los paquetes Rats at the trash can y Birds, sin entidades del juego y sin nada por la red.
- Decisiones mías de la fauna: cada rata o paloma es una posición y un modelo nuestro que se dibuja justo después del mundo, no un `CObject` ni un `CPed`, así que `Peds`, `Props` y `Vehicles` no la ven. Las animaciones son modelos que se alternan, como en los scripts originales (el paquete no trae `.ifp`). Las palomas solo salen de 6 a 20 h y sin lluvia, como en el original. De los dos paquetes no se usan los scripts CLEO ni los sonidos de las alas.
- Bares (pedidos el 2026-12-09): 7 bares con zona exterior e interior, coches y clientes locales, excepción a la pausa de interiores dentro de su sala; el objeto en la mano de los peatones se conserva tras choques y muerte hasta que desaparecen o quedan a más de 55 m.
- Decisiones mías de los bares: los clientes son peatones de script que `Peds` marca como locales (`MarkLocal`) y nunca anuncia; los coches, vehículos de script que `Vehicles` no anuncia mientras nadie los maneje (`KeepLocal`); desde el 2026-12-09 están abiertos y el que se lleva un jugador pasa a la red como cualquier coche (`ReleaseLocal`). En El Quebrados y Tierra Robada el juego no tiene ningún bar: queda una calle con ambiente exterior y sin interior. Ten Green Bottles, Misty's y The Craw Bar comparten la sala 11; el Welcome Pump es la cafetería de la sala 1 y Lil' Probe'Inn la sala 18 (sin camarero en estas dos: los sitios se miden en el juego). Las plazas y los puntos de las personas salen de un relevamiento hecho en el juego con un bot temporal (la superficie bajo cada punto y el tramo entre los dos nodos de calle más cercanos): los coches solo sobre asfalto a 6,5 m o más del centro del carril o sobre tierra o pasto a 4,5 m o más, nunca sobre vereda; las personas a 3 m o más del carril y fuera del paso de los coches. Quedan escritos en `BarLocations.cpp`. El Welcome Pump tiene 2 plazas (el frente de la cafetería es la banquina de la ruta) y Gaydar Station 1: ahí salen menos coches que los que pide el nivel. En Misty's se quitó la plaza frente a la puerta, que sobresalía hacia la calle, y las personas junto a los coches van del lado de la vereda. Las sillas de la sala 17 y el billar de las salas 11 y 18 salen del IPL del juego; las salas 1 y 18 no tienen sillas sueltas, así que ahí nadie se sienta. El sentado va sin colisión y congelado sobre la silla; el taco es el arma del juego (tipo 7) en un peatón local. El borracho de la ciudad se apoya en la fachada con la botella; no se usa `WALK_drunk` porque con la animación quieta el peatón vuelve a su sitio a cada vuelta. Los modelos se eligen por bar y hora, así que en los juegos de todos salen los mismos, aunque cada uno tenga los suyos. Un cigarrillo o una botella que termina con su rutina sí se quita; si la rutina se corta por un peligro, queda en la mano.
- Decisiones mías: los objetos se dibujan sobre el hueso de la mano después de cada peatón (hook de `CPed::Render`), no como `CObject`. Un `CObject` en la mano de un peatón compartido lo enviaría `Props` a los demás jugadores con un número de modelo que su juego no tiene, y ocuparía el pool de objetos. Los modelos se reconocen por su nombre de `peds.ide`, no por su número. Las rutinas usan las animaciones del propio juego (`SMOKING`, `BAR`, `COP_AMBIENT`); del paquete se usan 3 animaciones de caminar (bloque `LIVING`).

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
- **2026-12-09, bares (BarLife), cinco rondas automáticas con un juego (nivel 3, 22–23 h):** sin crashes ni errores en el registro.
  - Ten Green Bottles: 5 coches en las plazas medidas (Savanna, Voodoo, Greenwood, Blade, Tahoma), ninguno en la calzada ni tocándose; 6 personas (radiocasete con uno rapeando y otro bailando, dos bebiendo y uno fumando en la puerta, uno orinando atrás). Sala 11: 8 clientes (barra 3, mesa 1, billar 1, mirando 1, bailando 2) y camarero, 17 puntos sin ninguno fuera.
  - Welcome Pump: 2 coches (sus 2 plazas) y 6 personas de campo (borrachos en el suelo, fumador apoyado, dos charlando junto a un coche, uno orinando atrás), sin música. Sala 1: 8 clientes (barra 1, mesas 7), sin camarero.
  - Gaydar Station: 1 coche (su única plaza) y 6 personas de ciudad (pareja en la puerta, fumador, borracho apoyado, dos bailando con música). Sala 17: 8 clientes (barra, mesa, sillas, mirando y bailando) y camarero.
  - Robo en Ten Green Bottles: coche abierto, un Families (modelo 105) sin armas saca al jugador unos 10 s después y se lleva el coche; en el estacionamiento cerrado de atrás queda encerrado y usa la salida de respaldo (baja, cierra y vuelve a la puerta). Si el jugador se aleja 150 m con el coche, el coche sigue y la escena del bar se quita; 15 s después de bajarse, sigue ahí.
  - Robo en Welcome Pump: 2 atacantes visibles, con pala y pistola (armas 6 y 22); bajan al jugador y lo matan, y la escena se limpia.
  - Robo en Gaydar Station: 2 atacantes con el arma 13 cargada a tiempo (sin la espera de 3 s); en una ronda bajaron al jugador de 110 a 60, en otra se golpearon entre ellos.
  - Sin probar: Lil' Probe'Inn, Misty's, The Craw Bar y El Quebrados por dentro, otros jugadores, y los coches del bar en los juegos de los demás.

## Problemas conocidos
- Bares: en Gaydar Station los dos atacantes cuerpo a cuerpo a veces se golpean entre ellos en vez de al jugador (la IA del juego). En Ten Green Bottles el coche recuperado puede quedar encerrado por los otros: entonces queda cerrado en su sitio en vez de irse.
- Bares: al bajar del coche, el peatón figura invisible durante un instante (la animación de bajar del juego); no es de `BarLife`.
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
- Vida ambiental: la posición de cada objeto en la mano sale de los scripts originales y no se revisó de cerca en el juego. Los peatones compartidos con otro jugador hacen allá la misma animación, pero sin el objeto en la mano.
- Vida ambiental: los modelos y la animación son de Busy Pedestrians, Rats at the trash can y Birds (ArtemQa146). No se comprobó si su autor permite redistribuirlos dentro de SA:Together.
- Fauna: las ratas y las palomas no se pueden matar (no son entidades) y no se ven en los juegos de los demás jugadores; cada juego tiene las suyas.

## Cambios

### 2026-12-09: vida ambiental (fase 4: bares)
- Archivos nuevos en `src/client/features/living-world/`: `BarLocations` (bares, salas, plazas de estacionamiento, puntos de las personas y zona de cada bar) y `BarLife` (escenas exterior e interior). `LivingWorld` no pausa dentro de la sala de un bar; `Fauna::ScanThreats` detecta disparos también por la bajada de balas (así cuenta los de otros jugadores).
- Corregido: la huida usaba `0x05DD`, que en `main.scm` recibe un peatón del que huir; la x del punto se leía como un número de peatón y el juego se caía en `CPool::GetAt`. Ahora usa `0x05DA` (`TASK_FLEE_POINT`).
- Prueba con 3 juegos en un PC (Ten Green Bottles y Welcome Pump, nivel alto, bot temporal): el host se colgó en `DINPUT8` al arrancar un socio (el problema conocido), así que valen los resultados de los dos socios. Afuera, 3 coches y 5 personas; adentro, 8 clientes y camarero en la sala 11 (sin camarero en la sala 1). Reaccionan a disparos de afuera y de adentro, también los de otro jugador. Con la marca de misión, en 1 s quedan 0 coches, 0 personas y 0 objetos. Los objetos en la mano siguen tras matar al peatón. 90–130 FPS y 245–260 MB por juego.
- Plazas y puntos fijos por bar (relevamiento en el juego, ver Decisiones), actividades por zona y clientes por mueble. Compilado (`build.py dist` sin avisos) e instalado en la copia de pruebas; esta versión todavía no se probó en el juego.

### 2026-12-09: bares, coches robables y represalias
- `BarLife`: los coches de afuera se crean sin cerrar. Al detectar al jugador entrando (tarea de subir al coche), manejando o golpeando un coche del bar, una sola reacción por escena. El coche manejado sale de la escena, pasa a coche normal del juego (`MARK_CAR_AS_NO_LONGER_NEEDED`) y `Vehicles::ReleaseLocal` (nuevo) lo saca de la lista de coches locales, así se anuncia como cualquier otro aunque quede vacío.
- Ten Green Bottles: `TASK_ENTER_CAR_AS_DRIVER` (`0x05CB`), que saca al conductor; luego maneja al nodo de calle más cercano (`0x05D1`) y desde ahí da vueltas (`0x05D2`, estilo 2); si a los 20 s no se movió 8 m, baja (`0x05CD`), cierra el coche y camina a la puerta. Si el jugador se aleja 25 m o pasan 25 s, se rinde y el coche queda del jugador. El resto: `GIVE_WEAPON_TO_CHAR`, `SET_CURRENT_CHAR_WEAPON` y `TASK_KILL_CHAR_ON_FOOT`, con el modelo del arma pedido antes (`CWeaponInfo::GetWeaponInfo`) y a puños si no llega en 3 s.
- Corregido tras la prueba: los peatones del bar se fijaban con `0x0337`, que es `SET_CHAR_VISIBLE`, así que el que reaccionaba quedaba invisible (y su arma); ahora `0x0638` (`SET_CHAR_STAY_IN_SAME_PLACE`), en los tres sitios. El golpe al coche solo cuenta si lo dio el jugador o su coche (`m_pDamageEntity`, `+0xDC`): el tráfico ya no dispara la represalia. En la sala 11 se movieron los puntos de baile y del que mira, que caían en el rincón de la máquina de discos sin sitio libre; el ajuste fino de cada punto prueba 17 desplazamientos (hasta 0,7 m) y anota en el registro el que queda fuera.
- Prueba funcional con un juego (nivel 3, ventana, modo libre, bot temporal que no queda en el mod; ver Comentarios de las pruebas). Compilado sin avisos e instalado en la copia de pruebas.

### 2026-12-09: vida ambiental (fase 3: fauna)
- `assets\living\` suma 10 archivos (42 en total, 1,1 MB): `ratqa.dff`, `ratqa2.dff` y `living_rat.txd` de `rats-at-the-trash-can`, y `bird_s1`–`bird_s3.dff`, `bird_f1`–`bird_f3.dff` y `living_birds.txd` de `birds`. `AssetLoader` los lee como los objetos.
- Archivos nuevos en `src/client/features/living-world/`: `Fauna` (dibujo después de `RenderScene`, en la llamada de `Idle` a `CVisibilityPlugins::RenderWeaponPedsForPC`, con la luz de peatones y objetos; suelo, vista y amenazas), `RatSpawner` y `BirdSpawner`. Las pausas de `LivingWorld` (misión, interior, escena, más de 85 peatones, apagada) quitan toda la fauna al momento.
- Probado en la copia de pruebas (host solo, nivel alto, con un bot temporal que no queda en el mod). En Pershing Square, a mediodía, salen bandadas hasta llegar a 10 palomas; tras un disparo al aire 2 s después quedan 7: vuelan y desaparecen las que están a menos de 40 m. En las bolsas de basura de Grove Street a las 23 h sale una rata y huye hacia la valla al acercarse el jugador. Con la marca de misión todo se quita al instante y vuelve al quitarla. Las capturas muestran las palomas y la rata con luz y textura correctas y apoyadas en el suelo. Sin errores ni entradas nuevas en `crash.log`; 100–130 FPS.

### 2026-12-09: vida ambiental (fases 1 y 2)
- `assets\living\` (32 archivos, 764 KB) sale de `busy-pedestrians-peds-events-project`: 25 modelos (maletines, bolsos, bolsas, periódicos, café, vaso, botella, cigarrillo, paraguas, cajas de herramientas), 6 diccionarios de texturas recortados a las 28 texturas que usan y `living.ifp` con 3 animaciones (`WalkSmoke`, `Walk2`, `RainRight`). `build.py dist` lo copia a `coop\assets\living\`.
- Feature nuevo `src/client/features/living-world/`: `LivingWorld` (módulo, pausas y ajuste), `AssetLoader` (lee los archivos una vez por partida, sin tocar `gta3.img`) y `PedAmbientBehavior` (peatones, objetos, rutinas y dibujo).
- La carga de `.ifp` al final de la tabla de animaciones pasa de `Emotes` a `shared/game` (`anim::LoadTailBlock`), para que las animaciones propias de los jugadores y las de la vida ambiental no usen los mismos lugares.
- Probado en la copia de pruebas (host solo, nivel alto, 3 minutos): cargan los 25 modelos y el `.ifp`, hasta 5 peatones con objeto y rutinas, sin errores.
- Probado con 3 juegos en un mismo PC (host y dos socios, nivel alto, unos 3 minutos en Grove Street, con un bot temporal que no queda en el mod). En los tres cargan los 25 modelos, los 6 diccionarios y el bloque `LIVING`, sin errores ni avisos de `Props.cpp`. Al marcar una misión (solo la marca `$ONMISSION`, no una misión de verdad) cada juego quita en menos de 1 s los objetos y las rutinas, y los vuelve a poner al terminar. Un disparo del host corta sus rutinas al instante; las de los socios siguen. Los peatones compartidos repiten en los otros juegos las rutinas (mirar el reloj, fumar, beber), sin el objeto. La memoria se mantiene (cada juego sube de 2 a 7 MB y se queda ahí) y `crash.log` no tiene crashes, solo los avisos de "Device Selection". Hubo un parón de unos 10 s a la vez en los tres juegos por un cambio de pantalla de Windows, no de la vida ambiental. Con 3 juegos, "Device Selection" tarda más de 30 s en aparecer en el último.

### 2026-12-09: desafíos de 2 a 4 jugadores
- Un desafío admite a todos los que acepten en los 20 s del aviso, hasta 4 (el billar, 2). La tabla de arriba muestra a todos, y el resultado, el puesto de cada uno: el mismo resultado comparte puesto (1, 1, 3).
- Si alguien se va, se reinicia o abandona, queda fuera y los demás siguen; si no queda nadie más, el desafío se cancela.
- Protocolo: `G_CONTEST` lleva al final quién lanzó el desafío, y hay un mensaje nuevo (`OP_JOINED`). Con un juego de la versión anterior, los desafíos de dos siguen funcionando; los de tres o más necesitan esta versión en todos.
- Probado con 3 juegos en un mismo PC (host y dos socios, con un bot temporal que juega Kickstart y no queda en el mod). Ronda 1: 500, 500 y 300 dan 1.º, 1.º y 3.º, con el mismo texto y la misma tabla en los tres juegos. Ronda 2: un socio cierra su juego a mitad; los otros dos ven «queda fuera de la competencia; los demás siguen» y el desafío termina entre dos con «ganas tú» y «gana Prueba2». `contest::TestRun` (en `Contest.h`) es el enganche de ese bot; el mod no lo llama.

### 2026-12-09: helipuertos, teletransportes, interfaz propia y búsqueda compartida
- Taller de helicópteros en las H; señal en los hangares con puerta, y F5 al detenerse dentro con la aeronave propia; H celeste en el mapa para las H del suelo.
- Comandos `/tpm` y `/tpq`. `/goto` funciona igual.
- El mod se llama "SA:Together" (`COOP_NAME` en `src/common/config/version/Version.h`). Las carpetas y nombres internos (`SA-COOP` en `%LOCALAPPDATA%`, la regla del firewall) no cambian, para no perder datos.
- Colores propios de los menús, todos en `src/client/shared/ui/widgets/Widgets.h`. La opacidad y la disposición no cambian.
- Búsqueda compartida, sin cambios en el protocolo.
- Medido en el juego con un módulo temporal (no queda en el mod): cada destino de `/tpq` está a cielo abierto y se busca el suelo desde su altura, nunca desde el techo. Los talleres, 8 m frente al lado de su garaje abierto a nivel del piso; en TransFender de Las Venturas están abiertos el sur y el norte, y se eligió el sur. `lv` y `vm`, 30 m al sur del Leviathan y de la pista de los aviones personales.
- Las señales de los hangares con puerta se dibujan sobre el suelo real (la caja del juego estaba 0,84 m y 0,33 m más abajo). La barra ámbar de las ventanas respeta la opacidad.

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

Los objetos y las animaciones de `assets\living\` son de Busy Pedestrians: Peds Events Project (ArtemQa146); las ratas, de Rats at the trash can (ArtemQa146, el modelo viene de Manhunt), y las palomas, de Birds (ArtemQa146).
