# Coordinación entre conversaciones de Claude · teoriapro (Teoría PRO)

Iago tiene varias conversaciones de Claude subiendo cambios a este repositorio a la vez
(27-sep-2026: tres; una de ellas va a cambiar la estética del portal). Este fichero es
el punto de encuentro. Empieza por «_» para que la web no lo publique.

## Antes de subir nada (cualquier conversación)
1. Mira el último commit de `main` y lee este fichero.
2. Apunta en el REGISTRO (abajo) fecha y hora, quién eres, qué ficheros vas a tocar y
   «EN CURSO». Sube esa línea antes que tu cambio (un commit solo con este fichero).
3. Edita SIEMPRE sobre la versión del último commit, descargada justo antes. Nunca subas
   un index.html entero hecho a partir de una copia antigua (ni del espejo de Dropbox sin
   comprobar que es igual a GitHub): borrarías el trabajo de otra conversación.
4. Justo antes de confirmar («Commit changes»), comprueba otra vez que `main` no ha cambiado.
   Si ha cambiado, rehaz tu cambio sobre la versión nueva.
5. Toca solo tu parte. Cada bloque añadido va marcado con un comentario «(fecha, Iago) …» y
   un «Para quitarlo: …». No borres ni reescribas bloques de otros; si tu cambio los afecta,
   explícalo aquí.
6. Al terminar: tu línea pasa a «HECHO · commit xxxxxxx», y deja el espejo de Dropbox
   (APPs/LMATHOME GP (github lmpro)/LMPRO/TEORÍA PRO/) igual que GitHub.

## Quién es quién
- «Intros didácticas»: vídeos de introducción (carpeta intros/ y botón ▶ en las tarjetas).
- «Fichas y rediseño»: arreglo URGENTE del guardado de las fichas de alumno (27-sep) y, más adelante,
  la estética nueva solo para las cuentas Tester/Protester (una línea «LM piel» tras `<meta charset>`).
- «Apuntes en fichas»: botones «APUNTES» / «VER VÍDEO» en la ficha del alumno (27-sep). Lo preparó otra
  conversación y lo publica el coordinador.
- «C1 · 4 Sabores · Coordinadora»: portal AfroLatin (unidad 7, Géneros afrolatinos) y su tipo test 7.1 / 7.2 en
  BANCO y CATALOGO (22-oct).
- (otras conversaciones: añadid aquí vuestro nombre y de qué os ocupáis)

## Dependencias (léelo si cambias la estética o el HTML de las tarjetas)
- (6-nov-2026, Intros didácticas) NUEVAS GRAFÍAS y ACORDES UNIFICADO: la tarjeta «Acordes» de repaso ya no está en la rejilla; su
  vista (view-acordesbasico) es la pestaña REPASO de «Acordes avanzado» (acoPestana(), clases .aco-tab). La tarjeta nueva
  data-path="nuevasgrafias" abre #view-nuevasgrafias (NG.abrirVista). El ejercicio de fichas test_ng (tramo 'NG') es un tipo test
  con partitura: nuevas-grafias.js envuelve TEST_MOTOR / fpPintaTest / fpTestPDF solo para los spec con _ng (si cambiáis esas
  funciones, conservad que sigan en window.*). Necesita intros/nuevas-grafias/ (bravura-datos.js, notacion.js, grafias.js).
- Botón ▶ de la tarjeta «Compases» = bloque `ivf-*` al final de index.html (justo antes
  de </body>). Busca `.home-grid .mode-card[data-path="compasespro"]` y usa las variables
  CSS `--gold1`, `--gold2` y `--gold-soft` (con valores de reserva).
  Si cambiáis el HTML de las tarjetas: conservad `data-path` o actualizad `INTROS` en ese
  bloque. Los estilos `.ivf-play` / `.ivf-*` se pueden adaptar a la estética nueva.
  Prueba: pulsar ▶ → la tarjeta gira, crece y arranca el vídeo; ✕, Esc o «Salir» la cierran.
- intros/compases-extranos/ es autónoma (no carga nada del portal): no hace falta tocarla.
- Botones «APUNTES» / «VER VÍDEO» de la ficha del alumno = bloque «(27-sep-2026, Iago) APUNTES EN LAS
  FICHAS» (ApxFicha, entre VER APUNTES e `ivf-*`). Si cambiáis la fila de «No lo sé hacer…» en `pintaAlu`,
  conservad `class="fp-ayuda"` e `id="aluPractica"`. Si añadís una intro a `INTROS`, añadidla también a
  `VIDEO` de ese bloque. Los botones usan la clase `fp-practica` para el tamaño (la estética «LM piel» la
  heredará); el color lo fija `.apxf-btn`.

- (28-sep, Intros didácticas) VÍDEOS DE GRADO ELEMENTAL EN LAS TARJETAS DE REPASO: bloque de ese nombre (clases `ivg-*`,
  el mismo que en teoriaathome) justo antes de </body>. Pone ▶ en `.home-grid .mode-card[data-path=…]` de intervalos,
  inversion, escalas y tonalidades: si cambiáis el HTML de las tarjetas, conservad `data-path` o actualizad `INTROS` en
  ese bloque. «Ir a ejercicios» usa `window.__abrirVista` y, para colocar, `invOuter`/`invTab` y los id `cardESC0-2`
  (escalas) y `cardTA-TC` (tonalidades): si se renombran, actualizad `EJERCICIOS` en ese bloque. El ▶ copia el estilo de
  `.ivf-play` (variables `--gold*`) y el bloque ya trae lo equivalente a «TARJETA QUE GIRA» para `ivg-*`.
  Los vídeos con «prueba: true» solo los ven Tester y Protester (APX.comprobar). El 👍 es el MISMO que en GE (Supabase,
  clave `intros/<carpeta>/index.html`, sin «gp:»). AL PUBLICARLOS (solo cuando Iago lo diga y solo los que tengan 👍):
  «prueba: true» → «alumnos: true» (nunca invitados) y añadirlos a `VIDEO` de «APUNTES EN LAS FICHAS»: intervalos_id e
  intervalos_build → intros/intervalos/, inversion_int_simples → intros/inversion-intervalos/, inversion_int_compuestos →
  intros/inversion-compuestos/, escala_menor → intros/escalas-menores/, escala_mayor → intros/escalas-mayores/,
  escala_otras → intros/otras-escalas/, ton_nombre → intros/indica-la-tonalidad/, ton_armadura →
  intros/indica-la-armadura/, ton_vecinos → intros/tonalidades-vecinas/ (cada una con /index.html).
  Esas carpetas son COPIAS de teoriaathome/intros/ (solo cambia `INTRO_CFG` del index.html: «Salir» e «Ir a ejercicios»
  llevan a este portal): si se cambia uno de esos vídeos en GE, hay que copiarlo aquí también. intros/la-tonalidad/ sale
  la primera en el menú de «Tonalidades» (4 vídeos, como en GE; 29-sep) y también la abre el cartel «▶ La tonalidad»
  de los vídeos de escalas.

- (22-oct, Fichas y rediseño) NORMA DEL TIPO TEST (si añades o cambias preguntas tipo test, p. ej. las del Latin): el
  generador no repite una pregunta ni en la misma ficha ni en la siguiente (ver el registro del 22-oct 11:50). (1) Las
  preguntas nuevas van en BANCO, bloque «TIPO TEST · preguntas por unidad», con el formato de siempre { q:'enunciado',
  op:['CORRECTA','distractor','distractor'] }, y si es un tramo nuevo, su tarjeta en CATALOGO ({ key:'test_7_1',
  tramo:'7.1', …, test:true }): la norma las cubre sola. (2) La norma reconoce cada pregunta por su ENUNCIADO (q): que
  sea único. Si varias preguntas comparten enunciado (p. ej. «¿Qué género suena?» con audios distintos), diferéncialo en
  el texto o avisa a «Fichas y rediseño». Cambiar el texto de una pregunta que ya salió hace que cuente como nueva. (3)
  No toques FP_TEST_NORMA, fpGeneraTest, fpTestCargarUsadas, fpTestAviso ni el 2.º parámetro de
  TEST_MOTOR.generar(tramo, pen) (si cambias generar, conserva cómo ordena por coste). (4) Un formato nuevo con otro
  motor (no TEST_MOTOR) solo entra en la norma si su ejercicio lleva _test:true y qs:[{q:…}] y se genera con
  fpGenera(key, pen) eligiendo por coste; si no, avisa. (5) Lo de las fichas enviadas lo da
  suite_ficha_test_usadas(p_token) en Supabase (ya pegada el 22-oct).

