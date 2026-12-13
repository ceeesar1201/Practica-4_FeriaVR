# La Feria del Primer Paso – Práctica 4 RV

**Autor:** César Oliva Torres

**Asignatura:** Desarrollo de Experiencias de Realidad Virtual – Grado en Diseño de Videojuegos (Universidad de Burgos)

**Versiones:** Unreal Engine 5.8 · Meta XR Plugin 1.207.0 · Meta XR Simulator v81 (portable, no incluido en el repositorio)

Tutorial de unos 4 minutos para superar el **efecto novedad** de la realidad virtual. El usuario recorre seis casetas de feria y en cada una aprende una sola acción nueva (mirar, agarrar, soltar, lanzar, teletransportarse y combinarlo todo) sin leer instrucciones. Al terminar, se abre un portal que lleva a la experiencia principal: la sala de minijuegos de la Práctica 3.

---

## Cómo ejecutarlo

1. Clonar el repositorio y abrir `Practica4-FeriaVR.uproject`.
2. Para probar sin gafas: descargar el Meta XR Simulator v81, colocar su carpeta (`meta_xr_simulator_windows_81.0.0.865.254`) en la raíz del proyecto y ejecutar `LanzarConSimulador.bat`. Con las Quest: conectar por Meta Quest Link y abrir el `.uproject`.
3. El mapa por defecto es `Content/Practica4/Mapas/Mapa_Tutorial`. Pulsar **VR Preview**.
4. Si aparece el aviso *LIGHTING NEEDS TO BE REBUILT*, usar **Build → Build Lighting Only**. No afecta al funcionamiento.
5. Para probar una caseta concreta sin hacer las anteriores: seleccionar `BP_GestorTutorial` en el mapa y cambiar **Paso Actual** (0 = globos … 5 = campana).

---

## Fase 1 – Análisis: qué debe aprender el usuario

### Usuario objetivo

Una persona que nunca ha usado RV, por ejemplo un familiar o alguien de otro grado. Sabe mirar, señalar y coger cosas con la mano. No sabe qué botón del mando hace cada cosa, que sus manos virtuales no son sus manos, ni que existe el teletransporte. Durante los primeros minutos mira alrededor, se mira las manos y prueba botones al azar: es el efecto novedad.

### Acciones básicas y orden

El orden va de menos a más difícil. Cada acción se apoya en la anterior y en cada paso solo se pide una cosa nueva.

| Orden | Acción | Por qué en este orden |
| --- | --- | --- |
| 1 | Mirar alrededor | Es lo que el usuario hace de forma natural. No usa botones y aprovecha la curiosidad del efecto novedad |
| 2 | Agarrar | Es la acción básica de casi cualquier experiencia. Es el primer botón que aprende |
| 3 | Soltar con intención | Muchos novatos sueltan sin querer o no saben soltar. Se practica colocando algo en un sitio |
| 4 | Lanzar | Combina agarrar, mover el brazo y soltar en el momento justo |
| 5 | Teletransportarse | Es lo más extraño para un novato y puede marear, así que va cuando ya tiene confianza |
| 6 | Combinar todo | Comprueba lo aprendido y prepara la experiencia principal |

El giro por pasos no se enseña de forma explícita: el usuario puede girar físicamente, que es más cómodo. Aparece en la tabla de controles.

### Puntos de bloqueo y cómo se resuelven

| Bloqueo | Qué le pasa al usuario | Solución en el prototipo |
| --- | --- | --- |
| No encuentra el botón de agarre | Pulsa el gatillo o A/B y no pasa nada | El objeto brilla más al acercar la mano. A los 20 s brilla con fuerza y suena una llamada |
| Suelta el objeto sin querer o se le cae | La pelota o el mazo caen al suelo | A los 3 s vuelven solos a su sitio con un «pop» y confeti. Nunca se pierden |
| Lanza mal y no consigue tirar las latas | Falla los tiros | Las pelotas vuelven solas a la mesita. A los 40 s el objetivo baja de 3 a 2 latas |
| No se da la vuelta | Un globo está a su espalda y no lo ve | Cada globo emite un sonido espacial. A los 20 s suena más fuerte y a los 40 s el globo se coloca delante de su cara |
| No sabe teletransportarse | Camina físicamente o no se mueve | Unas marcas luminosas en el suelo llevan hasta el círculo, que late y suena. A los 20 s brilla y suena más fuerte |
| No golpea con fuerza suficiente | El indicador de la campana no llega arriba | Ve hasta dónde ha llegado y puede repetir. A los 40 s basta un golpe más flojo |
| Se marea | Malestar al moverse | Solo teletransporte, giro por pasos, fundidos suaves y ningún movimiento de cámara que no controle el usuario |
| No sabe qué hacer a continuación | Se queda parado | Solo hay una caseta activa cada vez, con su luz encendida. Lo que se puede usar brilla |

