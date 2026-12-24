# Etiquetes de stage

Què porta cada etiqueta `stage-AAAA.MM.DD-N` respecte a l'anterior, per a
saber què cal provar en stage després de cada desplegament i on buscar si
alguna cosa es trenca entre dos etiquetes. És una llista per a qui prova, no
per a l'usuari final: els canvis de cada versió, explicats, estan en
`CHANGELOG.md`.

- Primer va el més recent. Cada entrada du la data i la versió a la qual
  pertany, i només els canvis que es poden vore o provar (no la
  documentació). El commit és el de l'etiqueta (`git show <etiqueta>`).
- S'actualitza en cada etiqueta nova de stage: «Pendent d'etiqueta» passa a
  ser l'entrada de l'etiqueta. El punt de partida és
  `git log --no-merges <etiqueta anterior>..<etiqueta nova>`.
- Quan una versió passa a producció, la seua secció del CHANGELOG pot citar
  el rang d'etiquetes que inclou.
- Comença en el cicle de la 1.1.0 (després de la 1.0.13); les etiquetes
  anteriors (`stage-2026.10.22-*`, amb la 1.0.7) només estan en el CHANGELOG,
  per versió.

## Contingut

- [Pendent d'etiqueta](#pendent-detiqueta)
- [2.2.0](#220)
  - [stage-2026.12.18-1](#stage-20261218-1)
  - [stage-2026.12.16-1](#stage-20261216-1)
  - [stage-2026.12.15-1](#stage-20261215-1)
  - [stage-2026.12.14-1](#stage-20261214-1)
  - [stage-2026.12.12-1](#stage-20261212-1)
  - [stage-2026.12.11-1](#stage-20261211-1)
  - [stage-2026.12.09-1](#stage-20261209-1)
- [2.1.0](#210)
  - [stage-2026.12.04-4](#stage-20261204-4)
  - [stage-2026.12.04-3](#stage-20261204-3)
  - [stage-2026.12.04-2](#stage-20261204-2)
  - [stage-2026.12.04-1](#stage-20261204-1)
  - [stage-2026.12.02-4](#stage-20261202-4)
  - [stage-2026.12.02-3](#stage-20261202-3)
  - [stage-2026.12.02-2](#stage-20261202-2)
  - [stage-2026.12.02-1](#stage-20261202-1)
  - [stage-2026.12.01-2](#stage-20261201-2)
  - [stage-2026.12.01-1](#stage-20261201-1)
  - [stage-2026.11.30-2](#stage-20261130-2)
  - [stage-2026.11.30-1](#stage-20261130-1)
  - [stage-2026.11.29-1](#stage-20261129-1)
  - [stage-2026.11.28-3](#stage-20261128-3)
- [2.0.1](#201)
  - [stage-2026.11.28-2](#stage-20261128-2)
  - [stage-2026.11.28-1](#stage-20261128-1)
- [2.0.0](#200)
  - [stage-2026.11.27-4](#stage-20261127-4)
  - [stage-2026.11.27-3](#stage-20261127-3)
  - [stage-2026.11.27-2](#stage-20261127-2)
  - [stage-2026.11.27-1](#stage-20261127-1)
  - [stage-2026.11.26-7](#stage-20261126-7)
  - [stage-2026.11.26-6](#stage-20261126-6)
  - [stage-2026.11.26-5](#stage-20261126-5)
  - [stage-2026.11.26-4](#stage-20261126-4)
  - [stage-2026.11.26-3](#stage-20261126-3)
  - [stage-2026.11.26-2](#stage-20261126-2)
  - [stage-2026.11.26-1](#stage-20261126-1)
  - [stage-2026.11.24-1](#stage-20261124-1)
- [1.2.0](#120)
  - [stage-2026.11.23-3](#stage-20261123-3)
  - [stage-2026.11.23-2](#stage-20261123-2)
  - [stage-2026.11.23-1](#stage-20261123-1)
  - [stage-2026.11.21-2](#stage-20261121-2)
  - [stage-2026.11.21-1](#stage-20261121-1)
  - [stage-2026.11.20-1](#stage-20261120-1)
  - [stage-2026.11.18-3](#stage-20261118-3)
  - [stage-2026.11.18-2](#stage-20261118-2)
  - [stage-2026.11.18-1](#stage-20261118-1)
  - [stage-2026.11.17-1](#stage-20261117-1)
  - [stage-2026.11.14-1](#stage-20261114-1)
  - [stage-2026.11.13-1](#stage-20261113-1)
  - [stage-2026.11.12-1](#stage-20261112-1)
  - [stage-2026.11.10-3](#stage-20261110-3)
  - [stage-2026.11.10-2](#stage-20261110-2)
  - [stage-2026.11.10-1](#stage-20261110-1)
  - [stage-2026.11.09-1](#stage-20261109-1)
- [1.1.0](#110)
  - [stage-2026.11.07-3](#stage-20261107-3)
  - [stage-2026.11.07-2](#stage-20261107-2)
  - [stage-2026.11.07-1](#stage-20261107-1)
  - [stage-2026.11.07-4](#stage-20261107-4)
  - [stage-2026.11.06-1](#stage-20261106-1)
  - [stage-2026.11.04-3](#stage-20261104-3)
  - [stage-2026.11.04-2](#stage-20261104-2)
  - [stage-2026.11.04-1](#stage-20261104-1)
  - [stage-2026.11.02-3](#stage-20261102-3)
  - [stage-2026.11.02-2](#stage-20261102-2)
  - [stage-2026.11.02-1](#stage-20261102-1)
  - [stage-2026.10.26-1](#stage-20261026-1)

## Pendent d'etiqueta

En `edu_development`, encara no en stage:

- **Alertes per correu dels logs**: ERROR al moment (com a màxim un per tag i
  operació o ruta cada 15 minuts, amb recompte) i resum diari dels WARN; només
  amb `ALERT_MAIL_TO`. En stage, `/admin/logs` ha de dir que no estan
  configurades.
- **Logs**: els errors que només eixien per consola (Mongo, Authentik, Google,
  informes, Commons, imatges…) arriben a `/admin/logs`; grup «Servidor y
  servicios» en el desplegable de tags.
- **Índex per data en `appLogs`**: el visor carrega els més recents sense
  recórrer tota la col·lecció.
- **Desplegament**: ruta nova del secret d'Authentik.

## 2.2.0

### stage-2026.12.18-1

18-12-2026. Va passar a producció com a 2.2.0 el 23-12-2026 (PR #43,
etiqueta `v2.2.0`).

- **#41**: terminologia en valencià i català («qüestionari», noms dels tipus
  de pregunta, sense «amfitrió», infinitiu en botons i opcions), «Pregunta
  següent» en tots els modes i la llista buida de deures nomena 📑.
- **«cuestionario»** en lloc de «quiz» en els textos en castellà.
- **#39 replantejada**: modal per a triar com es compartixen els
  qüestionaris nous, guardat en el perfil.
- **Títol de la pestanya amb l'usuari** en totes les pàgines.
- **Biblioteca**: botons Vore, Editar i Jugar en acabar d'importar o crear;
  avís de compartició en color.
- **Logs**: vista prèvia del detall en passar el ratolí per «Ver».
- **Desplegament**: el workflow de producció permet triar l'etiqueta de
  stage.

### stage-2026.12.16-1

16-12-2026.

- **Partides i Deures**: detall de respostes (per alumne i per pregunta),
  filtres, ordenació i correccions d'administració (canviar el nom, llevar
  participants o intents).
- **Alumne duplicat**: qui torna amb el mateix nom recupera el seu resultat
  i no duplica la fila de l'informe (NT40).
- **Comptadors de la biblioteca**: sumen tot l'alumnat de l'informe (NT42);
  les imatges dels qüestionaris es poden incrustar des d'un altre entorn.
- **Número del qüestionari** en la visualització, Partides i Deures.
- **Catàlegs**: casella «Recordar filtre» en la biblioteca, Solo i
  Multijugador.
- **Administració**: sincronització, estadístiques i logs amb l'aspecte de la
  biblioteca.

### stage-2026.12.15-1

15-12-2026.

- **Generador IA**: 10 idiomes, quantitat de preguntes segons el tipus i
  botons finals Vore el qüestionari i Anar a la biblioteca.
- **Portada**: banner del curs obert en 10 idiomes.
- **Qüestionari**: menú superior del detall (Inici, Biblioteca, Partides,
  Deures).
- Els camps desactivats es distingixen dels actius.

### stage-2026.12.14-1

14-12-2026.

- **#40**: valencià en el generador IA (#40-1, #40-5), QR generat al navegador
  (#40-2), cert/fals i enquestes en Moodle XML (#40-6, #40-7) i SCORM que no
  parla amb l'LMS fins que hi ha resultat (#40-8).
- **Editor**: reordenar preguntes amb ▲ ▼ i posició (W33), buidar i
  reemplaçar preguntes des de fitxer, i editar una sola pregunta sense
  comprovar la resta.
- **Targetes de repàs**: mini-frases d'encert i d'error, casella «Mostrar
  diàleg de resultat».
- **Solo**: rànquing i nom en acabar també en qüestionaris per enllaç i
  privats.
- **Creació**: capçaleres numerades dels panells d'importació i pas a pas del
  generador IA.

### stage-2026.12.12-1

12-12-2026. Primera etiqueta amb la versió 2.2.0.

- **Editor redissenyat** amb l'estil comú i editar una sola pregunta.
- **Pantalla de cada qüestionari** amb preguntes, estadístiques i botons (W14,
  W17).
- **Generador IA** en diverses vistes, amb ajudes i disposició guardada per
  compte (NT26, NT36).
- **Partides i Deures**: 6 per pàgina per defecte (W24) i peu comú (NT35).
- **Portada**: «Professorat» passa a dir «Biblioteca».

### stage-2026.12.11-1

11-12-2026.

- **Deures**: Time Attack, barrejar preguntes, ratxa, temps extra en
  compostes, intents per alumne amb filtre i CSV, i columnes AvTm/SuTm/ReTm
  (W28, W29).
- **Creador**: guardar torna a l'origen, focus i avís únic, metadades en crear
  i errors visibles (NT31–NT34); diàlegs propis `EduhootDialog` (W31).
- **Catàlegs**: ordenació i vista (targetes o llista) recordades (NT23–NT25).
- **TTS** en l'idioma del contingut i en relacionar i ordenar (NT22).
- **CSV**: noms de fitxer amb el qüestionari, la data i el PIN o el codi
  (NT27).
- **Sala**: les restriccions de nom només es veuen i s'apliquen amb noms
  escrits (NT20).
- **Administració**: F8 és l'única drecera a `/admin`; icona 🛠️ per a `/dev`
  en stage i desenvolupament.

### stage-2026.12.09-1

09-12-2026. Primera etiqueta després de la 2.1.0.

- **#39** (primera versió): qüestionari nou públic i amb còpia permesa per
  defecte amb sessió.
- **Mode paper**: plantilla en PDF des de la biblioteca i «Només projecció».
- **Informes**: avís de caducitat del CSV en acabar la partida i en la sala
  sense compte; caducitat configurable.
- **Targetes de repàs**: validar en girar, opcions en partida i resultat en
  verd o roig.
- **TTS**: botó 📢 per a llegir només les respostes (Solo, targetes i
  Multijugador).
- **Pàgina 404** en tots els idiomes (NT17).
- **Administració**: «Mostra tots els usuaris» recordat entre Partides i
  Deures (NT18); drecera F8 a `/admin`.
- **Importar CSV**: nom i etiquetes obligatoris, casella per a conservar les
  imatges amb URL.
- **Solo**: la música para en tancar la pàgina; icones ⏱️ i 👻 més grans.

## 2.1.0

Va de la 2.0.1 a la 2.1.0. Les versions 2.0.2 i 2.0.3 es van pujar en stage,
però no van arribar a producció: la seua secció del CHANGELOG forma part
d'este cicle.

### stage-2026.12.04-4

04-12-2026. La mateixa versió que l'anterior, etiquetada des de `main` (PR
#38) per a promocionar-la: va estar en producció com a 2.1.0 fins al
23-12-2026.

### stage-2026.12.04-3

04-12-2026. Versió 2.1.0.

- **Sincronització entre entorns** (`/admin/sync`): exportar, previsualitzar i
  importar paquets entre stage i producció, amb imatges i paginador.
- **«Al seu ritme»**: persistència més robusta (només amb compte, expulsats,
  partida acabada, Time Attack) i diverses correccions de la revisió.
- **Biblioteca**: cerca sense accents ni majúscules, per paraules, també en
  la descripció i el propietari.
- **Administració**: casella per a vore les partides i els deures de tots
  els usuaris; drecera a `/admin`.
- **Logs**: fase 1 de diagnòstic (arrencada i aturada, desconnexions de
  l'anfitrió, rebuigs d'unió, errors de ruta amb pila i `reqId`), tipus de
  partida, deures, `report-download` i `admin-action`.
- **Generador IA**: admet correspondència, ordenació i enquesta.
- **Importar CSV** més tolerant (blocs de codi, separador coma o tabulador).
- Les partides es guarden en aturar el servidor.

### stage-2026.12.04-2

04-12-2026. Versió 2.0.3.

- Imatge de fons al 40 % i al 50 % en la biblioteca, Partides i Deures.

### stage-2026.12.04-1

04-12-2026. Versió 2.0.3.

- **«Al seu ritme» persistent (W16, fases 1–4)**: les partides es guarden en
  MongoDB, es recuperen en arrancar, «Partides» les mostra en curs amb el seu
  avanç i permet recuperar-les o acabar-les.
- **Unió i sala d'espera**: PIN i textos més grans, mode de partida i avanç
  visibles per a l'alumnat, avisos ⛔/🟢, regles de noms sincronitzades amb la
  sala.
- **Noms de jugador** amb `.`, `-` i `_`, i opcions «sense símbols» i «sense
  números».
- **Anfitrió**: capçalera compartida entre la sala i la partida, rànquing
  integrat en «Al seu ritme», animació final, avís de no tancar la finestra en
  directe.
- **Pàgina 404** (prova en `/dev/404`); «Instal·lar app» en `/inicio`.

### stage-2026.12.02-4

02-12-2026. Versió 2.0.2. Només proves (biblioteca sense sessió i
`timeAttack` en la sala).

### stage-2026.12.02-3

02-12-2026. Pujada de la versió a 2.0.2, sense més canvis.

### stage-2026.12.02-2

02-12-2026.

- **Portada**: secció «Difon EduHoot» amb els últims cartells i botó per a
  copiar l'enllaç de `/promo`.

### stage-2026.12.02-1

02-12-2026.

- **Time Attack en «Al seu ritme»** (fase 3): minuts per alumne, cronòmetre
  global al servidor i rànquing amb els minuts; Solo envia a Commons.
- **Pàgina `/promo`** de descàrrega dels materials de promoció.
- **Deures i Partides** només per a editor i admin (login amb tornada).

### stage-2026.12.01-2

01-12-2026.

- En stage, emoticona 🔄/🌐 davant del títol de `/dev` segons la redirecció.

### stage-2026.12.01-1

01-12-2026.

- **Time Attack en Solo**: cronòmetre únic, 1000 punts per encert, rànquing
  apart per durada, compatible amb el mode fantasma.
- **Llistes**: recorden l'última pàgina (biblioteca, catàlegs, Partides i
  Deures); paginador flotant de Deures corregit.
- **Deures**: reobrir sempre demana la data; colors per estat.
- **Importació**: conserva l'idioma i la llicència; importació de
  Moodle/AULES completa.
- Icona 👻 més gran en la sala d'espera, Solo i partida.

### stage-2026.11.30-2

30-11-2026.

- L'historial de partides no guardava res (variable fora d'àmbit).

### stage-2026.11.30-1

30-11-2026.

- **Partides i Deures**: barra superior comuna, capçalera i taules del detall
  comunes (alumnat i «Per pregunta», % d'encert), intents i puntuació reals en
  la llista, reobrir 🕗 i cancel·lar 🔒.

### stage-2026.11.29-1

29-11-2026.

- **Paquet SCORM de Solo** (W4).
- **Stage**: la redirecció a producció s'activa des de `/dev` (admin); només
  s'hi queda qui entra per ahí.
- **Mòbil**: botons de text amb emoticones en finestres xicotetes.
- L'etiqueta del peu ix també si el VPS buida `APP_TAG`.

### stage-2026.11.28-3

28-11-2026. Primera etiqueta després de la 2.0.1.

- **Stage**: redirecció a producció amb botó 🔓/🔒 en la biblioteca (només
  admin), stage no s'indexa; el `HEALTHCHECK` usa `/api/version`.
- **Desplegament**: abans de desplegar en producció es comproven les
  connexions obertes.

## 2.0.1

### stage-2026.11.28-2

28-11-2026. És la que està en producció com a 2.0.1 (l'etiqueta `v2.0.1` es
va quedar en l'anterior).

- **Portada**: el bloc final té 8 frases que canvien en cada recàrrega i ja
  no diu «gratuït».
- Proves més estables en el CI.

### stage-2026.11.28-1

28-11-2026. Versió 2.0.1.

- **Biblioteca**: botó «Crear» en la capçalera i en l'estat buit; capçalera
  amb Partides, Deures, Preferències, selector d'idioma de dues lletres i ⚙️
  d'admin.
- **Navegació**: «Inici» en l'editor, Partides i Deures; «Biblioteca» en
  multijugador; «Inici» i «Biblioteca» en el panell d'admin.
- **Avís «Prova les novetats»**: l'admin el mostra o l'amaga per a tothom
  amb 🧪.
- **«Mostrar respostes» desactivat** ja no envia l'historial de respostes a
  l'alumnat.
- El paginador del catàleg s'amaga quan ja hi ha un qüestionari triat; roig
  amb més contrast.

## 2.0.0

### stage-2026.11.27-4

27-11-2026. Versió 2.0.0, la que va passar a producció.

- **Idiomes**: alemany, italià, portugués, búlgar i àrab també en la
  biblioteca, l'editor, multijugador, la sala i les pantalles de l'anfitrió,
  els deures i Partides.
- **Portada**: «I a més…» mostra 12 característiques en PC i 6 en mòbil.

### stage-2026.11.27-3

27-11-2026.

- **Portada nova**: la promo passa a ser `/`, amb frase motivadora,
  testimonis, característiques i botonera; l'antiga portada passa a
  `/inicio/` (inici ràpid), i es pot triar quina és la pàgina inicial.
- **Idiomes**: francés en tota la interfície; alemany, italià, portugués,
  búlgar i àrab del Marroc (de dreta a esquerra) en l'alumnat, els deures,
  Solo, les targetes i `/inicio/`; selector CA VA ES EN més desplegable.
- **Vertader/Fals** en l'idioma de qui juga.
- **Anfitrió**: «Iniciar» torna a cabre en 1280×800.

### stage-2026.11.27-2

27-11-2026.

- El *service worker* guarda en memòria cau els fulls i scripts nous del
  paginador i de l'aspecte comú.

### stage-2026.11.27-1

27-11-2026.

- **Sala de l'anfitrió**: enllaç d'entrada amb el PIN, llista de jugadors a
  dalt i temporitzador més visible.
- **Catàlegs** de multijugador i Solo: paginador, capçalera, fons i tipografia
  comuns.

### stage-2026.11.26-7

26-11-2026.

- **Partides**: esborrar partides; controls com en Deures i botó «Llista».

### stage-2026.11.26-6

26-11-2026.

- **Partides**: resultats de cada partida (classificació i encerts per
  pregunta).

### stage-2026.11.26-5

26-11-2026.

- Preferències de la biblioteca amb «Tancar» centrat davall del panell.

### stage-2026.11.26-4

26-11-2026.

- **Biblioteca, Partides i Deures**: vista de targetes o de detall, capçalera
  i controls unificats.
- Directori d'imatges dels qüestionaris configurable (`QUIZ_IMAGES_DIR`).

### stage-2026.11.26-3

26-11-2026.

- **«Mis partidas»** (historial del compte) i paginador inferior en la
  biblioteca.
- **Autoritme**: música de fons en la pantalla de l'anfitrió.
- **Targetes de repàs**: imatge damunt de les respostes, targeta que creix
  sense desplaçament i vídeo 16:9.

### stage-2026.11.26-2

26-11-2026.

- **Biblioteca**: imatge de fons de les targetes (sense, 10, 20 o 30 %).

### stage-2026.11.26-1

26-11-2026.

- **Pregunta d'ordenar** (feature 7): en directe, autoritme, deures, Solo,
  targetes, multijugador, editor, exportació i importació.
- **Mode fantasma** (ítem 26) en Solo i en l'aula.
- **Vídeos «aprén i després respon»** (ítem 24) en directe.
- **Registre de partides** per a usuaris amb compte (90 dies).
- **Biblioteca**: ordenar per «Més jugats», paginació per compte, valoració
  amb estrelles i barra flotant.
- **Autoritme**: casella de puntuacions i rànquing en l'anfitrió; una
  partida acabada no es reobri.
- **Accés**: els qüestionaris privats només els lligen el propietari,
  l'administració o el dispositiu que els va crear.

### stage-2026.11.24-1

24-11-2026. Primera etiqueta després de la 1.2.0.

- **Targetes de repàs**: comprovació automàtica de respostes, opcions amb
  forma i color, disposició 2×2 o en columna, imatge damunt i dates en la
  biblioteca.

## 1.2.0

### stage-2026.11.23-3

23-11-2026. La mateixa que l'anterior amb les novetats al dia; etiqueta
`v1.2.0`, la que va passar a producció.

### stage-2026.11.23-2

23-11-2026.

- **Biblioteca**: paginador també a dalt i selector de qüestionaris per
  pàgina (5, 10, 20, 30, 50, 100).
- **Solo**: botó «Pasar» per a saltar una pregunta sense respondre.
- **Editor**: botons d'acció també damunt de les preguntes i barra fixa quan
  no se'n veu cap.
- **Logs**: els logs d'un qüestionari mostren el seu nom en «Ver».

### stage-2026.11.23-1

23-11-2026. Versió 1.2.0.

- **Redisseny** de `/create` i `/solo` (botons, marges, xip, estil píndola).
- **Deures**: puntuació per primer, últim, millor intent o mitjana; temps fins
  a 180 s; panell del professorat amb targetes; entrada amb intents.
- **Solo**: finestra de resultat al centre després de cada pregunta (✓ ◐ ✕)
  amb compte arrere, inici en dues columnes; la música es pausa en pausar.
- **Sala de l'anfitrió**: logo, PIN i QR centrats; PIN més gran; avís en la
  sala d'espera de l'alumnat.
- **Accessibilitat**: contrast 4,5:1 en els botons de resposta.
- **Biblioteca**: després d'importar s'oferix jugar i editar; «Només els meus
  qüestionaris» es recorda en la sessió.

### stage-2026.11.21-2

21-11-2026.

- **Mode autoritme** («Al seu ritme»): cada alumne avança sol; pantalles de
  l'alumne i de l'anfitrió, selector de mode en la sala, lectura en veu alta,
  mà alçada i Top 10 segons la casella de puntuacions.
- **Deures asíncrons**: enllaç, nom i codi de recuperació per a l'alumnat;
  crear, llistar, resultats i CSV per al professorat; data límit de fins a 30
  dies.

### stage-2026.11.21-1

21-11-2026.

- **Anfitrió i Solo**: ajuda «?» en les opcions, temps extra i opcions de
  partida en Solo, títol del qüestionari i opcions agrupades.

### stage-2026.11.20-1

20-11-2026.

- **Pregunta de correspondència** (feature 7, «aparellar»): editor, CSV, en
  directe, Solo, targetes, multijugador i exportacions (Moodle XML, GIFT, PDF,
  DOCX, ODT).
- **Solo**: pausar, reprendre i cancel·lar; «Tornar» a dalt a l'esquerra.
- **Portada**: en pantalles amples, botons en dues columnes.
- El text llarg ja no ix del seu requadre.

### stage-2026.11.18-3

18-11-2026.

- **Anfitrió**: sala d'espera, unió de l'alumnat i controls durant i després
  de la partida.

### stage-2026.11.18-2

18-11-2026.

- **Partida**: pausar i cancel·lar, avanç automàtic, temps per partida,
  ratxa d'encerts, opcions avançades i «Mostrar respostes».
- **Alumnat**: nom amb regles, 40 icones, noms aleatoris (llista valenciana,
  com a màxim dos canvis), eixida i abandonaments en la llista d'estat.
- **Pantalles**: amplada del contingut, sala de l'anfitrió i música traduïda.

### stage-2026.11.18-1

18-11-2026.

- **Importació** de GIFT, XML de Moodle i `.txt`, amb detecció del format.
- **Partida**: expulsar alumnat i deixar-lo tornar (#29); puntuacions entre
  preguntes; estat de les respostes en la sala.
- **Alumnat**: noms aleatoris; cerca de logs per `hostId` i `playerId`.
- **Targetes de repàs**: alçada adaptativa, contrast i opcions.

### stage-2026.11.17-1

17-11-2026.

- La portada inicia la sessió d'EduHoot amb el xip d'EduTicTac.
- **Biblioteca**: accions del qüestionari en icones amb ajuda emergent.
- **Targetes de repàs**: casella per al gir i gir compatible amb Chrome i
  Brave.

### stage-2026.11.14-1

14-11-2026.

- **Targetes de repàs** (propostes 20 i 25) amb gir i repàs de les no
  sabudes.
- **Lectura en veu alta** (proposta 13) i pantalla completa de la partida.
- Avís de prova de stage en la creació de qüestionaris; política de galetes
  enllaçada des del peu.

### stage-2026.11.13-1

13-11-2026.

- **CSP activada** (issue #20): fora els atributs `on…=` dels HTML.
- **Solo**: partida amb l'estructura de «Jugar a l'aula», compte arrere 3-2-1
  i barra de temps en mòbil.
- **No es permeten dos noms iguals** en la mateixa partida (#28).
- **Logs**: «Cargar más», filtre en triar el tag, botó «Ver» en la primera
  columna i enllaç amb les estadístiques.
- **Alumnat**: respostes ben alineades en PC i en mòbil amb imatge.
- Data i hora en el nom del CSV de preguntes (part de #30).

### stage-2026.11.12-1

12-11-2026.

- **Vue en totes les pantalles** (Subfase B): biblioteca, editor, Solo,
  multijugador, unió, sala de l'alumnat i panells d'administració.
- **Correccions**: segona reconnexió en la partida (#23), claus d'i18n de
  respostes lliures (#22), resposta curta i numèrica a l'aula (#24), ordre
  «Millor valorats» en multijugador.
- **Unió**: botó «Cancel·lar» en el modal del PIN i enllaç «Tornar».
- **Logs**: detall amb la pila; avís «Prova les novetats» en `/create/`.

### stage-2026.11.10-3

10-11-2026.

- **Logs**: filtre per tag, filtre per PIN corregit i cerca de text dins de
  `meta`.

### stage-2026.11.10-2

10-11-2026.

- La col·lecció `appLogs` es crea encara que Mongo no estiga a punt en
  arrancar.

### stage-2026.11.10-1

10-11-2026.

- **Logs persistents** amb visor per a l'administració (`/admin/logs`).
- Ja no es dupliquen jugadors en la pantalla de l'anfitrió en reconnexions
  sense token.

### stage-2026.11.09-1

09-11-2026. Primera etiqueta després de la 1.1.0.

- **Vue en l'anfitrió i en la partida de l'alumnat** (pilot i Subfase B).
- **Anfitrió**: enllaç «Tornar» a la biblioteca en acabar; temporitzador
  pintat en cada pregunta; es pot saltar la primera pregunta.
- Botons de la primera pregunta visibles per a l'alumnat.

## 1.1.0

La 1.1.0 va passar a producció amb el PR #19 (07-11-2026), sense etiqueta
`v1.1.0`. L'historial d'estes etiquetes no és lineal: `stage-2026.11.06-1` i
`stage-2026.11.07-4` es van fer en `main` (workflows de desplegament) i
s'unixen a la resta en `stage-2026.11.07-3`.

### stage-2026.11.07-3

07-11-2026. Versió 1.1.0, la que va passar a producció.

- Ajunta els canvis de desplegament de `main` (vore `stage-2026.11.07-4`).

### stage-2026.11.07-2

07-11-2026.

- El distintiu de stage es pot clicar; el xip amaga «Inici» en dev i stage.

### stage-2026.11.07-1

07-11-2026. Respecte a `stage-2026.11.04-3`:

- **Panell d'administració** integrat amb el xip EduTicTac/Authentik.
- **Informe CSV** amb el nom del qüestionari i l'hora, no només el PIN; noms
  de fitxer d'exportació acotats.

### stage-2026.11.07-4

07-11-2026, en `main`. Malgrat el número, és anterior a la `-1`.

- **Desplegament en producció controlat**: promoció de la imatge de stage
  desplegada, imatge anterior conservada fins a la pròxima promoció, estat
  del desplegament i l'etiqueta de stage ha d'estar en `main`.

### stage-2026.11.06-1

06-11-2026, en `main`.

- **Desplegament**: les partides en curs s'esgoten abans de desplegar, amb
  comprovació autenticada.

### stage-2026.11.04-3

04-11-2026.

- L'etiqueta de stage es mostra dins del distintiu «Entorn: stage».

### stage-2026.11.04-2

04-11-2026.

- L'etiqueta de stage es mostra en el peu (`/api/version`).

### stage-2026.11.04-1

04-11-2026.

- **Mode «a cegues»** (#5): la pregunta no s'envia als mòbils.
- **Enquestes** fora del total de preguntes a l'aula (#7) i distingides en
  el CSV d'informe (enquesta, parcial, incorrecta) (#6).
- **Creació**: idioma, llicència i descripció en el formulari (#11).

### stage-2026.11.02-3

02-11-2026.

- Límit de pujada de CSV configurable.

### stage-2026.11.02-2

02-11-2026.

- El *service worker* guarda els scripts nous de `/solo/` i `/create/`.

### stage-2026.11.02-1

02-11-2026.

- **Reorganització** de `create.js` i `solo.js` en mòduls (Subfase A), sense
  canvis visibles: cal provar la biblioteca, l'editor i Solo de dalt a baix.

### stage-2026.10.26-1

26-10-2026. Primera etiqueta després de la 1.0.13.

- **Reorganització del servidor** en `data/`, `services/`, `routes/` i
  `sockets/` (Subfase A), sense canvis visibles: cal provar tots els fluxos.
- **Desenvolupament**: `/dev/login` amb usuaris de prova i Authentik simulat
  en el Docker.
- **Distintiu de dev/stage** amb el nom de l'usuari.
- Selector d'idiomes unificat (`languages.js`); base de dades configurable
  (`MONGO_DB`); quizzes d'exemple per a stage.
