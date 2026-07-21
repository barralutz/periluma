# PeriLuma

**Estado:** concepto inicial  
**Plataforma objetivo:** Windows 11  
**Proyecto relacionado:** SpatialAudioLab

## Idea

PeriLuma es un sistema de proyeccion ambiental inspirado en Microsoft IllumiRoom. Utiliza un
proyector como segunda pantalla para extender juegos y peliculas mas alla de los bordes de una TV,
ocupando la pared con luz, movimiento y efectos perifericos sincronizados en tiempo real.

La experiencia combina dos fuentes de inmersion:

- La imagen del juego o pelicula, capturada y transformada en efectos para el proyector.
- La actividad espacial de SpatialAudioLab, utilizada opcionalmente para hacer reaccionar la
  proyeccion a impactos, graves y energia procedente de distintas direcciones.

PeriLuma debe ejecutarse como una aplicacion independiente. La integracion con SpatialAudioLab se
hace mediante una interfaz pequena y de solo lectura, evitando que la carga grafica o un fallo del
proyector pueda interrumpir el audio.

## Instalacion de referencia

La configuracion inicial contempla:

- Una TV instalada contra una pared.
- Espacio de proyeccion a ambos lados y por encima de la TV.
- Poco espacio disponible debajo de la TV.
- Un proyector instalado en el techo y expuesto por Windows como pantalla secundaria.
- Un PC que ejecuta juegos, peliculas y SpatialAudioLab.

La superficie util tendra forma de **U invertida**. El rectangulo de la TV y cualquier mueble,
parlante o superficie reflectante se excluyen mediante mascaras configurables.

## Experiencia propuesta

### Extension ambiental

Los bordes de la imagen principal se prolongan sobre la pared con desenfoque, reduccion de detalle
y una caida gradual de intensidad. El objetivo no es duplicar la pantalla, sino estimular la vision
periferica sin distraer del contenido principal.

### Efectos perceptuales

El motor puede superponer efectos como:

- Destellos localizados por explosiones o cambios intensos de luz.
- Flujo de movimiento que acompañe giros de camara y desplazamientos.
- Particulas, humo, lluvia, nieve o chispas fuera de la pantalla.
- Pulsos de color y luminosidad asociados al audio.
- Atenuacion automatica durante escenas oscuras o interfaces estaticas.

### Sincronizacion espacial con audio

Cuando SpatialAudioLab este activo, PeriLuma podra leer sus medidores por canal. Un sonido intenso
en los canales izquierdos, derechos o superiores puede producir una respuesta visual en la zona
equivalente de la pared. Esta capacidad sera opcional y posterior al primer prototipo.

## Arquitectura conceptual

El flujo principal sera:

```text
Juego o pelicula
      |
      v
Captura de pantalla de baja latencia
      |
      v
Analisis de bordes, color, luminancia y movimiento
      |
      v
Motor de efectos + perfil de calibracion
      |
      v
Ventana sin bordes a pantalla completa en el proyector
```

Los componentes tendran responsabilidades separadas:

1. **Captura:** obtiene cuadros de una pantalla o ventana sin modificar el juego.
2. **Analisis:** trabaja sobre una copia de baja resolucion para reducir el uso de GPU.
3. **Efectos:** genera la extension periferica y las capas reactivas.
4. **Calibracion:** transforma el lienzo virtual a la geometria real de la pared.
5. **Render:** presenta el resultado exclusivamente en la salida del proyector.
6. **AudioLink:** recibe medidores de SpatialAudioLab sin participar en su ruta de audio.

## Primera version recomendada

El MVP no necesita Kinect ni una camara. Incluye:

- Seleccion de la pantalla o ventana que se desea capturar.
- Seleccion del proyector como salida secundaria.
- Calibracion manual mediante cuatro esquinas y limites independientes.
- Mascara central para impedir que el proyector ilumine la TV.
- Superficie de salida en U invertida: izquierda, arriba y derecha.
- Extension suavizada de los bordes de la imagen.
- Modos de color ambiental y flujo de movimiento.
- Controles de brillo, saturacion, desenfoque y velocidad de respuesta.
- Perfiles guardados para juegos y peliculas.
- Tecla global para activar, pausar o apagar inmediatamente la proyeccion.
- Registro de rendimiento, cuadros perdidos y latencia aproximada.

Esta version permite validar el brillo, el campo de vision, las sombras y la latencia del proyector
antes de invertir en sensores adicionales.

## Evolucion posible

### Etapa 2: calibracion con webcam

Una webcam observa patrones proyectados para localizar automaticamente la TV y la superficie util.
Tambien permite corregir perspectiva y compensar parcialmente el color de la pared.

### Etapa 3: geometria de la habitacion

Un sensor de profundidad, como Kinect o RealSense, genera un mapa de paredes y objetos. Los efectos
pueden adaptarse a muebles, esquinas y volumenes, acercando la experiencia al IllumiRoom original.

### Etapa 4: efectos especificos

Se podran añadir perfiles de efectos por juego, telemetria cuando el titulo la exponga y escenas
preparadas para SpatialAudioLab Cinema. Estas integraciones no son necesarias para el sistema
generico de captura de pantalla.

## Papel de la tira RGB existente

La tira con conexiones `R`, `G`, `B` y `+` puede complementar el proyector como iluminacion global,
pero toda la tira mostrara un unico color. Necesita una fuente de alimentacion adecuada y una etapa
de potencia con MOSFET; no debe conectarse directamente a un microcontrolador.

Puede emplearse para iluminar la zona inferior, donde hay poco espacio de proyeccion, usando el
color promedio de la escena. El control individual por zonas requeriria cortar la tira y cablear
cada segmento por separado, o reemplazarla por una tira direccionable.

## Restricciones conocidas

- El negro de un proyector emite algo de luz y puede reflejarse sobre la TV.
- La calidad depende del brillo, contraste, distancia de tiro y latencia del proyector.
- Una pared oscura, coloreada o con objetos reduce la fidelidad del resultado.
- HDR requiere transformar correctamente luminancia y color antes del analisis.
- Algunos servicios con DRM pueden impedir la captura y producir una imagen negra.
- El modo de pantalla completa exclusiva de algunos juegos puede necesitar una ruta de captura
  alternativa.
- La proyeccion no debe interferir con interfaces importantes ni producir destellos peligrosos.

## Criterios de exito del prototipo

- La proyeccion coincide visualmente con los limites de la TV y la pared.
- El contenido central nunca se duplica sobre la pantalla fisica.
- Los efectos responden con una latencia suficientemente baja para no sentirse separados del juego.
- La extension periferica se mantiene fluida y estable durante una sesion completa.
- SpatialAudioLab conserva su funcionamiento y latencia aunque PeriLuma se cierre o falle.
- El usuario puede apagar todos los efectos inmediatamente mediante una tecla de emergencia.

## Decisiones pendientes

Antes del diseño tecnico definitivo se necesita registrar:

- Marca y modelo exactos del proyector.
- Distancia entre proyector, TV y pared.
- Tamaño de la TV y dimensiones libres a cada lado y arriba.
- Color y textura de la pared.
- GPU utilizada por el PC.
- Resolucion y frecuencia admitidas por la entrada del proyector.
- Prioridad inicial: juegos, peliculas locales o ambos.
- Necesidad de conservar compatibilidad con HDR.

## Principio del proyecto

La TV entrega la imagen detallada; el proyector construye sensacion de espacio. PeriLuma prioriza
movimiento, luz y coherencia periferica por encima de replicar fielmente cada pixel.
