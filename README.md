# La Feria del Primer Paso – Práctica 4 RV

**Autor:** César Oliva Torres

**Asignatura:** Desarrollo de Experiencias de Realidad Virtual – Grado en Diseño de Videojuegos (Universidad de Burgos)

**Versiones:** Unreal Engine 5.8 · Meta XR Plugin 1.207.0 · Meta XR Simulator v81 (portable, no incluido en el repositorio)

Tutorial de unos 4 minutos para superar el **efecto novedad** de la realidad virtual. El usuario recorre seis casetas de feria y en cada una aprende una sola acción nueva (mirar, agarrar, soltar, lanzar y teletransportarse) sin leer instrucciones. Al terminar, un portal le lleva a la experiencia principal: la sala de minijuegos de la Práctica 3.

---

## Cómo ejecutarlo

1. Clonar el repositorio y abrir `Practica4-FeriaVR.uproject`.
2. Para probar sin gafas: descargar el Meta XR Simulator v81, colocar su carpeta en la raíz del proyecto y ejecutar `LanzarConSimulador.bat`. Con las Quest: conectar por Meta Quest Link y abrir el `.uproject`.
3. El mapa por defecto es `Content/Practica4/Mapas/Mapa_Tutorial`. Pulsar **VR Preview**.
4. Si aparece el aviso *LIGHTING NEEDS TO BE REBUILT*, usar **Build → Build Lighting Only**. No afecta al funcionamiento.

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
| No encuentra el botón de agarre | Pulsa el gatillo o A/B y no pasa nada | A los 20 s el objeto brilla más y suena. A los 40 s aparece sobre el mando el icono del botón lateral |
| Suelta el objeto sin querer o se le cae | La pelota cae al suelo o sale del mostrador | A los 3 s vuelve sola a su sitio con un «pop». Nunca se pierde |
| Lanza mal y no le quedan pelotas | Falla los tiros a las latas | Las pelotas vuelven solas a la mesa. Si sigue fallando, se activa un lanzamiento asistido |
| No se da la vuelta | Un globo está a su espalda y no lo ve | Cada globo emite un sonido espacial. Una flecha en el suelo apunta al globo y, si hace falta, el globo se coloca delante |
| No sabe teletransportarse | Camina físicamente o no se mueve | A los 20 s el círculo destino late y suena. A los 40 s aparece el icono del joystick sobre el mando |
| Se aleja de la zona de juego | Sale del área de la caseta | Un anillo en el suelo marca la zona. Si sale, suena un aviso. Si se aleja demasiado, la pantalla funde a negro y vuelve al centro |
| Se marea | Malestar al moverse | Solo teletransporte, giro por pasos, fundidos suaves y ningún movimiento de cámara que no controle el usuario |
| No sabe qué hacer a continuación | Se queda parado | Solo hay una caseta activa cada vez: las demás están apagadas. Lo que se puede usar brilla |

---

## Fase 2 – Ficha de diseño

| Campo | Contenido |
| --- | --- |
| **Nombre** | La Feria del Primer Paso |
| **Concepto** | Un recorrido por casetas de feria. En cada una el usuario gana un premio haciendo una sola acción nueva de RV. Al terminar, la campana abre el portal a la experiencia principal |
| **Acciones y orden** | 1) Mirar (globos) → 2) Agarrar (pelota) → 3) Soltar y colocar (cesta) → 4) Lanzar (latas) → 5) Teletransporte (círculo de luz) → 6) Combinar: agarrar el mazo y golpear la campana |
| **Cómo se comunica sin texto** | *Affordances:* pelota del tamaño de la mano, mazo con mango alargado, cesta abierta hacia arriba. *Señales:* lo activo brilla y suena, y brilla más al acercar la mano. *Restricciones:* solo una caseta encendida a la vez. *Guía espacial:* flechas luminosas en el suelo y sonido espacial |
| **Feedback inmediato** | En cada acierto: sonido, vibración del mando, confeti y la bombilla del marcador se enciende. Al agarrar, una vibración corta |
| **Ayuda progresiva** | 20 s sin avanzar: el objeto activo brilla más y suena una llamada. 40 s: aparece sobre el mando el icono del botón que hay que usar, o una ayuda directa. Los objetos que se caen vuelven solos a su sitio |
| **Recompensa** | Confeti y fanfarria en cada caseta. Un marcador de 6 bombillas que se van encendiendo. Al final suena la campana y se abre el portal |
| **Duración estimada** | Unos 4 minutos: globos 30 s, pelota 30 s, cesta 30 s, latas 60 s, teletransporte 30 s, campana 45 s. Entre 3 y 5 minutos según el usuario |
| **Confort** | Solo teletransporte, giro por pasos, fundidos a negro, nada de texto a menos de 1,5 m, sin movimientos de cámara automáticos. Se puede jugar sentado |
| **Transición** | El portal aparece tras la campana. Al entrar, la pantalla funde a negro y se carga la sala de minijuegos de la Práctica 3 |