---

## Fase 2 – Ficha de diseño

| Campo | Contenido |
| --- | --- |
| **Nombre** | La Feria del Primer Paso |
| **Concepto** | Un recorrido por casetas de feria. En cada una el usuario hace una sola acción nueva de RV y recibe un premio. Al terminar, la campana abre el portal a la experiencia principal |
| **Acciones y orden** | 1) Mirar (globos) → 2) Agarrar (pelota) → 3) Soltar y colocar (cesta) → 4) Lanzar (latas) → 5) Teletransporte (círculo de luz) → 6) Combinar: agarrar el mazo y golpear la campana |
| **Cómo se comunica sin texto** | *Affordances:* pelota del tamaño de la mano, mazo con mango alargado, cesta abierta hacia arriba. *Señales:* lo activo brilla y suena, y brilla más al acercar la mano. *Restricciones:* solo una caseta encendida a la vez. *Guía espacial:* marcas luminosas en el suelo y sonido espacial |
| **Feedback inmediato** | En cada acierto: sonido, vibración del mando y confeti. El globo se hincha mientras se mira, cada lata que cae suena y el indicador de la campana sube según la fuerza del golpe |
| **Ayuda progresiva** | 20 s sin avanzar: el objeto activo brilla con fuerza y suena una llamada. 40 s: ayuda directa adaptada a cada caseta (el globo se pone delante, se necesitan menos latas, basta un golpe más flojo) |
| **Recompensa** | Fanfarria y confeti en cada caseta. Al final suena la campana y se abre el portal |
| **Duración estimada** | Unos 4 minutos: globos 30 s, pelota 30 s, cesta 30 s, latas 60 s, teletransporte 30 s, campana 45 s. Entre 3 y 5 minutos según el usuario |
| **Confort** | Solo teletransporte, giro por pasos, fundido de entrada y de salida, nada de texto delante de los ojos, sin movimientos de cámara automáticos |
| **Transición** | El portal aparece tras la campana. Al entrar, la pantalla funde a negro y se carga la sala de minijuegos de la Práctica 3 |

### Recorrido de las casetas

1. **Caseta 0 – Globos (mirar):** aparecen tres globos que suenan a su alrededor (delante, a la izquierda y detrás). Se explotan mirándolos durante medio segundo.
2. **Caseta 1 – La pelota (agarrar):** una única pelota que brilla sobre el mostrador.
3. **Caseta 2 – La cesta (soltar y colocar):** hay que dejar la pelota dentro de la cesta y soltarla.
4. **Caseta 3 – Latas (lanzar):** derribar al menos 3 latas de una pirámide de 6, a 2 m, con las pelotas de la mesita.
5. **Caseta 4 – El círculo de luz (teletransporte):** teletransportarse dentro de un círculo azul que late, siguiendo las marcas del suelo.
6. **Caseta 5 – La campana (combinar):** agarrar el mazo y golpear la base con fuerza para que el indicador llegue arriba y suene la campana.

### Esquema del espacio

```
            [PORTAL]
               |
        (5) CAMPANA + mazo
               |
      (4) círculo de luz  (· · · marcas en el suelo)
               |
        (3) LATAS (2 m)
               |
   [mesita 3 pelotas][(1) pelota][(2) cesta]
               ▲
     jugador  ·  (0) globos alrededor
```

---

## Tabla de controles