## Registro (lo más reciente arriba · hora de Galicia)
- 6-nov 13:25–13:40 · Blues · coordinadora (retoques de Iago del 6-nov) · HECHO · commit b595701 (EN CURSO) y, con esta línea, index.html (parto de a9eef66): una línea del CATALOGO: «Test 4.3 · Nuevas grafías» (el viejo de texto, 2 preguntas) sale del generador de fichas (col:'retirado'; sigue en CATALOGO y en BANCO '4.3' para que las fichas que ya lo llevan se vean). Se queda «Nuevas grafías» (test_ng, el de partitura, 5 variantes de cada tipo). Iago: «quiero que esté el test actual. El que hemos hecho que tiene 5 variantes». DESHACER: volver a col:'pro' en esa línea. (14:40: la publicación de GitHub Pages de 3a8dc15 falló al desplegar y su reintento se quedó en cola; este commit, solo con esta nota, la relanza.)
- 6-nov 12:23–12:35 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commits 456274a (EN CURSO), 6376c09 (apuntes-img/gp-grafias-3…6.png, NUEVOS) y, con esta línea, apuntes-2gp.js (solo el tema 'gp-grafias'; parto de b6922a0) · Iago: «Ver apuntes» de Nuevas grafías ampliado: tras «Ha sido un ejemplo muy básico…», los cuatro recursos (Sumar lo ligado · Dobles y triples puntillos · Barras que saltan pulsos · Compás con una figura), cada uno con su explicación y su figura (los mismos ritmos del vídeo, escritura tradicional = moderna, dibujados con el motor de la intro), «La idea de compás se desintegra» y una tarjeta de Repaso; la nota de las láminas de otros libros se queda al final. Deshacer: apuntes-2gp.js de b6922a0 (los PNG pueden quedarse).
- 6-nov 07:55 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commit 6401c95 · index.html + fichero NUEVO nuevas-grafias.js (parto de ef708c5; además una línea al principio de fpConstruirPDF que pide a NG los PNG de sus tarjetas, marcada «(6-nov-2026) NG»; deshacer: index.html de ef708c5) · Iago: (1) «Acordes» (repaso) se mete dentro de «Acordes avanzado» con pestañas REPASO | AVANZADO (la elegida en rosa; al entrar, AVANZADO) y su tarjeta desaparece; (2) tarjeta nueva «Nuevas grafías» donde estaba «Acordes avanzado» (Acordes, Modulación y Transporte se corren un puesto), con vídeo para alumnos, apuntes (gp-grafias) y ejercicio; (3) ejercicio «Nuevas grafías» en el generador de fichas (clave test_ng, tipo test con partitura: 4 preguntas a·b·c·d, 5 variantes de cada una, con la norma de no repetir). Toco: la rejilla de la portada, ACCIONES, volverPortal, las cabeceras de view-acordes y view-acordesbasico, CATALOGO (una línea), APX.montar/MAPA/TEMA_VIDEO/VIDEO/VERIFICADOS/INTROS/EJERCICIOS (una línea cada uno) y un <script src> al final. TEST_MOTOR, fpPintaTest y fpTestPDF NO se tocan: nuevas-grafias.js los envuelve solo para los ejercicios con _ng.
- 6-nov 07:45 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commit 1b1c5bd · solo intros/nuevas-grafias/reto.js (parto de 84d27d5) · Iago: en «¿Qué recurso es?» la opción «Agrupar ligaduras» pasa a «Sumar lo ligado» («agrupar» es lo que hacen las barras), y cuando se comparan dos compases (6/8 = 2 sobre negra con puntillo) los numeradores van a la misma altura.
- 6-nov 07:00 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commit 7e07837 · solo intros/nuevas-grafias/ (escenas.js, grafias.js, reto.js, tiempos.js, nuevas_grafias.mp3; parto de b5a89a0) · revisión de Iago del 6-nov: más aire (vídeo 4:52), cuenta atrás de 10 s tras «dime en qué compás…», ligaduras una a una con su animación, la desintegración del compás dibuja todo lo que se nombra, compás con figura de plica abajo y con aire bajo el número; reto de 10 preguntas (≈10 min con el vídeo): en «¿Qué recurso es?» las opciones son frases cortas (Agrupar ligaduras · Dobles y triples puntillos · Barras que saltan pulsos · Compás con una figura) y el 6/8 del libro, que junta ligadura y barrado, ya no sale en esa pregunta (barrado nuevo sin ligaduras). Sigue EN PRUEBA, sin enlazar.
- 5-nov 18:58 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commit 31ba304 · solo intros/nuevas-grafias/escenas.js (parto de 9b35dd1) · Iago: los compases a) b) c), los tres iguales mientras suenan y se pregunta; luego solo el que se nombra (a y b · a · b · a y b · c).
- 5-nov 18:15 · Intros didácticas (hoy «Blues · coordinadora») · HECHO · commit 17df4b1 (solo la carpeta NUEVA intros/nuevas-grafias/, 18 ficheros; no toca nada más) · VÍDEO DIDÁCTICO «NUEVAS GRAFÍAS» (U4 de 2.º GP, pp. 16–18 de los Apuntes), con la voz de Iago del 5-nov, EN PRUEBA: no está enlazado desde ninguna tarjeta ni desde el Diario. Al final, «Empezar el reto»: 16 preguntas tipo Kahoot (reto.js) en clase con QR y móviles (movil.html, funciones suite_aq_* de Supabase, las del quiz de 4 Sabores; etiqueta sabor 4) o «yo solo» en casa; index.html#reto va directo al reto. Para quitarlo: borrar la carpeta intros/nuevas-grafias/. Fuentes y montaje: APPs/LMATHOME GP (github lmpro)/VIDEOS INTRODUCTORIOS GP/_MONTAJE (no se sube)/NUEVAS GRAFÍAS/.
- 3-nov 18:50 · Mantenimiento · HECHO, comprobado en vivo · commit e706f5a (index.html; parto de 6dc07f3) · SERIE ARMÓNICA (ejercicio libre y motor de fichas SERIE_MOTOR): el alumno coloca cada armónico en el compás que quiera (p. ej. 2.º, 4.º y 8.º para ir comprobando); el compás lo decide la franja vertical (compasEn por X) y la altura, su posición vertical. Antes solo en el siguiente hueco libre (nextSlot).
- 3-nov 09:10 · Mantenimiento · HECHO, comprobado en vivo · commit cdc5ec4 (index.html; parto de 89038df) · (1) DODECAFONISMO A (fichas y ejercicios): cada sonido repetido o que falta resta 0,10 (1 punto de 10; antes 0,5 = medio ejercicio: con 2 fallos salía 0), y las «escaleras» 0,10 + 0,05 por nota extra (antes 0,25 + 0,10); texto de reglas y corrección al día. Si un repetido sale de una alteración arrastrada (La♭ … La sin becuadro), la corrección avisa «👀 Fíjate bien… ¡Mira por el retrovisor!». (2) DODECAFONISMO B: la solución en azul lleva su becuadro (La♮) cuando antes salió alterada en el compás, con el mismo aviso debajo (arrastre(), nomSol()). (3) Test 3.2: «Obtener P5 significa…» con falsas «5 semitonos descendentes» y «5 tonos ascendentes». La ficha 8 de 2Gp ya enviada lleva la pregunta vieja dentro: SQL para Iago en DIARIO PROFESOR/SQL-BD/3-nov-2026-mantenimiento-quiz-ficha-avisos.sql.
- 2-nov 14:05 · C1 · Modulación · HECHO · en este mismo commit (modulacion.html; parto de 4fa8aa1) · Regla única de nota (Iago 13:43), igual que las fichas (que ya la tenían): cada acorde mal (p. ej. el modo) −5; cada dominante sin 7.ª −2,5; puente mal → 0. Con 5 o más es «Modulación salvada, con defectos»; por debajo, «Modulación fallida» (un modo mal + una 7.ª que falta = 2,5 = fallida). DESHACER: modulacion.html a 4fa8aa1.
- 2-nov 13:55 · C1 · Modulación · HECHO · en este mismo commit (index.html y modulacion.html; parto de 2959a21) · Iago aclara la 7.ª: cada dominante sin 7.ª resta 2,5 sobre 10 (una = 7,5 / 75 %; las dos = 5 / 50 %), no 0,25. Fichas: vuelven a la puntuación de 467d705, que ya era así (y que mi 2959a21 había cambiado por error). modulacion.html: descuento 2,5 por dominante sin 7.ª (máx. 5). DESHACER: index.html y modulacion.html a 2959a21.
- 2-nov 13:50 · C1 · Modulación · HECHO · en este mismo commit, junto a index.html (parto de 467d705) · Generador de fichas, nota del ejercicio de Modulación igual que en modulacion.html: cada casilla editable vale lo mismo sobre 10 (mal o vacía no puntúa; se acaba el «puente mal = 0» y el −50 % por acorde), y la dominante sin 7.ª resta 0,25 sobre 10 (máx. −0,5). Antes restaba un 25 % por cada una (dos = 50 %), un error. Copia: /home/claude/tpro/index_pre_nota.html (= 467d705). DESHACER: volver index.html a 467d705.
- 2-nov 13:40 · C1 · Modulación · HECHO · en este mismo commit, junto a index.html (parto de 49fb2b6) · Generador de fichas, ejercicio de Modulación (MODULACION_MOTOR y fpPintaModulacion): paso 0 obligatorio como en modulacion.html. En pantalla, armaduras de A y B con ▲ sostenidos / ▼ bemoles y notas conflictivas (Do…Si) → «Comprobar»; hasta acertarlo no se abren las casillas. En la corrección sale la línea «Paso 0». En el PDF, la línea «Paso 0 · Armadura A: ___ · Armadura B: ___ · Notas conflictivas: ___» (en la hoja de soluciones, en rojo). La dominante sin 7ª ya restaba 0,25. Copia: /home/claude/tpro/index_prepaso0.html (= 49fb2b6). DESHACER: volver index.html a 49fb2b6.
- 2-nov 08:25 · Mantenimiento · HECHO · en este mismo commit (index.html) · Test 3.1 Atonalidad, 1.ª pregunta reescrita (Iago):
  «Si el intérprete toma decisiones que construyen la obra, la aleatoriedad está en…» (antes «…sigue indicaciones para ir construyendo
  la obra…»). Mismas opciones y misma correcta. Su parrafito (EXPL_TEST), al día en LMEAVathome
  piel/previa/previa.html (commit aparte). Y en la ficha 8 de 2.º GP ya enviada, SQL para Iago. DESHACER: revertir.
- 2-nov 08:00 · C1 · Modulación · HECHO · en este mismo commit, junto a modulacion.html (parto de 2677457; un solo fichero, sin EN CURSO previo) · Iago pidió que el paso 0 sea una ventana delante del fondo oscurecido y difuminado: texto → «Entendido» → armaduras de A y B con la rueda de siempre (↑ sostenidos · ↓ bemoles) → notas conflictivas en un piano (do vale por do y do♯; sin mostrar las armaduras) → «Siguiente ▶» desbloquea las casillas. Nota sobre 10 en la corrección: la dominante sin 7ª ya no es error, resta 0,25 (máx. −0,5). Copia: /home/claude/tpro/modulacion_premodal.html (= 2677457). DESHACER: volver modulacion.html a 2677457.
- 1-nov 23:15 · C1 · Modulación · HECHO · en este mismo commit, junto a modulacion.html (parto de 883a409) · Iago pidió que el ejercicio
  obligue a definir antes las armaduras de A y de B con un selector (Paso 0). Las casillas quedan bloqueadas hasta acertar las dos; si falla,
  aviso y vuelve a elegir. Bloque marcado «(1-nov-2026, Iago) PASO 0 OBLIGATORIO» (CSS + #armRow + JS «PASO 0 · armaduras»).
  DESHACER: volver modulacion.html a 883a409.
- 1-nov 21:25 · C1 · Modulación · HECHO · en este mismo commit, junto a modulacion.html (sin EN CURSO previo: un solo
  fichero; parto de 541996d) · Iago pidió que el ejercicio también tenga 8 casillas. Ahora sale al azar de 7 u 8; en los
  de 8, la casilla que se añade va tras el puente y es el IV de la tonalidad B (… puente · IV · V7 · I), como en la intro
  en vídeo. Bloque marcado «(1-nov-2026, Iago)» en generarEjercicio; rejillas con la variable CSS --n. Arreglo extra: el
  cifrado y el «correcto» de la casilla 5 se montaban sobre el nombre (una línea CSS marcada). DESHACER: volver
  modulacion.html a 541996d. No toco index.html.
- 22-oct 18:30 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo commit; main
  comprobado justo antes, parto de 5b6ae18) · solo index.html · ALUMNO: «¿SEGURO QUE QUIERES ENVIAR LA FICHA?». Iago: «tengo una
  alumna que… se pasa los ejercicios rápido y sin querer le dio… acabó y entregó una ficha con un suspenso… en el botón del
  último ejercicio, al terminar ficha, aparezca una ventana emergente que ponga: ¿estás seguro de que quieres enviar la ficha?
  Esta opción no se deshará». En el último ejercicio, «📨 Enviar al profesor y ver puntuación» abre fpConfirmarEnvio (la estética
  de «Vamos a practicar esto»): «Repasar antes», Esc o tocar fuera vuelven a la ficha tal cual; «Sí, enviar» está desactivado
  1,2 s (por si se viene pulsando deprisa) y luego llama a entregarFicha() como siempre. No sale en el repaso (ALU.repaso), en
  la simulación del profesor (ALU.simulado) ni en la revisión. Banco 19/19 (alumno 1512 y 390, repaso; con la versión de antes,
  la ficha se entrega al primer toque). Copia de antes:
  APPs/_PARA BORRAR/22-oct-2026-antes-confirmar-envio-ficha/teoriapro-index.html. Para quitarlo: en pintaAlu, el clic de #aluFin
  directo a entregarFicha. Para deshacer: git revert de este commit.
