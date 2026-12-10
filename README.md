# Caperucita Roja: El Lobo Impostor

Juego web interactivo de Educación Infantil centrado en la seguridad en Internet. Caperucita debe recorrer el bosque hasta la casa de la Abuelita e identificar mensajes peligrosos para no caer en las trampas del Lobo Impostor.

## Objetivo educativo

El proyecto enseña a niñas y niños a reconocer situaciones de riesgo en línea mediante cinco paradas en las que aparecen personajes reales o impostores. Las decisiones se toman con un **Semáforo del Bosque**:

- **Rojo**: el mensaje es una trampa.
- **Amarillo**: se pide una pista al Cazador.
- **Verde**: el mensaje es seguro.

Las situaciones trabajadas incluyen:

- No facilitar nombre, teléfono o datos familiares.
- No compartir fotos, ubicación o secretos con desconocidos.
- Avisar a una persona adulta ante una petición sospechosa.
- Identificar impostores que se hacen pasar por conocidos.
- Contrastar información y pistas visuales antes de actuar.

## Cómo jugar

1. Pulsa **Empezar aventura** y elige el nivel: **3 años** (2 paradas), **4 años** (3 paradas) o **5 años** (las 5 paradas).
2. Camina por el bosque hasta cada señal del nivel elegido.
3. Escucha o lee el mensaje recibido en la tablet.
4. Elige rojo, amarillo o verde en el Semáforo del Bosque.
5. Recoge estrellas y flores al saltar por el camino.
6. Completa las paradas del nivel y ayuda a Caperucita a llegar a casa de la Abuelita. En los niveles de 3 y 4 años, el camino final es más corto.

Al finalizar la partida se muestran los mensajes resueltos y los objetos recogidos.

## Controles

### Pantalla táctil

- **Caminar**: una pulsación breve da un paso; mantén pulsado el botón para seguir caminando y suéltalo para parar.
- **Atrás**: mantiene pulsado el botón de flecha izquierda.
- **Saltar**: pulsa el botón correspondiente o toca la parte superior del bosque.
- **Semáforo**: pulsa rojo, amarillo o verde según la decisión.
- **Sonido**: usa el botón de altavoz para activar o silenciar la narración.
- **Pantalla completa**: pulsa el botón circular de las esquinas para entrar o salir de pantalla completa.

### Teclado

- Flecha derecha o **D**: caminar hacia delante.
- Flecha izquierda o **A**: retroceder.
- Flecha arriba, barra espaciadora o **W**: saltar.

## Ejecución

El proyecto no necesita instalación ni dependencias de JavaScript. Es una página estática formada por un único archivo.

Desde el directorio del proyecto:

```bash
python3 -m http.server 8000
```

Después, abre `http://localhost:8000` en el navegador.

También puede abrirse directamente el archivo `index.html`, aunque se recomienda usar un servidor local para evitar restricciones del navegador y facilitar la reproducción de audio.

## Tecnologías

- HTML5.
- CSS3 y animaciones.
- Canvas 2D para el escenario, los personajes y los efectos.
- JavaScript sin frameworks ni dependencias.
- Web Audio API para efectos sonoros sintetizados.
- Web Speech API para la narración en español.
- SVG generado por JavaScript para los medallones e ilustraciones.
- Google Fonts para la tipografía visual.

## Compatibilidad

La interfaz se adapta al ancho, alto y orientación de la pantalla:

- Tablets y pizarras digitales, tanto en horizontal como en vertical.
- Navegadores modernos de escritorio y móvil, incluidos teléfonos en horizontal.
- Dispositivos táctiles y controles de teclado.

Los mensajes y sus controles se reorganizan para permanecer visibles en pantallas pequeñas. En ventanas excepcionalmente bajas, los cuadros permiten desplazarse en lugar de recortar contenido.

Las voces disponibles dependen del sistema operativo y del navegador. Si no existe una voz española, el navegador usará una voz disponible o mostrará el texto sin que eso impida jugar.

## Estructura del proyecto

```text
caperucita_lobo_impostor/
├── index.html  # Interfaz, estilos, ilustraciones y lógica completa
└── README.md   # Documentación del proyecto
```

## Personalización

Las cinco paradas del juego están definidas en el array `STOPS` dentro de `index.html`. Cada parada puede mostrar al azar su mensaje original o una variante, sin cambiar el número de paradas. Cada parada también puede modificar su posición, personaje, nombre del remitente, clasificación como segura o peligrosa, pistas, retroalimentación y voz.

El motor gráfico y la interfaz están contenidos en el mismo archivo, por lo que no se requiere compilar ni transpilar código.

## Sugerencia didáctica

Conviene acompañar la actividad con estas preguntas:

- ¿Qué datos no debemos compartir?
- ¿Quién puede ayudarte si recibes un mensaje extraño?
- ¿Por qué una persona conocida puede resultar sospechosa si pide datos o fotos?
- ¿Qué debemos hacer antes de contestar a un desconocido?

## Licencia

Este proyecto, creado por **Enrique Molina Díaz**, se distribuye bajo la licencia [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es) (CC BY-NC-SA 4.0).

Puedes compartir y adaptar el contenido, siempre que atribuyas la autoría, no lo uses con fines comerciales y distribuyas las obras derivadas bajo la misma licencia.