| Acción | Meta Quest | Meta XR Simulator | Dónde se usa |
| --- | --- | --- | --- |
| Mirar alrededor | Mover la cabeza / girar el cuerpo | Ratón (con *Headset* seleccionado) | Caseta 0 – Globos |
| Moverse físicamente | Caminar dentro del Guardian | W A S D | Todo el recorrido |
| Agarrar | Mantener el botón lateral (grip) | Mantener U | Casetas 1, 2, 3 y 5 |
| Soltar | Dejar de pulsar el grip | Soltar U | Caseta 2 – Cesta |
| Lanzar | Mover el brazo y soltar el grip en movimiento | Mantener U, avanzar con W y soltar U | Caseta 3 – Latas |
| Teletransporte | Joystick derecho hacia delante, apuntar y soltar | Mantener Y y soltar | Caseta 4 y portal |
| Apuntar el mando | Mover la mano | Seleccionar *Controller (R)* con los corchetes `[` `]` (o flechas ↑ ↓) y mover el ratón | Caseta 4 |
| Girar por pasos | Joystick derecho a izquierda o derecha | G / J | Opcional |
| Golpear | Agarrar el mazo y golpear la base | Mantener U y bajar el mando con fuerza | Caseta 5 – Campana |

---

## Fase 4 – Feedback, ayudas y confort

### Feedback por acción

| Acción | Sonido | Vibración | Visual |
| --- | --- | --- | --- |
| Mirar un globo | Pop al explotar | Ambas manos | El globo se hincha mientras se mira y suelta confeti |
| Acercar la mano | — | — | El objeto activo brilla más (a menos de 40 cm) |
| Agarrar / meter en la cesta | Fanfarria | Ambas manos | Confeti |
| Cada lata derribada | «Ding» | — | La lata cae por física |
| Llegar al círculo | Fanfarria | Ambas manos | Confeti |
| Golpe de mazo | Boing o campana | Ambas manos | El indicador sube según la fuerza |
| Portal | Whoosh | — | Confeti y fundido a negro |

### Ayudas progresivas

Las gestiona `BP_GestorTutorial` con dos temporizadores que se reinician en cada caseta.

| Caseta | Ayuda 1 (20 s) | Ayuda 2 (40 s) |
| --- | --- | --- |
| Globos | El sonido del globo sube de volumen | El globo se coloca delante de la cámara |
| Pelota | La pelota brilla con fuerza y suena una llamada | Igual que la ayuda 1 |
| Cesta | La cesta brilla con fuerza y suena una llamada | Igual que la ayuda 1 |
| Latas | Las pelotas brillan y suena una llamada | El objetivo baja de 3 a 2 latas |
| Círculo | El círculo brilla con fuerza y su sonido sube | Igual que la ayuda 1 |
| Campana | El mazo brilla y suena una llamada | El umbral de fuerza baja de 0,5 a 0,2 |

### Confort

- Solo teletransporte, sin locomoción continua. Giro por pasos.
- Fundido de negro a imagen al empezar y fundido a negro al entrar en el portal.
- Ningún movimiento de cámara que no controle el usuario.
- Sin textos flotantes: toda la información es visual o sonora.
- Mostradores a unos 95 cm de altura. Todo es alcanzable de pie o sentado.

---

## Prueba con usuario

| Caseta | Tiempo | Ayuda que saltó | Observación | Cambio hecho |
| --- | --- | --- | --- | --- |
| Globos | | | | |
| Pelota | | | | |
| Cesta | | | | |
| Latas | | | | |
| Teletransporte | | | | |
| Campana | | | | |

---

## Parámetros ajustados

| Objeto | Parámetro | Valor |
| --- | --- | --- |
| Pelota | Masa | 0,4 kg |
| Pelota | Factor de lanzamiento | 2 (con las gafas bastaría 1,2–1,5; en el simulador el lanzamiento depende de la velocidad de WASD) |
| Pelota / mazo | Tiempo para volver a su sitio | 3 s (si están a más de 50 cm) |
| Latas | Distancia al jugador | 2 m |
| Latas | Distancia para contar como caída | 15 cm |
| Mazo | Masa / Linear Damping / Angular Damping | 1,5 kg / 1 / 10 (sin física hasta que se coge, para que no ruede) |
| Campana | Velocidad de referencia / Umbral | 200 cm/s / 0,5 (0,2 con ayuda) |
| Globos | Tiempo mirando para explotar | 0,6 s |
| Círculo de teletransporte | Radio de llegada | 70 cm |
| Portal | Radio de entrada | 80 cm |
| Brillo | Base / cerca / ayuda | 1,5 / 4 / 8 |
| Ayudas | Ayuda 1 / ayuda 2 | 20 s / 40 s |