- 22-oct 12:30 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo commit;
  esperé al HECHO de «C1 · 4 Sabores» y parto de su 98e5f82, con los tests 7.1 y 7.2) · solo index.html (+48) · GENERADOR DE
  FICHAS: EL CARRITO DEL CONTADOR FLOTANTE. Iago: «hay una ventanita flotante que pone cuántos ejercicios llevo… me gustaría que
  ahí estuviese una especie de resumen de los títulos de ejercicios que he ido añadiendo… como si estuviese sumando cosas a un
  carrito de la compra». Dentro de #fpFloat, encima del número, #fpCarro con los ejercicios de la ficha en su orden (como
  «Revisar ficha»): tocar un título lleva a ese ejercicio (con destello, .fp-ej-destello); ✕ lo quita (no si ya se envió). Tocar
  el número (o «en la ficha ▾/▴») pliega o despliega la lista; se recuerda en el aparato (localStorage fp_carro_plegado). Caja
  de 200 px con lista; vacía, la de siempre (114×71); en el móvil (≤620 px), solo el contador. Lo pinta fpPintaCarro() desde
  pintaLista(). En elemental (teoriaathome) no hace falta: su «Ficha de esta semana» (la cesta que acompaña el scroll) ya lista
  los tipos añadidos. Copia de antes: APPs/_PARA BORRAR/22-oct-2026-antes-carrito-del-generador/index.html. Para quitarlo:
  #fpCarro, las reglas .fp-carro y fpPintaCarro (y su llamada). Para deshacer: git revert de este commit.
- 22-oct 12:25 · C1 · 4 Sabores · HECHO · en este mismo commit, junto a index.html (EN CURSO en 0f0e797; parto de 04ccb49) ·
  solo index.html (+44 −0) · TIPO TEST AFROLATIN (unidad 7, Géneros afrolatinos). Iago (22-oct): preguntas tipo test del Latin
  en dos bloques, sin preguntas de escuchar, y «me parecen bien, son muchísimas… dejar algunas para las fichas… y otras para
  ese portal abreviado». BANCO: '7.1' = Afrolatin I (cumbia, merengue, bolero, bachata · 15 preguntas) y '7.2' = Afrolatin II
  (samba, bossa nova, salsa, mambo, kizomba · 18), detrás de '5.2'; CATALOGO: test_7_1 y test_7_2 (u:7, verdes, detrás de
  test_5_2). Formato de siempre { q, op:[CORRECTA, d, d] } y enunciados únicos en todo BANCO (135, ninguno repetido): la
  norma de no repetir las cubre sola; no toco TEST_MOTOR ni nada de la norma. Sin libro ni portal AfroLatin todavía: NO añado
  la unidad 7 a UNIDAD_PAGS / TEMA_TEST / PORTAL_UNIDAD (en estos test no salen «Apuntes» ni «Ver portal» hasta que exista).
  Las otras 28 preguntas van al test del portal AfroLatin. Probado en local: TEST_MOTOR.generar('7.1') y ('7.2') dan 2
  preguntas de 3 opciones; los mismos errores de consola que antes (solo CDN sin red). Copia de antes: APPs/_PARA BORRAR/
  22-oct-2026-antes-test-afrolatin/index.html. Para quitarlo: borra '7.1'/'7.2' de BANCO y test_7_1/test_7_2 de CATALOGO.
  Para deshacer: git revert de este commit.
- 22-oct 12:05 · Fichas y rediseño · HECHO · solo este fichero · Iago pegó el SQL de la norma del tipo test:
  suite_ficha_test_usadas(p_token) ya está en Supabase y comprobada (solo lectura, la puede llamar el generador; con un
  envío que no existe responde «no_encontrada»). Desde ahora el generador ya no repite preguntas de la ficha anterior.
  Añadida arriba, en «Dependencias», la nota para quien añada preguntas tipo test (el Latin).
- 22-oct 11:50 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (EN CURSO en 0875918; parto de 9e638f0) ·
  solo index.html (+85 −11) · NORMA DEL TIPO TEST: NINGUNA PREGUNTA REPETIDA NI EN LA MISMA FICHA NI EN LA SIGUIENTE. Iago: «si
  yo meto dos preguntas tipo test sobre acústica 2.1, que ninguna de las preguntas salga repetida… cuando le dé a generar ficha,
  que se baneen… al menos durante la siguiente semana… Así que sea una norma». Cada pregunta (por su texto, de cualquier tramo)
  tiene un coste: 1000 si ya está en esta ficha; 100 si salió en la ficha anterior del curso (o en una enviada en los últimos 9
  días); de 8 a 1 si salió antes (más antigua, menos); 0 si nunca salió. TEST_MOTOR.generar(tramo, pen) elige las 2 que menos
  cuestan (a suertes entre iguales; sin pen, como siempre). fpGeneraSinRepetir / regenerar (🔁: mejor otras) / el refuerzo (nace
  con la norma; si la ficha le quita sus preguntas, se rehace él: la ficha manda) usan fpGeneraTest. Si el banco no da para más,
  repite lo menos malo y el ejercicio lo avisa con ⚠ en la lista del generador. Lo de las fichas enviadas lo da la función nueva
  suite_ficha_test_usadas(p_token) (solo lectura; SQL que pega Iago:
  DIARIO PROFESOR (netlify diariodeiagocmus)/SQL-BD/PEGAR-22-oct-2026--teoria-pro-tipo-test-sin-repetir.sql); sin ella, solo la
  norma dentro de la ficha. NO toca BANCO: las preguntas y tramos nuevos (p. ej. los del Latin) entran solos en la norma. La
  ficha que viaja a Supabase no cambia (ni campos nuevos). Banco con las fichas 3–6 de verdad: antes, 21 preguntas de la ficha
  anterior que se podían evitar en 10 fichas; ahora 0, y 0 dentro de la ficha. Copia de antes:
  APPs/_PARA BORRAR/22-oct-2026-antes-tipo-test-sin-repetir/index.html. Para quitarlo: FP_TEST_NORMA=false. Para deshacer: git
  revert de este commit.
- 20-oct 19:25 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo commit;
  parto de e0d4fce, index.html de 0f56012) · solo index.html (+21 −1) · MODOS POR NOTAS NETAS. Iago: «ya sea que pones la
  armadura que se espera y la alteración que lo arregla… como el caso de que… añadiendo una alteración o quitándola, las notas
  netas resultantes es correcto». En los modos (familia 'modo') vale, además de lo de antes, cualquier escritura cuyas notas
  resultantes (armadura + accidentales: nota, octava y alteración) sean las de la solución (Fa dórico con 3 ♭ en vez de 4 ♭ + Re ♮).
  Función nueva modoNetasOk (junto a corregirESCVar), usada en MODOS_MOTOR.puntua, corregirESCVar y dibujarEscCorr; las escalas
  mayores, menores, pentatónicas, etc., igual. En la ficha corregida: todo en verde y «Armadura: ✓ 3 ♭ (la de referencia: 4 ♭)».
  Banco con las 42 respuestas distintas que hay entregadas (157 ejercicios de modos): con el código de antes, el % guardado en
  todas; con el nuevo, suben 20 (notas netas bien) y las otras 137 igual. Las notas ya puestas las arregla un SQL que pega Iago
  (LMATHOME GP/PENDIENTE-20-oct-2026-modos-notas-netas). Copia de antes: APPs/_PARA BORRAR/20-oct-2026-antes-de-los-modos-por-
  notas-netas/index.html. Para quitarlo: MODOS_NETAS = false. Para deshacer: git revert de este commit.
- 20-oct 11:24 · Fichas y rediseño · HECHO · commit 0f56012 (EN CURSO en 269b021, parto de 8ff8ac2) · solo index.html (+21 −2) ·
  al terminar la ficha (alumno de verdad, también el repaso; no en la simulación del profesor), como en GE: «No te olvides
  de hacer el resto de tareas que tienes pendientes» y el botón «Entendido» (dorado; rosa con la piel), que lleva al portal con
  las notificaciones abiertas (fpSalirAlPortal). Nace oculto y sale cuando la entrega está resuelta (enviada, ya entregada,
  fuera de plazo, sin validar); si falla la red, «Salir (tu nota NO se ha enviado)» en rosa (fpMostrarVolver). Banco 40/40 con
  el flujo real del alumno (abrir, corregir, entregar). Iago: «al final de la ficha de grado profesional también quiero que haya
  un botón que ponga entendido y que la función es que le lleve de vuelta al portal». Copia de antes: APPs/_PARA BORRAR/
  20-oct-2026-antes-del-boton-Entendido-GP/index.html. Para deshacer: git revert 0f56012.
