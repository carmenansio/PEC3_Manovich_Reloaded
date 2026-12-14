# PEC3: Visionando el futuro con las gafas de Manovich 

### Cultura Digital · Grado en Multimedia (UOC) 


**Autora:** Carmen Ansio Ruiz


**Fecha:** diciembre de 2026

**Casos:** dotLottie · Godot

![Cultura Digital](https://miro.medium.com/max/1400/0*9PyyNvrO2PcD3KuU.png) 



## Planteamiento

A mediados de los 2000 era la época de Minijuegos.com y de Calico Electrónico, la serie animada en Flash que se estrenó en internet en 2004. Inspirada por todo aquello, dibujaba mis propios personajes en FreeHand y con el resto de programas de Macromedia, Flash incluido. En 2007 empecé el ciclo de Ilustración y allí, en una asignatura, aprendí Flash y ActionScript de verdad. En Flash, la animación y el código vivían en el mismo archivo. Movías un clip por la línea de tiempo y, en el fotograma siguiente, le decías con código qué hacer cuando alguien pulsaba encima. Flash desapareció. Esa mezcla, no.

Manovich escribió *El software toma el mando* en 2013. En esta PEC propongo dos casos para una segunda edición, mirados con sus gafas: **dotLottie**, la evolución del formato de animación Lottie en la que trabajé, y **Godot**, el motor de videojuegos libre que uso desde hace diez años para crear mis propios juegos.

Para Manovich, un híbrido es más que poner medios uno al lado del otro. En la multimedia, cada medio conserva su lenguaje. En un híbrido, los lenguajes «intercambian propiedades, crean nuevas estructuras e interaccionan a los niveles más profundos» (Manovich, 2013, cap. 3, «Comparación entre hibridez y multimedia»). Su gran ejemplo, After Effects, no toca el mundo físico. La mezcla ocurre dentro del software, entre lenguajes.

Mis dos casos van por ahí:

- **dotLottie mezcla los gráficos en movimiento, la lógica de interfaz y el sistema de diseño.**
- **Godot mezcla la herramienta con la obra.**

Mi tesis es esta:

> La animación ha dejado de ser una imagen que se mira. Ahora es software: datos que se cambian, lógica que reacciona y código que la dibuja en cualquier pantalla. dotLottie y Godot son dos híbridos de ese cambio. Y en los dos importa quién controla la herramienta.


## Re-descubriendo la hibridación: Caso 1 · dotLottie

### Del vídeo al `.json`

Manovich dedica buena parte del libro a After Effects, la «revolución invisible» de los gráficos en movimiento (Manovich, 2013, cap. 5, «After Effects y la revolución invisible»). **Lottie** recoge esa herencia. Traduce cualquier animación compleja de After Effects a un archivo `.json`, y una librería lo convierte en una animación *responsive* en SVG, en la web, en iOS o en Android (LottieFiles, s. f.-f).

Lottie, por sí solo, todavía no es un híbrido. Es la misma animación de After Effects llevada a otra pantalla, más cerca de la **remediación** que de la hibridación (Bolter y Grusin, 2000). Gea (2022) recoge las tres estrategias de la creatividad digital que describe Alberich (2018): apropiación, remediación e hibridación, el «copiar, transformar, combinar» de la cultura del remix. Lottie transforma. Combinar llega después. Lo que cambia es el material. Manovich lo resume en una fórmula: **medio = algoritmos + una estructura de datos** (Manovich, 2013, cap. 4, «¿Qué es un "medio"?»). La animación ya no es un vídeo. Es un texto que se lee.

Y un texto se puede reescribir.

### La animación que aprende a reaccionar

Trabajé dos años en LottieFiles, de 2023 a agosto de 2025, en el equipo de *dev tools*. Allí ampliamos Lottie a **dotLottie**, de forma programática y en la interfaz. El formato añade dos cosas que el vídeo nunca tuvo.

Las **state machines** dan estados a la animación: reposo, *hover*, pulsado, cargando. Pasa de uno a otro cuando ocurre algo, un clic, un gesto o un dato (LottieFiles, s. f.-e). Los **motion tokens** permiten cambiar colores y estilo con *theming*, sin volver a animar (LottieFiles, s. f.-d).

Un motion token es lo que Manovich llama un **parámetro**: un valor que cambia el resultado sin tocar el programa (Manovich, 2013, cap. 4, «Parámetros»). Y una state machine es lógica de interfaz metida dentro de la animación. Si la animación solo estuviera al lado de un botón, sería multimedia: cada medio en su sitio, con su lenguaje. En dotLottie el botón está dentro de la animación. Aquí está el híbrido. Para Manovich, en un híbrido los lenguajes de distintos medios «intercambian propiedades» y crean algo nuevo (Manovich, 2013, cap. 3, «Comparación entre hibridez y multimedia»). En dotLottie, los gráficos en movimiento toman la lógica de la interfaz y las variables de un sistema de diseño. El resultado ya no es ni un vídeo ni un componente.

![Animación dotLottie de una skater que salta y cambia de tema](assets/lottie-skater.gif)

[▶ Ver el vídeo en alta calidad](assets/lottie-skater.mp4)

*Una skater con un refresco (Codrops, 2026). Al hacer clic, salta, la tapa del vaso se mueve y hace un truco. Al cambiar de tema, los motion tokens le ponen otra *skin* sobre la marcha, sin que la animación se pare nunca.*

### Sin perder nada por el camino

En mayo de 2025 lo conté en Config, la conferencia de Figma: cómo animar desde Figma con LottieFiles y llevarlo a un proyecto con React y dotLottie ([vídeo de la charla](https://www.youtube.com/watch?v=AxLIfW9y5yw); Figma, 2025).

Los diseñadores querían hacer interacciones complejas y que se reprodujeran tal cual, sin perder nada por el camino. Los *developers*, no sudar sangre para implementarlas. Por eso LottieFiles, que empezó como un *marketplace* de animaciones, acabó creando **Lottie Creator**, para animar sin saber After Effects y sin su curva de aprendizaje (LottieFiles, s. f.-c). Es la **remezclabilidad profunda** de Manovich: ya no se remezclan solo contenidos, también «sus técnicas más básicas» (Manovich, 2013, cap. 5, «Una remezclabilidad profunda»).

Hoy usan el formato empresas como Duolingo, Uber, DisneyNOW, Walmart e Instacart (LottieFiles, s. f.-a). Flash ya mezclaba animación y código. La diferencia es dónde vive ahora.


## Re-descubriendo la hibridación: Caso 2 · Godot

### Godot dentro de Godot

Mis primeras game jams con Godot fueron hace unos diez años, cuando conocí a mi mejor amiga. Es ingeniera de videojuegos y le flipa Godot. Mis juegos están en [itch.io](https://carmenansio.itch.io/). Me flipan el pixel art, los sprites y la animación. A mí me va más el *front*, y un motor de videojuegos suele ser terreno del *backend*. Con Godot eso da igual. Es un motor que piensa en quien dibuja y anima, aunque programar no sea lo suyo.

Su interfaz es increíble. Te deja usar Godot dentro de Godot sin tocar código: trabajas los sprites, las animaciones y la escena desde el propio editor. En una game jam lo hago todo ahí. Solo salgo para el pixel art, que dibujo en Aseprite. Siempre me ha parecido una pasada cómo gestiona los *assets* animados y los sprites.

![Pixel art dibujado en Aseprite](assets/aseprite.png)

*Pixel art en Aseprite, antes de pasarlo a Godot.*

Lo que más me sorprendió vino después. La documentación de Godot tiene un apartado con un título que me explota la cabeza: «The Godot editor is a Godot game». El editor funciona sobre el propio motor y usa su mismo sistema de interfaz. Por eso puedes ejecutar el código de tu juego dentro del editor, o usarlo para ampliar el editor con tus propias herramientas (Godot Engine, s. f.-a).

La herramienta y la obra están hechas del mismo material. Con lo que haces un juego, puedes hacerte un editor.

Y hay quien lo ha hecho. **Pixelorama** es un editor de pixel art libre, para sprites, *tiles* y animaciones, programado con Godot (Orama Interactive, s. f.). Yo dibujo el pixel art en Aseprite y luego lo llevo a Godot. Con Pixelorama, la herramienta de dibujo y el motor del juego salen del mismo sitio.

Manovich recuerda que Alan Kay imaginaba el ordenador como un **metamedio** en el que los usuarios no solo usarían los medios, también inventarían otros nuevos con las mismas herramientas (Manovich, 2013, cap. 1, «El ordenador como metamedio»). Godot lo hace literal. La frontera entre el programa que crea y lo que se crea con él desaparece.

### Todo se puede animar

En Godot, una escena es un árbol de piezas: un sprite, un sonido, un cuerpo con física, un script. Hasta aquí sería multimedia, cada medio en su sitio. El cruce llega con la animación. El reproductor de animaciones puede animar cualquier propiedad de cualquier pieza, también las variables del código (Godot Engine, s. f.-b).

La línea de tiempo deja de ser cosa de dibujos. Con la misma herramienta con la que mueves un personaje, cambias la gravedad o el volumen de la música. Es lo que Manovich describe: las técnicas de distintos medios se han convertido en «elementos de software que pueden combinarse por vías que antes resultaban imposibles» (Manovich, 2013, cap. 3, «Comparación entre hibridez y multimedia»).

![El editor de Godot con un sprite y su animación](assets/godot.png)

*El editor de Godot durante una game jam.*

### Un motor que es de todos

Cuando acabo, Godot me deja exportar el juego a cualquier plataforma. Y es *open source*: el código está en GitHub y lo mejora una comunidad.

McMillan cuenta cómo era el software libre antes de GitHub. Un grupo de «cuidadores de confianza» decidía qué cambios entraban en el código, y muchas mejoras se perdían por el camino porque nadie las revisaba. Git y GitHub quitaron ese filtro: cualquiera puede hacer su propia versión de un proyecto, un *fork*, y proponer los cambios de vuelta a la comunidad (McMillan, 2012). Godot se hace así. No depende de que una empresa decida qué necesitan sus usuarios.

Gea (2022) llama a esto **co-creación**: comunidades de iguales que se organizan solas y crean productos abiertos que benefician a todos, como Linux o la Wikipedia. Si a Godot le falta algo, cualquiera puede añadirlo.


### Referencias y Bibliografía

* Manovich, Lev. (2013). **El Software toma el mando**. Barcelona: Editorial UOC. 


----

Licencia: Material Creative Commons desarrollado bajo licencia CC BY-SA 4.0. Imágenes CC BY [Tubik studio](https://blog.tubikstudio.com/how-to-create-original-flat-illustrations-designers-tips/)