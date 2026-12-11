# 🎾 Juego del Tenis

👩‍💻 Autora: Almudena Pérez (56031)

📚 Prácticas de Sistemas Informáticos Industriales (ETSIDI-UPM).
Juego de tenis para dos jugadores hecho en C++ con OpenGL y GLUT.

## 🕹️ Controles
- Jugador 1: w (subir) y s (bajar) 🤖 ahora lo controla el bot
- Jugador 2: o (subir) y l (bajar)

## ⚙️ Cómo compilar
Desde la carpeta workspace:
mkdir build, cd build, cmake .. y make

## ▶️ Cómo ejecutar
Cada programa en una terminal distinta y en este orden:
1. 📝 ./logger
2. 🎾 ./tenis
3. 🤖 ./bot

⚠️ El logger va primero porque crea la FIFO, y el bot va después del tenis porque el tenis crea el fichero de memoria compartida.

## ✅ Práctica 1
- Movimiento de las raquetas y de la pelota
- README y .gitignore

## ✅ Práctica 2
- He añadido un programa logger que lee de una FIFO y muestra los puntos por pantalla 📝
- El juego escribe en la FIFO cada vez que un jugador marca un punto
- Cuando un jugador llega a 3 puntos se acaba la partida y el logger se cierra solo 🏆

## ✅ Práctica 3
- He añadido un programa bot que controla la raqueta del jugador 1 🤖
- El juego y el bot se comunican con un fichero proyectado en memoria (mmap) 🧠
- El juego escribe la posición de la pelota y de la raqueta, y el bot decide la acción: subir ⬆️, bajar ⬇️ o nada ⏸️

## ✅ Práctica 4
- He separado el juego en dos programas: servidor 🖥️ y cliente 🎮
- Se comunican con dos FIFOs: el servidor envía las posiciones y el cliente envía las teclas
- El servidor recibe las teclas en un hilo aparte (pthread) para que el juego no se bloquee 🧵
- El logger habla con el servidor y el bot con el cliente 🤖
- Para jugar: ./logger, ./servidor, ./cliente y ./bot (en ese orden)

## ✅ Práctica 5
- He cambiado las FIFOs entre cliente y servidor por sockets 🌐
- El servidor escucha en 127.0.0.1:4200 y el cliente se conecta y envía su nombre 👋
- Las coordenadas y las teclas van por la misma conexión (Send y Receive)
- El logger y el bot siguen funcionando igual 📝🤖