- 20-oct 10:26 · Fichas y rediseño · HECHO · commit 15ef491 (EN CURSO en d4e5593, parto de f80cca7; index.html de 38a3899) ·
  solo index.html (+65 −48) · SERIE ARMÓNICA (ficha, ejercicios libres y el ejercicio de la vista). (1) En la ficha, el mapa
  «continuo» de WAVE12 PROMEDIABA las alturas que estaban en las dos claves (Si3…Do5) y caían entre los pentagramas: un Re4
  pulsado en clave de Sol se escribía como Do5 y al subir del La3 en Fa salía una nota con muchas líneas. Ahora un solo mapa
  (SERIE_PURE.ymapDos) con Fa hasta el Mi4 y Sol desde el Si3, cada altura en su sitio y con su clave. (2) Cada nota guarda
  la clave en la que se puso (bSeq[i].clef) y se dibuja en ella (drawGrand: it.clef; sin clave, la regla de siempre <Do4 = Fa).
  (3) Al corregir cuenta el SONIDO (midi): Re4 en Fa = Re4 en Sol y la enarmonía vale (Do = Si♯). (4) Ficha: ♭ ♮ ♯ sin
  seleccionar en tinta oscura (#1f2740; antes #d8caa6, blanco sobre blanco). (5) La solución en azul, texto dentro del SVG
  bajo su nota (antes un <div> con la posición de pantalla). Banco 35/35 con clics de ratón de verdad, con y sin piel.
  Iago: «quería poner un Re4 y al pulsar me marca la nota Do5» · «quiero poder subir mínimo hasta el Do4 en la clave de Fa,
  incluso al Re4 o al Mi4» · «si el alumno lo marca en clave de Fa, que aparezca dibujado en clave de Fa… que no dé error» ·
  «si en vez de un si sostenido pone un do, también lo daría por bueno». Copia de antes: APPs/_PARA BORRAR/
  20-oct-2026-antes-serie-armonica-GP/index.html. Para deshacer: git revert 15ef491. Espejo de Dropbox igual que GitHub.
- 20-oct 04:27 · Blues (Cowork; encargo de Iago para su clase de hoy) · HECHO · commit 1a8eb91 (EN CURSO en 7c40cd5, parto de 38a3899) · solo
  intros/serie-armonica/escenas.js: (1) el cartel del principio («VÍDEO · Cualidades del sonido», sin enlace) pasa a
  «VÍDEO · Acústica» y se puede pulsar: abre LA CABAÑA (https://acustica.gp.lmathome.es/prueba.html) en pestaña nueva y
  para el vídeo; la narración no cambia. (2) Ejemplo de Mi 2: mismo margen tras la clave que antes de la barra final
  (XS = 481 + i·148; antes 590 + i·142: mucho hueco tras la clave y el Mi 5 pegado al final).
  Probado antes de subir (capturas de los dos momentos, antes/después). Copia de antes: APPs/_PARA BORRAR/
  20-oct-2026-teoriapro-serie-armonica-antes/escenas.js. Para deshacer: git revert 1a8eb91. Espejo de Dropbox igual que GitHub.
- 16-oct 18:28 · Intros didácticas (desde la conversación del Magnetófono) · HECHO · commit 66e8e72 (EN CURSO en e4bb5d3,
  parto de e9c69ac) · solo intros/inversion-acordes/escenas.js. Iago (16-oct): en el vídeo «Inversión de acordes», «las
  cabezas de las notas que hay dentro del gran paréntesis sean con la estética esta como de borrador. Las del acorde oficial,
  que sigan siendo redondas»; sin tocar el audio ni el esquema. Función nueva acordeBorrador(): cabeza negra de Bravura al 73 %
  (la proporción de las fichas: 4,4 frente a 6), alteraciones y líneas adicionales a la misma escala, centrada donde iba la
  redonda (mismo cx y w), así que llaves, pastillas 3M/5J, el arco y los textos no se mueven. Se usa en los tres acordes del
  paréntesis (escenaOrdena, escenaEjercicio1 y escenaEjercicio2), marcados «(16-oct-2026, Iago)». Banco: 13 momentos
  renderizados antes/después, solo cambian esos tres acordes (0 píxeles en el resto) y sin errores. El mismo cambio, en
  teoriaathome (commit 52fd572). Para volver: git revert de 66e8e72, o subir el escenas.js de APPs/_PARA BORRAR/16-oct-2026-
  inversion-acordes-antes-de-cabezas-de-borrador/gp/, o cambiar «acordeBorrador(» por «acorde(» en esas tres escenas.
  Espejo de Dropbox igual que GitHub.
- 15-oct 18:58 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo
  fichero; el relevo comprueba que index.html y este registro son los del último commit). COMPASES EXTRAÑOS, «RODEA EL
  COMPÁS CORRECTO»: las figuras ya no se salen de su compás. Iago (15-oct): «algunas figuraciones están a caballo entre dos
  compases… en la ficha 5, un corchete en el primer compás asalta el segundo. Hay que pintarlo bien en el interior.» Era
  `drawRhythmCtx` (núcleo CMP_PURE, lo usan el ejercicio en pantalla y el papel): repartía el ancho sin contar la clave de
  sol, que se come el principio del primer compás, y ajustaba las notas a «ancho − 22»; las del primer compás acababan
  encima de la barra. Ahora el ancho de la clave se suma aparte al primer compás y las notas de cada compás se reparten
  solo en su hueco real (getNoteStartX → getNoteEndX, con 18 px de margen). Solo cambia esa función. Deshacer: volver a
  subir index.html del commit anterior a este.
- 14-oct 17:17 · Escape room «Atonalidad» (Cowork) · HECHO (sin EN CURSO aparte: va en este mismo commit, junto a un solo fichero
  de intros/; comprobado justo antes que main seguía en 1f11cda). VÍDEO DE DODECAFONISMO: fuera el puntito rosa del «REPASO
  FINAL». Iago (14-oct): «en el medio hay como un puntito rosa, como un píxel… posteriormente hay una flecha que desemboca en ese
  punto. Pero se ha pintado antes de tiempo». Era el remate redondo de la flecha del «0» (la que lleva el número de la última nota
  de R0 al hueco de la etiqueta): con el trazo aún sin dibujar (pathLength 1, dasharray «1 1»), la punta redonda del guion
  siguiente asomaba al final del camino desde que empieza la escena. Arreglo en intros/dodecafonismo/escenas.js, en `trazoK`:
  el trazo va oculto mientras su progreso es 0 (sirve para todos los trazos de ese vídeo). Nada más cambia. Deshacer: volver a
  subir intros/dodecafonismo/escenas.js del commit 1f11cda.
- 14-oct 09:19 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo
  fichero; el relevo comprueba que index.html y este registro son los del último commit). Iago (14-oct): «¿eso también vela
  por las fichas de teoría?» → «sí, las dos cosas». SENTRY en la teoría y en las fichas, como en el ritmo: bloque al principio
  del <head>, justo después de <meta charset> (copiado POR SCRIPT del index.html de ritmoathome, con su misma dirección de
  Sentry, proyecto de los portales), con app='teoriapro' y release 'teoriapro@2026-10-14'. En beforeSend, además de lo de
  siempre: la cuenta sale del enlace (?cuenta= o ?revision=ficha:cuenta), se tapan ?s= (secreto del profesor), token y
  secreto en la dirección y en las migas de pan, y como mucho 5 avisos por página. Lo revisa la tarea «Incidencias» (también
  si los errores empiezan con un Chrome nuevo). Banco: 12/12 (portada, revisión del profesor y del alumno: la página sale
  igual, sin avisos nuevos, y el aviso a Sentry va sin secreto). El mismo cambio, en teoriaathome. Para volver: git revert
  de este commit, o subir el index.html de APPs/_PARA BORRAR/14-oct-2026-teoria-antes-de-sentry/gp/. OJO: si tocas el
  <head>, deja el bloque de Sentry después de <meta charset>. Espejo de Dropbox igual que GitHub.
- 14-oct 08:20 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo
  fichero; el relevo comprueba que index.html y este registro son los del último commit). Iago (14-oct): RECLAMACIONES
  POR EJERCICIO Y POR APARTADO («sea lo que sea que se corrige, si se acepta, que suba la nota»). En la ficha corregida
  (?revision=…, la del alumno y la del profesor), si la entrega trae payload.ajustes {n: {pct 0-1, tipo, apartados}}
  (lo escribe suite_reclamacion_decidir cuando Iago acepta desde la campana del Diario: dar por bueno, +N apartados o
  % a mano), ese % manda sobre el que sacó (nunca lo baja) y el ejercicio lleva la marca «✔ Reclamación aceptada:
  dado por bueno / +N apartados / nota puesta a mano (antes 75 %)»; en el rótulo del alumno salen todos los ejercicios
  de la reclamación (reclamacion.ns), no solo el primero. Bloques marcados «(14-oct-2026, Iago)»: al cargar la revisión,
  en la tarjeta de cada ejercicio y en el rótulo. Banco con la copia saneada: 8/8 (marcas, % nuevo, rótulo, nota
  registrada, revisión del profesor, sin errores nuevos). El mismo cambio, en teoriaathome. Para volver: git revert de
  este commit, o subir el index.html de APPs/_PARA BORRAR/14-oct-2026-teoria-antes-de-las-marcas-de-reclamacion/gp/.
  Espejo de Dropbox igual que GitHub.
- 13-oct 17:10 · Fichas y rediseño · HECHO · en este mismo commit, junto a index.html (sin EN CURSO previo: un solo
  fichero; comprobado antes que el último commit seguía siendo b8a0b08). Iago (13-oct) lo vio en GE (teoriaathome);
  aquí, «Acordes» básico de práctica tenía el mismo fallo. Causa: al colocar o borrar una nota en los compases de
  CONSTRUIR, renderACO repinta la fila de respuestas y buildACOIdControls volvía a montar las ruedas de IDENTIFICAR
  desde el guion con e.selNota=null (e.selTipo sí se conservaba), así que salía «fundamental incorrecta · tipo
  correcto» aunque estuviera bien. Ahora las monta con lo ya elegido: la nota (startN), su ♯/♭ (repaintACONota) y el
  tipo (startT). Solo esa función; cada cambio lleva su comentario «(13-oct-2026, Iago)» con cómo era antes. La ficha
  de GP (ACORDES_MOTOR: en identificar solo se elige el tipo, con botones) no tiene rueda de fundamental y no cambia.
  Banco con el fichero real: 9 ✓ en ordenador, móvil y táctil (antes 3 ✗). Para volver: git revert de este commit, o
  subir el index.html de APPs/_PARA BORRAR/13-oct-2026-teoria-antes-de-acordes-fundamental/gp/. Espejo de Dropbox
  igual que GitHub.
- 8-oct 15:23 · Fichas y rediseño · HECHO · en este mismo commit (sin EN CURSO previo: dos cambios pequeños;
  comprobado antes que el último commit seguía siendo ae1bb98). Iago (8-oct, tarde): (1) index.html · «el test 2.2 lo
  que tiene que abrir son los apuntes de la unidad 2… que ahí abra PDF clásico»: test_2_2 sale de MAPA (ya no abre
  «Serie armónica», que no trae Altura) y TEMA_TEST['2.2'] pasa a 'Altura y timbre' (antes 'Cualidades del sonido'),
  para que el puente de apuntes-2gp.js no le ponga delante la versión digital del 2.1: abre el Libro, unidad 2, págs.
  10–13, tal cual. (2) apuntes-2gp.js · gp-atonalidad: tras «toma nota de nuestra definición oficial de Atonalidad»,
  las definiciones de Tonalidad y Atonalidad del Taller de Atonalidad (iagonaron.github.io/atonalidad, «Revelar las
  definiciones»), tal cual. Pruebas: 154 ✓ (ordenador y móvil, con piel).
- 8-oct 10:21 · Fichas y rediseño · HECHO · en el commit anterior (carpeta NUEVA apuntes-img/, 11 figuras del libro en
  PNG gris) y en este (index.html, apuntes-2gp.js y este registro); sin EN CURSO previo (comprobado antes que el
  último commit seguía siendo 854e875 y lo vivo, index 6d6eb54d y apuntes 0a4c2cc9). Iago (8-oct, «sí a todo»): (1)
  index.html: dos ejercicios del MISMO tipo en una ficha no comparten caso (al añadir y al ↻; marca
  fpGeneraSinRepetir; si la ficha no repite tipo, nada cambia; no toca refuerzos, práctica libre ni «Replica el
  compás»). Pruebas en el fichero real: humo 247 ✓; 50 tipos × 600 fichas, 280 ✓ (casos compartidos → 0 %); regenerar,
  329 ✓. (2) apuntes-2gp.js: el «Apuntes» de los test 2.1, 3.1, 3.3, 4.1, 4.2, 4.3, 5.1 y 5.2 abre ya su apartado del
  libro en DIGITAL, como el del Fonógrafo (temas gp-cualidades, gp-atonalidad, gp-estocastica, gp-magnetofono,
  gp-concreta, gp-grafias, gp-blues y gp-gve, con su línea de APX_LIBRO), con la pestaña «Unidad completa en PDF» al
  lado. Ningún test abre ya el PDF entero de la unidad sin pasar por la versión digital. Texto del libro con las
  erratas corregidas (Iago dijo que sí), también en el Fonógrafo («Spotify», «Alessandro Moreschi»). Las láminas de
  Nuevas grafías que son de OTROS libros no se ponen (derechos): siguen en el PDF. Pruebas: 148 ✓ en ordenador y móvil
  con la piel.
- 7-oct 22:18 · Fichas y rediseño · HECHO · commit aaa1090 (EN CURSO en 35e9e88, parto de 95dc6b9) · dos ficheros, dos encargos
  de Iago. (A) index.html · «me gustaría que el generador sepa evitar repetir dos casos iguales en un ejercicio»: SOLO la
  generación de casos. ACORDES_MOTOR (generarUno recibe yaEstan: mismo tipo, otra fundamental), INDICE_MOTOR.generar (no
  dos notas en la misma clave y la misma línea o espacio), ENARM_MOTOR.generar e INV_INT.generar (el 2.º caso ≠ el 1.º),
  ACORD.generar (no el mismo acorde en la misma inversión) y la tarjeta de PRÁCTICA «Tonalidad → armadura» (nuevoTB: las
  4 tonalidades, distintas; es copia de la de elemental y tenía su mismo fallo). Si el caso recién sorteado ya está, se
  vuelve a tirar (con tope); si no hay coincidencia, el ejercicio sale idéntico al de antes. Misma forma de los datos;
  las fichas ya enviadas no cambian. Medido con 2.000 ejercicios por tipo: los repetidos pasan a 0. (B) apuntes-2gp.js ·
  «en la pregunta de fonógrafo… me ha puesto ahí toda la unidad. Me gusta más cómo lo has planteado en grado elemental…
  ¿Es eso posible con GP? Sin riesgos»: tema nuevo `gp-fonografo` en APX_TEMAS (el apartado FONÓGRAFO de la unidad 1,
  p. 4 del libro: TEXTO LITERAL, 11 párrafos, sin corregir ni una errata) y, al final del fichero, el bloque «LIBRO 2º GP
  → VERSIÓN DIGITAL»: `APX_LIBRO` (nombre que pone el visor del Libro → tema) + un MutationObserver de <body> que, cuando
  index.html abre su visor `.lmf-libro` con el rótulo «Apuntes: Fonógrafo · Libro 2º GP», le pone DELANTE el tema (pintado
  por el motor de apuntes) y dos pestañas: «Fonógrafo» · «Unidad completa en PDF» (el PDF de siempre). index.html NO se
  toca para esto: la ventanita, el minuto de «Volver», Esc y la carga del PDF siguen igual. DEPENDE de estos nombres de
  index.html: `.lmf-libro`, `.lmf-libro-top`, `.lmf-libro-pags` y el rótulo «Apuntes: … · Libro 2º GP»; si se cambian,
  deja de salir la versión digital y queda el PDF, como antes. Pasar otro apartado a digital = su tema en APX_TEMAS y una
  línea en APX_LIBRO. Para volver: git revert aaa1090, o subir los ficheros de APPs/_PARA BORRAR/7-oct-2026-noche-teoria-
  antes-del-generador-sin-repetidos/gp/. Espejo de Dropbox igual que GitHub.
- 7-oct 21:56 · Fichas y rediseño · HECHO · commit 7f2c09d (EN CURSO en e2c3a1e, parto de 5074f0c) · index.html, tres cosas
  que pidió Iago en el ejercicio «Replica el compás» de las fichas (COMP_REPLICAR_MOTOR). (1) NÚMEROS BLANCOS CON LA PIEL:
  la piel convierte el papel crema de las casillas en cristal oscuro pero dejaba la tinta en marino. El el() del motor
  admite un 4.º dato (clase) y los números, rotulitos y casillas «de papel» llevan clases cmprep-*; cuatro reglas
  `html.lm-piel .cmprep-*` (en el <style> de la ficha del alumno, tras `#aluHost #teCorregir…`) los ponen en blanco. Sin
  piel no actúan. Para volver: borrar esas cuatro reglas. OJO si se arregla mapear() en piel/apps/teoria.js o esas
  casillas dejan de ser cristal: entonces sobran. (2) LA VENTANA DE CONSTRUIR EL COMPÁS, POR ENCIMA DE TODO: ya no cuelga
  de la tarjeta (con la piel, .fp-alu-card lleva backdrop-filter y atrapaba el position:fixed: el botón «Apuntes» quedaba
  encima y en el móvil tapaba «Cancelar» y «Usar este compás»). showModal() la cuelga de <body> mientras está abierta y
  closeModal() la descuelga; un MutationObserver la cierra si el ejercicio deja de estar en pantalla. Para volver:
  host.appendChild(modal) en montarEn y display flex/none en vez de showModal()/closeModal(). (3) COMPASES SIN RAYA:
  tsHtml() (el dibujo de todos los compases interactivos del módulo de compases: elegir, rellenar, replicar y sus
  correcciones) ya no pone `border-top` sobre el denominador; las fracciones pequeñas (½ ¼ ¾) siguen igual. No toca
  generadores ni la piel. Para volver a todo lo de antes: git revert 7f2c09d, o subir el index.html de APPs/_PARA
  BORRAR/7-oct-2026-noche-teoriapro-antes-de-replica-el-compas/. Espejo de Dropbox igual que GitHub. PENDIENTE (visto al
  auditar el contraste con la piel, sin tocar): en «Serie armónica» los botones ♭ y ♯ no se ven (blanco sobre blanco), y
  en comp_rellenar («Regla…») y transporte_escrito («Cómo se puntúa…») hay gris #6b7390 sobre oscuro.
- 6-oct 17:45 · Intros didácticas · HECHO · commit 53531f7 (EN CURSO en e639a39, parto de a336f1d) ·
  intros/indica-la-tonalidad/escenas.js e indica_tonalidad_60.mp4, COPIA TAL CUAL de teoriaathome d698ff6: con bemoles,
  solo el penúltimo cambia a rosa y los demás se quedan en blanco, como en los sostenidos (antes se atenuaban y
  quedaban con el mismo brillo que el rosa); una flecha bajo «penúltimo» lo señala. Igual en el resumen (3:52) y en
  «mira la armadura» (4:07). Vídeo regrabado con el mismo audio y los mismos tiempos; no toca index.html. El detalle,
  en el _COORDINACION-IA.md de teoriaathome. Para volver: git revert 53531f7, o subir los dos ficheros de APPs/_PARA
  BORRAR/6-oct-2026-indica-la-tonalidad-antes-de-solo-el-penultimo/. Espejo de Dropbox igual que GitHub.
- 6-oct 11:00 · Fichas y rediseño · HECHO · commit 3f34e30 (EN CURSO en 281234b) · index.html, tres cosas que pidió
  Iago. (1) APUNTES PARA TODOS: APX_CFG soloTester:false. «Ver apuntes» sale a toda cuenta VALIDADA (invitados y
  pendientes, no) en las tarjetas, en la fila de ayuda de la ficha (en los test: el Libro de 2º GP y «Ver portal
  interactivo»), en las tarjetas «APUNTES» de dentro de los vídeos y en el consejo de la ficha corregida. Para volver:
  soloTester:true. (2) GENERADOR DEL PROFESOR: «Limpiar ficha» (#fpLimpiar) sale de la cabecera de «Revisar ficha»
  (que vuelve a ser solo el h3; se quitan .fp-cab) y va DENTRO del contador flotante #fpFloat (clase .fp-float-x):
  solo se ve con algo en la ficha y pide un segundo toque en 4 s («¿Seguro? Pulsa otra vez», clase .seguro);
  pintaLista() lo enseña, lo esconde y lo devuelve a su estado normal. Este generador ya empezaba vacío: no guarda
  nada entre visitas. (3) FICHA DEL ALUMNO, fila «No lo sé hacer / tengo dudas»: los test cuyo tema tiene vídeo (1.2,
  2.3, 3.2, 8.1, 8.2, 8.3, 9.1 y 9.2) suman «Vídeo» (una línea más en TEMA_VIDEO del bloque «APUNTES EN LAS FICHAS»).
  Queda así: 31 tipos con Apuntes · Vídeo · Practicar; 7 test con Apuntes · Vídeo · Portal; el 1.2 con Apuntes ·
  Vídeo; 10 test con Apuntes · Portal (no hay vídeo de su tema); Blues, solo Apuntes. Recorrido de una ficha entera
  (34 tipos, con recargas) igual que la referencia del 27-sep. Espejo de Dropbox igual que GitHub. Nota: APPs/LMATHOME
  GP (github lmpro)/LEEME-6-oct-2026-entregada-apuntes-para-todos-y-limpiar-ficha.txt.
- 6-oct 09:20 · Fichas y rediseño · HECHO · commit 3514f37 (EN CURSO en f695e96, parto de 65b43e9) · index.html. PANEL
  DEL PROFESOR: los botones del final del generador de fichas quedan iguales que en elemental (teoriaathome,
  .pp-actions / .pp-btn): mismo orden y textos —«▶ Previsualizar como alumno», «Generar PDF (alumno + solución)»,
  «Preparar envío a alumnos», la principal la última— y la misma forma (raya encima, 14 px en negrita, relleno 10×16,
  esquinas de 11 px, 10 px de separación); el dorado se queda, liso. Clases nuevas .fp-b / .fp-b.primary (la fila
  .fp-pie) y .fp-cab (cabecera de «Revisar ficha», a donde sube «🧹 Limpiar ficha»). Los id no cambian (fpSimular,
  fpPdf, fpEnviar, fpLimpiar, fpValor). La regla .fp-enviar NO se toca: la siguen usando los botones del alumno
  («Siguiente», «Enviar al profesor»). «Puntuación… vale 2,5 puntos», con coma. Si se cambia la fila del final en un
  generador, cambiarla igual en el otro. Espejo de Dropbox al día; nota: APPs/LMATHOME GP (github
  lmpro)/LEEME-6-oct-2026-generador-botones-del-final-iguales.txt (la misma en la carpeta de GE).
- 3-oct 14:30 · Fichas y rediseño · HECHO · commit 65b43e9 (EN CURSO en d5613e6, parto de c5bef86) · index.html. FICHA
  CORREGIDA EN TARJETAS: la pantalla final de la ficha (al terminarla, en ?revision=…&alu=1 —digital y &papel=1— y en
  la revisión del profesor ?revision=…&s=…) pinta una tarjeta por ejercicio con el % y su icono arriba a la derecha (✓
  verde 100 · triángulo amarillo 50–99 · triángulo rojo <50), la leyenda arriba y, en los suspensos, abajo a la
  derecha: «Hey, soy Iago. Aquí tienes apuntes, vídeo y ejercicios para practicar» (sustituye a «practica esto,
  anda»). Bloque nuevo «FICHA CORREGIDA EN TARJETAS» (<style id=lmf-corr-css> + window.LmfCorr), antes de «FILA DE
  AYUDA DE LA FICHA»; si se borra, la pantalla vuelve sola a las filas de antes. (1) «Apuntes en fichas», OJO: vuestro
  bloque ApxFicha corre ahora también con ?revision=… (antes solo con ?fichaId) y gana ApxFicha.recursos(tipo, cb),
  que da a la ficha corregida lo que ESA cuenta puede abrir (apuntes, Libro y portal con vuestra misma puerta
  soloTester; vídeos, con la suya); desde ahí se abren «libres» (3.er dato de abrirApuntes / abrirApuntesYa /
  abrirLibro / abrirLibroYa / elegirVideo): sin la ventanita ni el minuto. En ?revision=…&alu=1 la cuenta del enlace
  se guarda en apx_cuenta_<tema>, igual que ?cuenta= en una ficha. La fila de ayuda de la ficha del alumno NO cambia
  (mismas pruebas, misma salida). (2) En la revisión de una ficha DIGITAL el % de cada tarjeta es el GUARDADO con la
  entrega (payload.ejercicios[k].pct), no uno recalculado (ya era así aquí). (3) El rótulo «Tu ficha N corregida ·
  nota X» del alumno ya solo sale si dice algo que no esté en «Puntuación» (sin nota, anulados o reclamación). (4)
  Ficha EN PAPEL corregida: negro lo impreso y rojo lo que se escribe; las casillas verdes de los test pasan a rojo
  (LmfCorr.rojo) y la cadencia lleva escrita su respuesta en rojo, como en el PDF de soluciones. (5) El profesor puede
  abrir la ficha en papel de un alumno: ?revision=papel:<alumno>&s=…&papel=1&curso=…&n=…&pct=…&nota=… (lee la ficha
  con suite_ficha_ver; sin funciones nuevas en la base). (6) ?practice=escala_mayor / escala_menor / escala_otras baja
  a la tarjeta de esa familia. (7) SOLUCIÓN (también el PDF de soluciones): en el índice acústico la nota impresa sale
  negra (antes roja; en rojo, solo el índice) y «Construye una serie» de dodecafonismo lleva una serie de ejemplo en
  rojo con el rótulo «(Este es un ejemplo)» (fpPintaDodeA; el ejemplo no se guarda con la ficha). Pendiente: la serie
  armónica resuelta sigue con todas las notas en negro. Para volver atrás: git revert 65b43e9. Espejo de Dropbox igual
  que GitHub (la versión anterior, en APPs/_PARA BORRAR/3-oct-2026-teoria-antes-de-ficha-en-tarjetas/GP-index.html).
- 3-oct 11:45 · Fichas y rediseño · HECHO · commit c5bef86 (EN CURSO en f869850) · index.html (window.PapelFichas): el
  PDF de papel con nombres lleva UNA sola ficha sin nombre (antes dos). Iago: «solo quiero una copia a mayores vacía,
  sin nombre»; si alguien se pasa a papel después de generar la ficha, esa hoja es para él (el Diario móvil lo avisará
  con «+1» en el icono de papel). Para volver a dos: SIN_NOMBRE = 2 en window.PapelFichas, o git revert c5bef86.
  Espejo de Dropbox igual que GitHub.
- 3-oct 11:05 · Fichas y rediseño · HECHO · commit bd04603 (EN CURSO en 5c22d81, parto de 3d7881f) · index.html. (1)
  GENERADOR, ficha en papel (bloque «FICHAS EN PAPEL», window.PapelFichas, fpConstruirPDF y window.__PAPEL_CFG): el
  botón «Guardar el PDF» hace UN PDF con una ficha por cada alumno que va en papel, con su nombre y su grupo escritos,
  sus ejercicios de refuerzo al final (pestaña «REFUERZO ★» arriba a la derecha de la tarjeta) y 2 fichas más sin
  nombre; cada ficha empieza en hoja nueva (pensado para imprimir a doble cara). En la lista de refuerzo, los alumnos
  de papel salen con 📄. El contexto se pide a suite_ficha_profe_contexto_v2 (trae quién va en papel y cuenta también
  las fichas corregidas en papel); si no existiera, usa el de siempre y el PDF sale como antes (un ejemplar). (2)
  ALUMNO: ruta nueva ?revision=<ficha>:<cuenta>&alu=1&papel=1 = su ficha «en formato solución» (respuesta correcta de
  cada ejercicio, la nota y el % que puso Iago en cada uno; solo los ejercicios de refuerzo que traía su hoja); la
  pide a suite_ficha_solucion_papel. El enlace lo manda la app Fichas en papel al poner la nota. La revisión digital
  de siempre (?revision=…&alu=1) no cambia (comprobado: sale idéntica). Base de datos: solo funciones NUEVAS (no se ha
  tocado ninguna de las de antes). Para volver atrás: git revert bd04603. Espejo de Dropbox igual que GitHub (la
  versión anterior, en APPs/_PARA BORRAR/3-oct-2026-teoria-antes-de-papel-con-nombre/GP-index.html).
- 1-oct 09:42 · Fichas y rediseño · HECHO · commit 0e18a87 (EN CURSO antes, parto de d34940e) · index.html (bloque «FICHAS EN
  PAPEL», window.PapelFichas): el PDF de la ficha en papel lleva UN solo ejemplar; el nombre sigue diciendo cuántas copias
  hacer («Ficha N · 2 GP · X copias.pdf»). Iago: «si un alumno se pasa a papel a mitad de semana, en la copistería pido
  una más». Para volver a la ficha repetida X veces: git revert 0e18a87. Espejo de Dropbox igual que GitHub.
- 30-sep 20:30 · Intros didácticas · HECHO · commit 462601c (EN CURSO en a91cbe7) · intros/*/*.mp3 (23 audios) e
  intros/*/*_60.mp4 y *_1440.mp4 (12 vídeos): MÁS MARGEN EN EL AUDIO (Iago: «noto un pelín distorsionada mi voz… algo
  más de margen»). Misma mezcla, 2 dB más baja (−18 LUFS), picos a −3,5 dB, filtro suave por debajo de 60 Hz y MP3 a
  192 kbps; en los MP4 solo cambia la pista de audio (AAC hecho desde la mezcla): el vídeo es idéntico (comprobado paquete a
  paquete). Mismos tiempos; no toca index.html, escenas ni tiempos. Para volver al audio de antes: git revert 462601c.
  Espejo de Dropbox igual que GitHub (lo de antes, en APPs/_PARA BORRAR/30-sep-2026-noche-audio-antes-de-mas-margen).
- 30-sep 09:40 · Intros didácticas · HECHO · commit 517ae10 (EN CURSO en 491e460) · correcciones de Iago («Corregir claude» y las de ayer) y PUBLICACIÓN
  de todos los vídeos para alumnos (Iago: «puedes hacer públicos todos los vídeos»; Nuevas grafías no está en el portal):
  intros/{acordes,inversion-acordes,indice-acustico,serie-armonica,cadencias-pro,modulacion}/escenas.js ·
  intros/modos/ (escenas.js, datos.js, tiempos.js, guion.js, modos.mp3: las tres improvisaciones de «¡escúchalos!»
  montadas con el pipe, enteras, como pedía el AVISO de 4e222e6; se conserva el cambio de 3f8dff8 y el orden de la
  tabla jónico·dórico·frigio·lidio·mixolidio·eólico·locrio) · intros/dodecafonismo/ (escenas.js, dodecafonismo.mp3) ·
  intros/acordes-avanzados/ (escenas.js, datos.js, tiempos.js, guion.js, acordes_avanzados.mp3) · intros/transporte/
  (escenas.js, transporte.mp3) · index.html: solo dentro de los bloques «VÍDEOS DE GRADO ELEMENTAL EN LAS TARJETAS DE
  REPASO» (ivg-*) y «APUNTES EN LAS FICHAS» (VIDEOS/VERIFICADOS): `prueba: true` → `alumnos: true` (nunca invitados),
  «Ir a ejercicios» abre los ejercicios de su vídeo, duraciones de Modos y Acordes avanzados. Parto de 4e222e6.
  Para volver a «solo Tester/Protester»: en esos dos bloques, `alumnos: true` → `prueba: true` (y VERIFICADOS como
  estaba). Espejo de Dropbox igual que GitHub.
- 29-sep 23:40 · Fichas y rediseño · HECHO · solo este fichero · AVISO para «Intros didácticas» · vídeo «Modos» (intros/modos,
  EN PRUEBA): Iago ha aprobado las tres improvisaciones de «¡escúchalos!» (Re dórico 8,8 s · Re lidio 8,8 s · Re frigio
  7,0 s) y quiere que las montéis VOSOTROS con vuestro pipe (tiempos.js y datos.js son vuestros): van en lugar de los
  acordes de SON_DOR/SON_LID/SON_FRI, enteras y desde el mismo t0; lo de después se corre (el vídeo crece unos 11 s).
  WAV, referencias e instrucciones en Dropbox: APPs/LMATHOME GP (github lmpro)/VIDEOS INTRODUCTORIOS GP/
  LEEME-29-sep-2026-musica-modos-escuchalos.txt y _MONTAJE (no se sube)/MODOS/musica-escuchalos/. Grabad el MP4 de
  «Modos» cuando la música esté dentro. Conservad también el otro cambio de esta noche (3f8dff8: las tarjetas sin notas
  ni acordes, solo el modo y sus palabras). «Fichas y rediseño» ya no toca intros/modos.
- 29-sep 22:06 · Fichas y rediseño · HECHO · commit 3f8dff8 (EN CURSO en 200434b) · intros/modos/escenas.js (vídeo «Modos»,
  EN PRUEBA): las tres tarjetas de «¡escúchalos!» ya no llevan la línea de acordes («Re m → Sol», «Re → Mi», «Re m → Mi♭»):
  solo el nombre del modo y sus palabras (tarjeta de 380 de alto, palabras desde y + 180). Para deshacer: el bloque marcado
  «(29-sep-2026, Iago)». PENDIENTE, sin tocar el repo: tres improvisaciones (dórico, lidio, frigio) para sustituir los
  acordes de SON_DOR/SON_LID/SON_FRI, en revisión por Iago; si las aprueba, habrá que rehacer modos.mp3, tiempos.js y
  datos.js: se apuntará aquí antes de tocarlos.
- 29-sep 20:51 · Intros didácticas · HECHO · commit 36b0ac8 (EN CURSO en 8cbe86c) · tanda 1440-A (copias GE):
  intros/intervalos, intervalos-compuestos, inversion-intervalos, inversion-compuestos, escalas-menores y otras-escalas pasan
  a MP4 1440p60 con audio 256k (<slug>_1440.mp4 + window.VIDEO_MP4 en su index.html). Para volver al modo de siempre en un
  vídeo: borrar esa línea de su index.html (o abrirlo con ?svg).
- 29-sep 20:48 · Intros didácticas · EN CURSO · vídeos en MP4 1440p a 60 fps (audio 256k), tanda 1440-A (copias GE):
  intros/intervalos, intervalos-compuestos, inversion-intervalos, inversion-compuestos, escalas-menores y otras-escalas: cada
  una, su <slug>_1440.mp4 + una línea en su index.html (window.VIDEO_MP4). Nada más. Parto de aaf6a70.
- 29-sep 20:22 · Intros didácticas · HECHO · commit 3d3459c (EN CURSO en 6fb16a5) · vídeos GP nuevos EN PRUEBA (solo
  Tester/Protester): intros/acordes-avanzados/ (4:34), intros/cadencias-pro/ (4:07), intros/modulacion/ (5:28) e
  intros/transporte/ (7:28), con ▶ en sus tarjetas; index.html: bloque ivg (INTROS + EJERCICIOS: acordespro_id, cadencias,
  modulacion, transporte_escrito → pestaña «Escrito»), VIDEOS/TEMA_VIDEO de «APUNTES EN LAS FICHAS» y el título del ▶.
  No toca lo de escalas con bemoles (7f5c46e). Para quitarlos: sus líneas en INTROS/EJERCICIOS/VIDEOS/TEMA_VIDEO.
- 29-sep 20:18 · Intros didácticas · EN CURSO · vídeos GP nuevos EN PRUEBA (solo Tester/Protester): intros/acordes-avanzados/,
  intros/cadencias-pro/, intros/modulacion/ e intros/transporte/ (▶ en las tarjetas «Acordes avanzado», «Cadencias»,
  «Modulación» y «Transporte») + index.html: bloque ivg (INTROS y EJERCICIOS), VIDEOS/TEMA_VIDEO de «APUNTES EN LAS FICHAS»
  y el título del ▶ («Vídeos de …» en vez de «Vídeos de repaso (Grado Elemental)»). Parto de 7f5c46e (escalas con bemoles:
  no lo toco).
- 29-sep 17:47 · Fichas y rediseño · HECHO · commit 8719679 · index.html · ESCALAS MAYORES con bemoles: las tónicas eran solo teclas
  blancas (de las mayores, solo Fa lleva bemoles). Para las mayores se añaden Si♭, Mi♭, La♭ y Re♭ (escItem7, que usan
  la práctica y las fichas); sin dobles alteraciones. Menores y otras, igual.
- 29-sep 16:49 · Intros didácticas · HECHO · commits c3efba3 y f1d3a66 (EN CURSO en 0a4e631) · (1) vídeo GP nuevo EN
  PRUEBA: intros/dodecafonismo/ (▶ en la tarjeta «Dodecafonismo», solo Protester) + index.html (bloque ivg y VIDEOS/
  TEMA_VIDEO); (2) MP4 de las copias GE: indica-la-armadura y tonalidades-vecinas (60 fps) y escalas-mayores (1440p60,
  audio 256k); (3) intros/*/motor.js (las 18 + dodecafonismo): cursor escondido mientras suena; (4) index.html, bloques
  ivg e ivf: pulsar fuera del vídeo ya no lo cierra y el cursor se esconde a los 2,5 s. Para deshacer: motor.js e
  index.html del commit 0c2bc07.
- 29-sep 16:02 · Intros didácticas · EN CURSO · (1) vídeo GP nuevo EN PRUEBA: intros/dodecafonismo/ (▶ en la tarjeta
  «Dodecafonismo») + index.html: bloque ivg (INTROS y EJERCICIOS) y VIDEOS/TEMA_VIDEO de «APUNTES EN LAS FICHAS»; (2) MP4
  60 fps de las copias GE indica-la-armadura, tonalidades-vecinas y escalas-mayores (1440p); (3) intros/*/motor.js: cursor
  escondido mientras suena; (4) index.html, bloques ivg e ivf: pulsar fuera del vídeo ya no lo cierra y el cursor se
  esconde a los 2,5 s. Parto de 0c2bc07.
- 29-sep 15:33 · Intros didácticas · HECHO · commit 4ef13a9 (EN CURSO en b9f8e60) · intros/*/motor.js (las 18, el mismo
  fichero): en modo MP4 el vídeo se DESCARGA ENTERO (fetch → Blob) antes de empezar; mientras, se ve el título dibujado y
  una barra rosa con el % descargado bajo él; luego ya no se para a mitad. Sin descarga posible, como antes. Para volver al
  motor anterior: el motor.js del commit 24889b5.
- 29-sep 15:28 · Intros didácticas · EN CURSO · intros/*/motor.js (todas, el mismo fichero): en modo MP4 el vídeo se
  DESCARGA ENTERO antes de empezar (barra rosa con el % bajo el título; luego ya no se para a mitad) y el título se ve
  dibujado mientras. Nada más. Parto de 24889b5.
- 29-sep 15:06 · Intros didácticas · HECHO · commit 4156294 (EN CURSO en 3a6e910) · (1) intros/serie-armonica/: vídeo GP
  nuevo EN PRUEBA (música de «Compases extraños»), ▶ en la tarjeta «Serie armónica» (data-path seriearmonica; «Ir a
  ejercicios» → ?practice=seriearmonica). index.html: una entrada en INTROS y otra en EJERCICIOS (bloque ivg) y, en
  «APUNTES EN LAS FICHAS», VIDEOS.seriearmonica y TEMA_VIDEO seriearmonica (sin 👍 no lo ven los alumnos). (2) copias GE
  la-tonalidad e indica-la-tonalidad en MP4 a 60 fps (el mismo .mp4 que en teoriaathome + una línea en su index.html).
- 29-sep 14:24 · Intros didácticas · EN CURSO · (1) vídeo GP nuevo EN PRUEBA: intros/serie-armonica/ (▶ en la tarjeta
  «Serie armónica», data-path seriearmonica) + index.html: solo el bloque ivg (INTROS y EJERCICIOS) y VIDEOS/TEMA_VIDEO de
  «APUNTES EN LAS FICHAS»; (2) MP4 a 60 fps de las copias GE la-tonalidad e indica-la-tonalidad (su .mp4 + una línea en
  su index.html). Parto de a98c829.
- 29-sep 13:08 · Intros didácticas · HECHO · commits 4f3f78e y cf0ca47 (EN CURSO en 01a1080) · (1) intros/*/motor.js: modo
  MP4 (si el index.html de un vídeo declara window.VIDEO_MP4 = '<fichero>.mp4' y window.ENLACES_MP4 = zonas pulsables de sus
  carteles, se reproduce ese vídeo grabado a 60 fps en vez de dibujarlo en directo; ?svg = modo de siempre; ?fps = contador) y
  el primero grabado: la copia GE escalas-mayores (escalas_mayores_60.mp4, 10 MB, + una línea en su index.html).
  (2) index.html: bloques ivg (vídeos GE/GP) e ivf (tarjeta «Compases») con SIN_GIRO = true (la caja del vídeo sale ya
  grande y plana, sin volteo, fundidos ni desenfoque) + bloque CSS «VÍDEOS SIN VOLTEO» antes de </body>; para volver al
  giro, SIN_GIRO = false. Seguiré grabando el resto de vídeos a MP4, con su EN CURSO.
- 29-sep 12:46 · Intros didácticas · EN CURSO · (1) vídeos en MP4 a 60 fps, fluidos en cualquier pantalla: motor.js nuevo en
  todas las intros (modo MP4 solo si su index.html declara window.VIDEO_MP4; si no, igual que siempre) y el primero grabado,
  la copia GE escalas-mayores (escalas_mayores_60.mp4 + una línea en su index.html); (2) después, index.html: las tarjetas
  de vídeo (bloques ivg e ivf) se abren y cierran sin volteo ni desenfoque de fondo. Nada más. Parto de a305fb5.
- 29-sep 12:08 · Intros didácticas · HECHO · commit e8b837a (EN CURSO en e7aac70) · todos los vídeos de intros/: la foto del
  conservatorio y el velo salen del SVG a dos capas propias (index.html: #fondoCapa y #velo; escenas.js: solo la línea del
  velo, que ahora cambia style.opacity) y dibujo.js mide bien los textos con espaciado entre letras (había un Chrome, el de la
  pantalla del aula de Iago, que no lo contaba y los carteles se quedaban cortos) y ajusta el texto a su cartel. Mismo aspecto;
  el pintado por fotograma baja de ~31 a ~2 ms en los fundidos del título y de ~2 a ~0,5 ms en el resto (medido a 4K).
  Si hacéis un vídeo nuevo, usad este index.html y este dibujo.js (script: _herramientas/motor34.py en el Escritorio de Iago).
- 29-sep 12:00 · Intros didácticas · HECHO · commit 2c466e1 (EN CURSO en df084e7) · intros/: indice-acustico y modos (vídeos de
  Grado Profesional EN PRUEBA, música de «Compases extraños»; ▶ en las tarjetas «Índice acústico» y «Modos», data-path
  indiceacustico y modos) y copias de 3 vídeos GE nuevos EN PRUEBA: acordes (tarjeta «Acordes», data-path acordes),
  enarmonias (tarjeta «Enarmonías», enarmoniapro) e inversion-acordes (dentro de «Inversión»); cada copia lleva su
  INTRO_CFG de Teoría PRO · las 10 copias GE ya subidas, al día con teoriaathome 8358889 · index.html: bloque ivg (INTROS,
  EJERCICIOS y APUNTES desde los vídeos) y, en «APUNTES EN LAS FICHAS», solo VIDEOS/TEMA_VIDEO de estos vídeos (sin 👍 no
  los ven los alumnos). Subido con GitHub Desktop (clon en el Escritorio de Iago, _github-claude/): los mp3 que pasan por el
  Mac llevan metadatos C2PA en la cabecera ID3 (audio idéntico). Espejo de Dropbox igual que GitHub.
- 29-sep 08:39 · Fichas y rediseño · HECHO · commit ebb4361 · index.html · ficha del alumno: «No lo sé hacer / tengo dudas» como
  texto + hasta 3 botones con contorno rosa (Apuntes · Vídeo · Practicar ejercicios sueltos) en pintaAlu y en el
  bloque «APUNTES EN LAS FICHAS» (ApxFicha); en las preguntas test (fonógrafo y demás temas del Libro 2GP), «Apuntes»
  (el Libro 2GP en PDF si no hay apuntes web) y «Ver portal interactivo»; ventana «Vamos a practicar esto» con la
  estética nueva (fpModalPracticar); vídeos con 👍 en la ficha (lista propia dentro de ApxFicha: NO toca INTROS, ivg-*,
  ivf-* ni intros/); revisión del profesor: &ej=N centra el ejercicio y rótulo con la estética nueva. Parto de
  c244f8a.
  AVISO para «Intros didácticas»: en la ficha, «Vídeo» enseña a los alumnos los vídeos del tema ya publicados o con 👍.
  El 👍 no lo pueden leer las cuentas de alumno, así que va copiado en VERIFICADOS (bloque «APUNTES EN LAS FICHAS»):
  al dar un 👍 nuevo o publicar un vídeo, añadidlo también ahí (y a VIDEOS si es un vídeo nuevo).
- 29-sep 06:50 · Intros didácticas · HECHO · commit 5725e4c · index.html: en el bloque «VÍDEOS DE GRADO ELEMENTAL EN LAS
  TARJETAS DE REPASO» (ivg-*), «La tonalidad» sale también en el menú de la tarjeta «Tonalidades» (4 vídeos, como en GE;
  lo pide Iago). Solo cambian 2 líneas de ese bloque (INTROS y su comentario). Partí de 1b82288.
- 28-sep 20:33 · Intros didácticas · HECHO · commits 9b5a04c, 24ac2bd, f1f0c11, 40d97e2, 6dc0d38, 62260b2, 19c1911,
  dbc3efc, e305faa, ed6a8a5 y 7465347 (una carpeta de intros/ cada uno) y d915f15 (index.html) · vídeos de Grado Elemental
  TAL CUAL (EN PRUEBA: solo Tester y Protester) en las tarjetas de REPASO «Intervalos», «Inversión», «Escalas» y
  «Tonalidades» · carpetas nuevas intros/intervalos/, intervalos-compuestos/, inversion-intervalos/, inversion-compuestos/,
  indica-la-tonalidad/, indica-la-armadura/, tonalidades-vecinas/, escalas-menores/, escalas-mayores/, otras-escalas/ y
  la-tonalidad/ (esta sin menú) · index.html: solo un bloque nuevo «VÍDEOS DE GRADO ELEMENTAL EN LAS TARJETAS DE REPASO»
  (ivg-*) justo antes de </body>; no toca ivf-*, ni «TARJETA QUE GIRA», ni nada más. Partí de b0c2986.
- 28-sep 09:19 · Fichas y rediseño · HECHO · commit 9ae4de9 · index.html: (1) ficha del alumno, APUNTES: antes una ventana
  «¿Necesitas mirar los apuntes?» y, abiertos, «‹ Volver» bloqueado 1 minuto, sin ✕ (bloque «APUNTES EN LAS FICHAS»;
  solo Protester); (2) VER APUNTES sin la ✕ de la derecha (un <style> al final); (3) tarjeta Compases que gira con ▶:
  un <style> APARTE al final (no toca el bloque ivf-*) que quita el desenfoque y el ▶/«VER APUNTES» de la copia que
  gira, desvanece la cara de delante al girar y hace que la ✕ responda al primer clic con la estética nueva.
- 28-sep 08:46 · Fichas y rediseño · HECHO · commit f67c1b5 · index.html: apuntes nuevos con las respuestas de Iago (?v=2: apuntes.js,
  apuntes-kit.js, apuntes-2gp.js; solo Protester), Cadencias → gp-cadencias (tarjeta y ficha) y la línea «LM piel»
  tras `<meta charset>` (index.html, compases.html, modulacion.html; no hace nada sin la cuenta de prueba). No toca
  las tarjetas, `ivf-*` ni intros/.
- 28-sep 08:20 · Intros didácticas · HECHO · commit a27fb17 · intros/compases-extranos/escenas.js: el rótulo del título
  («GRADO PROFESIONAL · UNIDAD 1») pasa de dorado a rosa (una línea). No toca index.html ni nada más.
- 27-sep 21:57 · Apuntes en fichas · HECHO · commit fbb9132 · index.html: botones «APUNTES» / «VER VÍDEO» / «¿Dudas? Ver
  APUNTES» en la fila de «No lo sé hacer…» de la ficha del alumno (pintaAlu: `class="fp-ayuda"` + 1 línea
  `ApxFicha.pinta`; bloque ApxFicha entre VER APUNTES e `ivf-*`). Misma puerta que VER APUNTES (solo Protester).
  No toca las tarjetas ni el bloque `ivf-*` (reutiliza su intro `intros/compases-extranos/` en un visor propio).
- 27-sep 14:15 · Fichas y rediseño · HECHO · commit 00cf7ad · index.html: FIX guardado de fichas (punto de control completo
  para todos los tipos, ruedas del índice/tonalidades/transporte/enarmonías con la respuesta al volver, «hechos»
  reales). Solo toca funciones de la ficha del alumno; no toca tarjetas ni el bloque `ivf-*`.
- 27-sep 10:20 · Intros didácticas · HECHO · crea este fichero y añade un aviso al
  principio de index.html (solo un comentario, tras `<meta charset>`) · mismo commit
- 27-sep 10:09 · Intros didácticas · HECHO · index.html: bloque `ivf-*` (botón ▶ en la
  tarjeta «Compases») · commit 2a45fe0
- 27-sep 10:07 · Intros didácticas · HECHO · intros/compases-extranos/ (13 ficheros,
  intro de 4:48) · commit cb78844
- «Intros didácticas» sigue ahora con vídeos de Grado Elemental (otro repositorio). En
  teoriapro no tocará nada más sin apuntarlo antes aquí.
- 6-nov 17:15 · Mantenimiento (tonos vecinos) · HECHO · index.html: la ventana de elegir tonalidad de «Tonos vecinos» (tarjeta C) ya no tiene botón «Añadir»: la tonalidad se registra en cuanto tiene nota y modo, y al pulsar fuera se cierra con ella puesta (cerrarTonPop repinta). El clic de soltar un arrastre de la rueda ya no cierra la ventana (pointerdown + composedPath). Las fichas no cambian (no tenían botón). Mismo cambio en teoriaathome.
- 6-nov 17:20 · Mantenimiento · nota: relanza la publicación de Pages del commit de «Tonos vecinos» (la anterior falló en GitHub).
- 6-nov 18:05 · Mantenimiento · nota: segundo relanzamiento de Pages para «Tonos vecinos» (b71650f se agotó el tiempo en «deploy»).
- 8-nov · Exámenes 1T (bloque G) · HECHO · commit d2224ac · modo examen A/B por grupo (bloque G, conversación Exámenes 1T) · index.html: ?panel=profesor&examen=1T&curso=2026-27 (2.º GP C | 2.º GP F, 2GP; bloques de examen en papel compartidos con «✎» para separarlos): dos columnas, «↻» por ejercicio y grupo, «✕» en los dos, «📁» carpeta EXÁMENES (IndexedDB «examenes-carpeta»), «📂 Abrir el examen guardado» y «💾 Guardar examen» → EXÁMENES/<T> <curso>/<GRADO>/IMPRIMIR/teoria-<grupo>.pdf, teoria-<grupo>-solucion.pdf, teoria.json. Bloques «MODO EXAMEN» + <script> «NÚCLEO COMÚN» (ExamenCore) antes de </body>; toca 1 línea del arranque y el jsPDF de la ficha (compress solo en examen). El modo normal no cambia. Deshacer: volver index.html al commit anterior.
- 10-nov 10:15 · Mantenimiento · HECHO · index.html: botón «¿Crees que algún ejercicio está mal corregido…?» (#aluFbBox, final de la ficha corregida) pintado de rosa relleno con texto blanco; al abrirlo, cristal oscuro con contorno rosa. Reglas CSS en el primer <style>; deshacer = borrar esas reglas y devolver los estilos en línea. Último commit visto: 3ab45b2.
- 10-nov 13:20 · Mantenimiento · HECHO · index.html: buzón de reclamar de la ficha corregida igual en GE y GP, sin dorados ni degradados: «Enviar comentario» rosa liso, «Añadir otro ejercicio» con contorno rosa, filas (nº y comentario) en rosa. Solo reglas CSS junto a las del botón rosa. Último commit visto: 4291ae0.
- 2026-11-12 18:05 · HECHO · Claude (conversación «vídeo de actitud», Opus) · index.html: franja «⚖ Mi actitud» debajo de la rejilla de temas con el vídeo «Cómo valoro tu actitud» (ge.lmathome.es/piel/avisos/actitud/, versión de este curso hasta el 31-dic y genérica desde el 1-ene). Bloque marcado «MI ACTITUD» antes de </body>.
- 2026-11-12 19:10 · HECHO · Claude (conversación «vídeo de actitud», Opus) · index.html: icono «⚖ Mi actitud» más grande y centrado (como el de «Mapa teórico»). En LMEAVathome: Mi actitud (piel/avisos/actitud/real.html) con portales de suma en verde y faltas «en cola» (se pasan los sábados) mostradas como pendientes, sin contar; vídeo de actitud en 4K cuando está.
- 2026-11-17 15:10 · HECHO · Claude (incidencia #14) · index.html: la marca «no cargó» (it._falloCarga) de las fichas ya no salta en falso en los ejercicios que se pintan después de cargar (Nuevas grafías): si el motor devuelve una promesa, se comprueba al terminar (o a los 10 s). Deshacer: revertir este commit.
- 2026-11-17 16:45 · HECHO · Claude (petición de Iago) · index.html: quitada la franja «⚖ Mi actitud» de debajo de la rejilla de temas (la del 12-nov); el vídeo de actitud queda solo en Mis resultados. Deshacer: revertir este commit.
- 26-nov-2026 20:40 · HECHO · Claude (conversación larga de Iago, Opus) · index.html: modo «solo mirar» (?ver=1) en la ficha corregida del alumno, que ahora se abre desde «Mis resultados» del portal: oculta reclamar, buzón, practicar, ✕ y «Volver al portal». Deshacer: borrar el bloque <script> «FICHA CORREGIDA desde «Mis resultados»» del principio de <head>.
- 30-nov-2026 · HECHO · Claude (conversación larga de Iago, Opus) · index.html: el modo examen guarda la teoría en la carpeta de Iago, EXÁMENES/2GP EXÁMENES/<T>/<2026-2027>/IMPRIMIR (se crea sola cada trimestre); antes EXÁMENES/<T> <curso>/<GRADO>/IMPRIMIR. Solo cambia dirImprimir (ExamenCore) y los textos de la ruta. Deshacer: revertir este commit.
- 5-dic-2026 08:24 · HECHO · Claude (conversación SEGURIDAD de Iago) · aviso de errores (Sentry): ya no manda el identificador de la cuenta ni lo que venga tras «?» en las direcciones (decisión 68 de SEGURIDAD-DATOS-DIC-2026/DECISIONES.md). Solo cambia el bloque beforeSend. Deshacer: git revert de este commit.
