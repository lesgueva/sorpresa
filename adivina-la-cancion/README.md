# 🎧 Adivina la canción

Duelo musical para dos, cada uno en su móvil: suena una canción, hay 8 cartones y gana el punto quien acierta primero.

## Reglas
- Acertar el primero: +1 · acertar tarde: 0 · fallar: −1.
- 🔥 **Combo:** si eres el primero en acertar 3 canciones seguidas, +1 punto extra (y la racha vuelve a empezar). La racha se rompe si fallas, si el rival acierta antes o si no respondes.
- Se juega a 5, 10, 15 o 20 rondas.

## Cómo se juega
1. Uno elige «Crear partida», su nombre, una temática y las rondas. Le sale un código de 4 letras.
2. El otro elige «Unirme con código» e introduce el código.
3. Quien creó la partida pulsa «Empezar».

## Temáticas
Por época (pop español 80s/90s/2000s/actual, hits internacionales 80s/90s/2000s, éxitos actuales, años 60 y 70),
por estilo (rock clásico, rock español, rock 90-2000, indie español, reggaeton clásico y actual, pop latino,
baladas, dance, hip hop, flamenco y rumba), mezcla de todo, o tus propios artistas.

## Detalles técnicos
- Un único `index.html`, sin dependencias que instalar. Hay que servirlo por internet (por ejemplo con GitHub Pages).
- Canciones: fragmentos de 30 s de iTunes, con Deezer como respaldo; o tus propios archivos de audio.
- Conexión entre móviles: **sin conexión directa**. Cada móvil se conecta a cuatro servicios MQTT públicos y gratuitos
  (EMQX, HiveMQ, Mosquitto y Eclipse) y los mensajes del juego viajan por ellos, así que funciona con cualquier red
  (wifi, 4G/5G). Basta con que los dos móviles coincidan en uno. Los mensajes llevan un identificador de partida y de jugador
  para ignorar a terceros. Quien crea la partida decide quién acertó primero, compensando la latencia.
- Los errores distinguen entre fallo de los servicios de mensajes y partida sin respuesta (código mal o anfitrión ausente).
- Quien crea la partida debe dejar la pantalla encendida; la página la mantiene activa y se reconecta al servicio al volver a primer plano.