---

## Créditos

### Sonidos

Todos los sonidos son de Pixabay, bajo la [Pixabay Content License](https://pixabay.com/service/license-summary/) (uso gratuito, sin atribución obligatoria).

| Asset | Sonido original | Autor | Fuente |
| --- | --- | --- | --- |
| S_Pop | Balloon Burst | Universfield | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-balloon-burst-383750/) |
| S_Acierto | Correct | DRAGON-STUDIO | [Pixabay](https://pixabay.com/sound-effects/technology-correct-472358/) |
| S_Fanfarria | Success Vibraphone Triad | Chisper | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-success-vibraphone-triad-638320/) |
| S_GloboBucle | Magic Day Mallets Loop | Liecio | [Pixabay](https://pixabay.com/sound-effects/musical-magic-day-mallets-loop-132280/) |
| S_Llamada | Notification Sound Effect | DRAGON-STUDIO | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-notification-sound-effect-372475/) |
| S_Campana | Bell | SamsterBirdies (Freesound) | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-bell-98033/) |
| S_Boing | Boing | Chilljeremy (Freesound) | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-boing-101318/) |
| S_Portal | Ambient Metal Whoosh 1 | floraphonic | [Pixabay](https://pixabay.com/sound-effects/film-special-effects-ambient-metal-whoosh-1-174460/) |
| S_Ambiente | Outside Ambience | jamieorpen (Freesound) | [Pixabay](https://pixabay.com/sound-effects/nature-outside-ambience-29767/) |

### Contenido del motor y de la plantilla

- Formas básicas (Cube, Sphere, Cylinder, Plane): Unreal Engine (Epic Games).
- Textura `T_Perlin_Mask` del material del portal: contenido del motor (Epic Games).
- Efectos hápticos `GrabHapticEffect` y `PistolFireHapticEffect`: plantilla XR de Unreal Engine (Epic Games).
- Pawn, GameMode, agarre y teletransporte: plantilla Virtual Reality / XRFramework de Unreal Engine (Epic Games).
- Base del proyecto y sala de minijuegos: Práctica 3 (elaboración propia).

### Elaboración propia

Materiales (`M_Brillo` y sus instancias, `M_Portal`), sistema de partículas `NS_Confeti` y todos los Blueprints de `Content/Practica4`.

No se han usado modelos 3D descargados de bibliotecas externas.

---

## Estructura del proyecto

```
Content/Practica4/
  Blueprints/
    BP_GestorTutorial     Lleva el paso actual, activa las casetas, celebra los aciertos y lanza las ayudas
    BPI_Caseta            Interfaz común: Activar, Desactivar, MostrarAyuda(Nivel)
    BPC_Resaltable        Componente de brillo reutilizable (activo, cerca de la mano, ayuda)
    BP_CasetaGlobos       Caseta 0 – detección de mirada con Line Trace
    BP_CasetaPelota       Caseta 1 – agarrar
    BP_CasetaCesta        Caseta 2 – soltar dentro de la cesta
    BP_CasetaLatas        Caseta 3 – lanzar
    BP_CasetaTeletransporte  Caseta 4 – teletransporte
    BP_CasetaCampana      Caseta 5 – golpe con el mazo (Timeline)
    BP_PelotaFeria        Pelota agarrable con lanzamiento y vuelta a su sitio
    BP_Mazo               Mazo agarrable
    BP_Portal             Portal a la sala de minijuegos
  Materiales/             M_Brillo, MI_*, M_Portal
  Sonidos/                S_*, ATT_Espacial
  Mapas/                  Mapa_Tutorial
  NS_Confeti
```