### Recorrido de las casetas

1. **Caseta 0 – Globos (mirar):** aparecen tres globos que suenan a su alrededor. Se explotan mirándolos durante medio segundo.
2. **Caseta 1 – La pelota (agarrar):** una única pelota que brilla sobre el mostrador.
3. **Caseta 2 – La cesta (soltar y colocar):** hay que dejar la pelota dentro de la cesta y soltarla.
4. **Caseta 3 – Latas (lanzar):** derribar al menos 3 latas de una pirámide de 6.
5. **Caseta 4 – El círculo de luz (teletransporte):** teletransportarse dentro de un círculo azul que late.
6. **Caseta 5 – La campana (combinar):** agarrar el mazo y golpear la base con fuerza para que suene la campana y se abra el portal.

### Boceto del espacio

<!-- Sustituir por la imagen del boceto: ![Boceto](Docs/boceto.png) -->

```
                 [PORTAL]
                    |
             (5) CAMPANA + mazo
                    ^
            círculo de luz (4)
                    ^
   (3) LATAS <- usuario -> (0) globos alrededor
   (1) mostrador con pelota   (2) cesta al lado

   Zona inicial: 2 x 2 m, anillo en el suelo
```

---

## Tabla de controles

| Acción | Meta Quest | Meta XR Simulator | Dónde se usa |
| --- | --- | --- | --- |
| Mirar alrededor | Mover la cabeza / girar el cuerpo | Ratón | Caseta 0 – Globos |
| Moverse físicamente | Caminar dentro del Guardian | W A S D | Zona inicial |
| Agarrar | Mantener el botón lateral (grip) | Mantener U | Casetas 1, 2, 3 y 5 |
| Soltar | Dejar de pulsar el grip | Soltar U | Caseta 2 – Cesta |
| Lanzar | Mover el brazo y soltar el grip en movimiento | Mantener U, avanzar con W y soltar U | Caseta 3 – Latas |
| Teletransporte | Joystick derecho hacia delante, apuntar y soltar | Y (joystick hacia delante) y soltar | Caseta 4 y portal |
| Girar por pasos | Joystick derecho a izquierda o derecha | G / J | Opcional |
| Golpear | Agarrar el mazo y golpear la base | Mantener U y moverse hacia la base | Caseta 5 – Campana |

---

## Feedback, ayudas y confort (fase 4)

- **Cada acierto:** sonido, vibración del mando (Play Haptic Effect) y confeti. La bombilla correspondiente del marcador se enciende.
- **Señal de proximidad:** el objeto activo brilla más cuando la mano se acerca a menos de 40 cm.
- **20 s sin avanzar:** el objeto activo brilla con fuerza y suena una llamada.
- **40 s sin avanzar:** aparece sobre el mando un icono del botón que hay que usar. En globos y latas se aplica una ayuda directa (el globo se coloca delante, el lanzamiento se asiste).
- **Objetos perdidos:** vuelven a su sitio a los 3 s.
- **Confort:** solo teletransporte, giro por pasos, fundidos a negro al entrar y salir, ningún texto cerca de los ojos y alturas de 0,9–1 m.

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
| Pelota | Masa / factor de lanzamiento | 0,4 kg / 1,2 |
| Lata | Masa | 0,2 kg |
| Mazo | Masa | 1,5 kg |
| Campana | Umbral / velocidad de referencia | 0,8 / 250 cm/s |
| Ayudas | Tiempo ayuda 1 / ayuda 2 | 20 s / 40 s |

---

## Créditos de modelos y sonidos

| Recurso | Autor | Fuente | Licencia |
| --- | --- | --- | --- |
| | | | |

- Texturas de iconos, materiales y Blueprints: elaboración propia.
- Base del proyecto: plantilla Virtual Reality de Unreal Engine (Epic Games) y proyecto propio de la Práctica 3.

---

## Estructura del proyecto

```
Content/Practica4/
  Blueprints/        Gestor, casetas, pelota, mazo, portal
  Materiales/        M_Brillo y sus instancias, M_Portal
  Sonidos/
  Hapticos/          HF_Acierto, HF_Agarre
  UI/                WBP_IconoBoton, iconos
  Mapas/             Mapa_Tutorial
  ModelosExternos/
```
