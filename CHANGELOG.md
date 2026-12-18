# Registre de canvis

## 2026-12-18 - Versió 5.7.10
- **Comunitat:**
	- Els missatges privats envien una notificació per correu electrònic per defecte.

## 2026-12-17 - Versió 5.7.9
- **Comunitat:**
	- Actualització a phpBB 3.3.20 i MediaEmbed 2.1.1.
	
## 2026-11-05 - Versió 5.7.8
- **Principal:**
	- Si no hi ha calendari d’advent per a l’any actual, no se’n mostra l’enllaç.

## 2026-10-21 - Versió 5.7.7
- **Comunitat:**
	- Actualització a phpBB 3.3.19.
	- Nova medalla.
- **Usuaris:**
	- Es corregeix la publicació a la comunitat de missatges fets per usuaris de fansubs.
- **Administració:**
	- Es corregeix la validació dels capítols amb números repetits.
- **Eines:**
	- Es normalitzen les extensions dels fitxers en processar-los (per si algun té l’extensió en majúscules).

## 2026-05-06 - Versió 5.7.6
- **Administració:**
	- Es valida que no hi hagi divisions amb números repetits.
	- Es valida que no hi hagi capítols amb números repetits dins de la mateixa divisió.
	- Es permet que els administradors de nivell màxim suprimeixin fitxers de les versions.

## 2026-04-30 - Versió 5.7.5
- **Comunitat:**
	- Actualització a phpBB 3.3.16.
	- Nova medalla.
	- Xat: Es corregeix que el tema del xat es mostrés amb un format erroni en entrar-hi.
- **Usuaris:**
	- Es corregeix el títol del camp de l’URL de YouTube de l’usuari (s’hi mostrava «Bluesky» en lloc de «YouTube»).
- **Administració:**
	- Es mostra el nom d’usuari de l’usuari públic del fansub a la fitxa del fansub.
	- Es valida que les imatges penjades siguin realment del tipus que correspon. Fins ara era possible penjar imatges en formats erronis canviant-ne l’extensió: ara ja no.
	- Es valida que els camps de títol localitzat, títol de cada divisió i nom del fansub no continguin caràcters no suportats.
- **Eines:**
	- Es processen els fitxers per ordre numèric invers, i no ordre alfabètic.
	- Es canvien a tipogràfics els apòstrofs dels scripts de conversió.

## 2026-04-22 - Versió 5.7.4
- **Catàleg:**
	- La cerca de text cerca que el títol contingui el text cercat, no que comenci pel text cercat.
- **Comunitat:**
	- Nova medalla.
	- Xat: Es corregeix el marge de la part inferior de la pàgina.
- **Serveis:**
	- En convertir un fitxer de format, es comprova abans que l’extensió sigui .mp4.
- **Administració:**
	- Es fan canvis menors a les consultes per a incrementar-ne el rendiment i s’afegeix un nou índex a la base de dades.

## 2026-04-12 - Versió 5.7.3
- **Comunitat:**
	- Xat: S’implementa una cua de missatges pendents d’enviar per a quan la connexió és dolenta.
	- Xat: Es corregeix que, en cas de connexió dolenta i enviar un missatge per duplicat, la resposta no incloïa mai el missatge enviat.
- **Administració:**
	- Es corregeix que les caixes d’ajuda no mostressin correctament els salts de línia.

## 2026-03-04 - Versió 5.7.2
- **Administració:**
	- S’impedeix esborrar fitxers ja publicats.

## 2026-02-25 - Versió 5.7.1
- **Comunitat:**
	- Es corregeix un error que feia que alguns enllaços no s’obrissin en una finestra nova.
	- Ara es mostra també el rang normal dels moderadors a banda del rang especial.
	- Xat: Es manté correctament el format en definir el tema del xat.
	- Xat: Es poden llançar daus amb menys de 2 cares.
- **API:**
	- Si la consulta de les pàgines al servidor remot falla, no es compta la visualització.

## 2026-02-01 - Versió 5.7.0
- **Catàleg:**
	- S’afegeix un botó a les fitxes per a veure tot el contingut de cada fansub.
- **Comunitat:**
	- S’elimina el perfil d’usuari de la comunitat i ara se n’editen tots els camps al perfil d’usuari del portal principal.
	- Es reorganitzen i canvien de nom parts del tauler de control de l’usuari.
	- Xat: En enviar imatges o mitjans incrustats, no es perd el desplaçament.
	- Xat: Es desen les preferències de color i so al perfil d’usuari i, per tant, se sincronitzen entre dispositius.
	- Xat: Es crea un sistema per a evitar que, en casos de problemes de connexió, es dupliquin els missatges.
	- Xat: Si hi ha problemes de connexió, es mostra un missatge informatiu sobre el camp de text.
	- Xat: Quan algú edita un missatge, als usuaris que han rebut d’edició se’ls marca el missatge com a «Editat».
	- Xat: En editar un missatge, es posa automàticament el focus al camp d’edició.
	- Xat: En editar un missatge, no es veu el codi de format del color.
- **Administració:**
	- En crear one-shots, es defineix per defecte el nombre de capítols a 1.
	- Es corregeix un error de JavaScript a la pantalla d’inici de sessió.
- **Usuaris:**
	- Es mostren els camps del perfil de la comunitat a la pàgina d’usuari.
	- Es poden editar els camps del perfil de la comunitat a l’edició del perfil d’usuari.
- **Serveis:**
	- Es corregeix l’enviament de correus i s’envien correus també quan un enllaç esdevé duplicat.
- **API:**
	- En afegir un enllaç nou, es verifica que no hi hagi altres fitxers amb aquell mateix enllaç i es retorna un error indicant-ho.

## 2026-01-23 - Versió 5.6.7
- **Catàleg:**
	- Se soluciona una cadena de text errònia en marcar com a vist (gràcies @rogerlopez13).
- **Comunitat:**
	- Noves imatges per als rangs d’usuari.
- **Administració:**
	- Es verifiquen els enllaços de totes les obres llevat de les llicenciades.
	- Es corregeix un error que feia que, en esborrar una divisió, es perdés l’atribut «real».
- **Serveis:**
	- Nou servei per a generar només les miniatures inexistents.
- **API:**
	- Es retornen els enllaços de totes les obres llevat de les llicenciades.

## 2026-01-14 - Versió 5.6.6
- **Principal:**
	- S’amaga el calendari d’advent al portal de hentai.
- **Usuaris:**
	- El resum anual passa a estar disponible fins al 15 de gener i inclou tot l’any anterior sencer.
	- El resum anual exclou del recompte els continguts oberts però sense cap segon ni pàgina visualitzats.
- **Administració:**
	- Es corregeix un error de validació que feia impossible desar les sèries amb divisions amb numeració decimal.

## 2025-12-17 - Versió 5.6.5
- **Usuaris:**
	- Es canvia el càlcul del resum anual perquè inclogui tot el contingut, no només el que ha comptat com a visualització completa.
	- Es corregeix una cadena de text errònia.
- **Administració:**
	- Es canvia el camp «Usuaris visualitzadors» de l’apartat d’estadístiques per «Usuaris actius el darrer any» (amb una visualització iniciada com a mínim).

## 2025-12-17 - Versió 5.6.4
- **General:**
	- Es corregeix que les recomanacions no es regeneressin.
	- Es corregeix la documentació d’un paràmetre al procés d’instal·lació.
- **Usuaris:**
	- S’afegeix un nou resum anual de l’activitat de l’usuari, amb l’opció de baixar-ne una imatge per a compartir-la.
- **Catàleg:**
	- S’afegeix un enllaç al resum anual durant les dates en què està disponible.
- **Comunitat:**
	- L’API permet obtenir dades per al resum anual.

## 2025-12-11 - Versió 5.6.3
- **Administració:**
	- Amb l’objectiu de limitar la pèrdua d’estadístiques, no es permet l’eliminació de sèries ni versions, excepte que no tinguin cap versió o fitxer, respectivament.
	- Es crea un nou rol de superadministrador que es pot saltar aquests requisits.
	- Es generen les imatges de previsualització a xarxes socials també per a les versions sense publicar, per a evitar problemes amb la memòria cau de les xarxes.
	- Es generen o actualitzen les fitxes al fòrum de la comunitat indicant si l’obra està retirada o no. En el primer cas, es bloquen.
	- Es corregeix el missatge d’error que comprova que els capítols no comencin per «Capítol» o «Episodi» si es mostra el número dels capítols perquè només s’apliqui quan cal.
	- Es corregeix la pujada d’imatges de notícies manuals de Fansubs.cat.
	- L’apartat de «Conversions pendents» ja no mostra el contingut llicenciat.
- **Catàleg:**
	- Es corregeix un warning en obtenir les dades de reproducció.
- **Comunitat:**
	- L’API permet blocar temes (per a obres retirades).	

## 2025-12-08 - Versió 5.6.2
- **Administració:**
	- Es permet marcar sèries existents com a completament llicenciades. Això fa que, com que no s’esborren, no se’n perdin les estadístiques.
- **Catàleg:**
	- Les sèries llicenciades són accessibles (sols via URL), mostren un missatge més explicatiu i mantenen les dades bàsiques.

## 2025-12-02 - Versió 5.6.1
- **Catàleg:**
	- Se soluciona que l’enllaç de reproducció compartida fallés al Firefox (a causa d’un error de bloqueig de la reproducció automàtica).
	- S’amaguen els números de pàgina en mangues en format tira vertical, perquè no són un clar indicatiu del progrés. Es mantenen si l’usuari tria manualment «Tira vertical» al mode de visualització d’un manga paginat.
	- En carregar un manga en format tira vertical, es mostra el percentatge de càrrega en lloc del nombre de pàgines.
	- Se soluciona que algunes finestres modals no es mostressin amb el reproductor a pantalla completa.
	- Es corregeix que els botons del reproductor apareguessin en un ordre diferent en enllaços incrustats.
	- No es mostra el botó de reproducció compartida en enllaços incrustats.

## 2025-11-26 - Versió 5.6.0
- **General:**
	- S’han actualitzat les biblioteques a les darreres versions disponibles.
	- Els fansubs poden enllaçar també als seus perfils de Facebook, Instagram, Linktree, Telegram, Threads i YouTube.
- **Catàleg:**
	- Nou botó per a fer captures de pantalla dels vídeos i del manga.
	- Nova opció per a posar la velocitat de reproducció a 1,75x i 2x.
	- Ja no cal fer clic contínuament per a canviar de velocitat: hi ha un submenú nou.
	- Nova funcionalitat per a mirar vídeos en sincronia amb algú altre.
	- Nou botó per a canviar l’amplada màxima de les imatges del manga (si són més grosses).
	- Es millora la navegació amb teclat pel manga.
	- Es permet desplaçar-se pel manga en format tira llarga (i pel manga amb amplada maximitzada) arrossegant amb el ratolí.
	- S’afegeix un missatge en fer clic dret sobre el reproductor de vídeo o lector de manga indicant com baixar els fitxers del fansub original.
	- Es mostra un missatge informatiu a sobre dels comentaris si els fansubs estan inactius o no tenen accés al web.
	- S’ordenen els elements de «Continua mirant» (fins ara apareixien sense un ordre definit, ara primer per capítols nous o en progrés, i després alfabèticament).
- **Notícies:**
	- S’afegeix un nou mètode d’obtenció mitjançant l’API de Blogger, la qual cosa permet tornar a disposar de les notícies de Lluna Plena no Fansub.
- **Usuaris:**
	- S’impedeix el registre d’usuaris amb el sufix « (fansub)», perquè està reservat a ús intern.
- **Administració:**
	- El títol del capítol a les versions amb capítol únic (one-shots i films) per defecte es copia automàticament del títol de la sèrie.
	- Es corregeix l’estil visual del camp de posició al formulari d’edició de calendaris d’advent.
	- Es corregeix l’enllaç al portal de manga.

## 2025-11-12 - Versió 5.5.9
- **General:**
	- Es permet fer servir altres separadors de decimals en altres llengües.
- **Catàleg:**
	- Els capítols de temporades «no reals» no es tenen en compte a l’hora de mostrar sèries a «Continua mirant».
- **API:**
	- Se soluciona un error que impedia llegir manga via API.

## 2025-11-12 - Versió 5.5.8
- **Comunitat:**
	- Nou BBcode per a formatar text ratllat.
	- Els dies especials, la comunitat també funcionarà com la resta del portal.
- **Usuaris:**
	- En iniciar la sessió, es redirigeix l’usuari al portal del qual provenia.
	- Es mou el pronom al perfil general (fins ara només era editable a la comunitat) i es demana en registrar-se al web.
	- Es corregeix que no s’informés d’alguns errors en canviar el nom d’usuari al formulari d’edició del perfil.

## 2025-11-09 - Versió 5.5.7
- **General:**
	- S’afegeixen dos paquets que mancaven a la documentació d’instal·lació.
	- Es permet restaurar el funcionament antic de funcionar amb el manga en un directori local, en funció de la configuració de la instal·lació.
	- Canvis menors en cadenes de text.
- **Administració:**
	- Es corregeixen els valors per defecte del formulari en afegir un fansub nou.
	- Es corregeix que el nom de la primera divisió no canviés automàticament en importar de MyAnimeList.
- **Catàleg:**
	- Es corregeix que sovint, el reproductor de MEGA mostrés un error tan sols començar el capítol en navegadors Chromium.

## 2025-11-06 - Versió 5.5.6
- **General:**
	- S’afegeix una traducció a l’anglès de les cadenes del portal.
- **Administració:**
	- Es corregeixen dues cadenes que no es mostraven correctament.

## 2025-11-05 - Versió 5.5.5
- **General:**
	- Es reanomena internament «community» a «external_link» per a evitar confusions.
- **Administració:**
	- Es corregeix una cadena que no apareixia correctament.
	- Es canvien les «x» per «×» on correspon.

## 2025-10-30 - Versió 5.5.4
- **Catàleg:**
	- Es corregeix que els enllaços antics del domini accioreal.fansubs.cat no redirigissin a imatgesreal.fansubs.cat.
- **Comunitat:**
	- S’afegeix l’eina d’ordenació de cançons per als concursos de cançons de la comunitat.
	- Es clarifiquen els missatges de desconnexió per inactivitat i connexió perduda.
	- Es corregeix un error que es produïa en enviar un missatge massa llarg.
- **Administració:**
	- Es corregeix l’error que feia que no s’eliminés la imatge d’un enllaç.
	- S’han mogut totes les cadenes de text del tauler d’administració al fitxer de localització (restava pendent d’ençà de la versió 5.3.0).
	- S’han corregit errors menors que no afectaven el funcionament del portal.

## 2025-09-24 - Versió 5.5.3
- **Catàleg:**
	- En deixar un comentari, s’indica que s’hi apliquen les normes de la comunitat.
- **Comunitat:**
	- S’afegeixen imatges als rangs d’usuari.

## 2025-08-29 - Versió 5.5.2
- **General:**
	- Es permet especificar títols alternatius en català a les fitxes de les versions. En cercar, aquest camp també es té en compte.
- **Administració:**
	- S’afegeix el camp «Títols alternatius» i les comprovacions corresponents a la fitxa de la versió.
	- Es corregeix la mida de la icona d’enllaços a la llista d’extres.

## 2025-08-17 - Versió 5.5.1
- **Catàleg:**
	- Es desactiva el marcatge automàtic com a espòiler en introduir certes paraules als comentaris.
- **Comunitat:**
	- Es corregeix que en citar un missatge, l’autor del comentari fos el del missatge citat, i que la cita no es mostrés correctament.

## 2025-08-12 - Versió 5.5.0
- **General:**
	- S’han actualitzat les biblioteques a les darreres versions disponibles.
	- S’ha actualitzat a FontAwesome 7, per la qual cosa algunes icones són lleugerament diferents.

## 2025-08-11 - Versió 5.4.5
- **Catàleg:**
	- Es corregeix la consulta de «Continua mirant» perquè excloia alguns continguts amb fitxers no vistos.
- **Eines:**
	- Es canvia el processament de la importació de fitxers perquè s’importin d’un en un (de més recent a més antic).

## 2025-07-02 - Versió 5.4.4
- **Catàleg:**
	- Es canvia el missatge d’error que es mostra quan no es pot carregar un vídeo per a indicar que és possible que es tracti d’un blocatge de la xarxa.
- **Comunitat:**
	- S’implementen les opcions d’expulsar algú del xat i de fer qüestions a l’atzar als usuaris.
- **Administració:**
	- Es corregeix que la comprovació de «slugs» duplicats inclogui només els del mateix tipus de contingut.

## 2025-06-07 - Versió 5.4.3
- **Comunitat:**
	- S’augmenta el temps de desconnexió per inactivitat al xat de 5 a 15 minuts.
	- Es corregeix que els missatges fets citant un altre missatge no se sincronitzessin com a comentaris a les fitxes.
	- S’afegeix un missatge descriptiu per als bots.
- **Administració:**
	- Es permet desactivar administradors per a impedir-los fer accions.
	- Es corregeix un error en crear una versió nova amb contingut extra.
	- Es clarifica que la sinopsi no pot estar mai en anglès.

## 2025-05-17 - Versió 5.4.2
- **General:**
	- S’afegeixen la comunitat, les notícies i els fansubs a la capçalera per a un accés més fàcil.
- **Comunitat:**
	- Els usuaris del xat possiblement desconnectats s’enfosqueixen.
	- Es processen correctament les cometes dobles en crear comentaris a sèries.
- **Administració:**
	- Es corregeix un error que impedia crear fansubs nous.

## 2025-05-12 - Versió 5.4.1
- **Principal:**
	- Es corregeix un error al codi que impedia rebre correus a la pàgina «Contacta amb nosaltres».
- **Catàleg:**
	- Es corregeix que, a la previsualització per a xarxes, es mostri el nombre de capítols en lloc del de volums.
	- Es mostra sempre l’enllaç al tema de la comunitat, fins i tot quan no hi ha comentaris.
- **Comunitat:**
	- Es canvia el disseny de les opcions del xat (emoticones, format i estat de connexió).
	- Els usuaris es desconnecten després de 4 hores en lloc d’1.
	- En emoticones, no se suggereix res fins que hi ha un caràcter escrit (soluciona el problema del menú que apareix en escriure només dos punts).
	- S’afegeixen dreceres de teclat per a opcions de format.
	- Noves medalles de Sant Jordi i llançament.
- **Administració:**
	- En crear una nova versió, el tema de la comunitat es crea amb la data de publicació en lloc de la de creació.

## 2025-04-23 - Versió 5.4.0
- **General:**
	- Es crea un nou paràmetre de configuració per a permetre desactivar el servidor de streaming puntualment.
	- Es crea un nou paràmetre de configuració que permet definir un missatge perquè es mostri a la capçalera de recomanacions.
- **Comunitat:**
	- Versió inicial. Espai de debat entre usuaris partint del codi del phpBB 3.3.15.
- **Administració:**
	- En afegir, respondre o eliminar un comentari, es crea, respon o elimina el missatge corresponent a la comunitat.
	- En afegir o editar una versió, es crea o edita el tema corresponent a la comunitat.
	- En afegir, editar o eliminar un fansub, es crea, edita o elimina l’usuari corresponent a la comunitat.
	- S’afegeix un enllaç a la comunitat.
- **Principal:**
	- S’afegeix un enllaç a la comunitat.
- **Catàleg:**
	- Es corregeix que no es veiessin els comentaris dels fansubs que no eren respostes.
	- En afegir un comentari, es crea el missatge corresponent a la comunitat.
	- S’afegeix un enllaç a la comunitat per a veure-hi la discussió completa.
- **Usuaris:**
	- No es permet la creació de nous usuaris amb una adreça electrònica al nom d’usuari.
	- No es permet la creació de nous usuaris amb emojis al nom d’usuari.
	- En crear, canviar o eliminar el perfil d’un usuari, es crea, canvia o elimina l’usuari corresponent a la comunitat.
- **Serveis:**
	- Es publiquen les novetats al xat de la comunitat.

## 2025-03-04 - Versió 5.3.2
- **General:**
	- Es corregeix que l’enllaç del menú per a iniciar sessió la tanqués.
- **Administració:**
	- S’afegeix una confirmació quan es canvia el tipus de lectura d’un manga.
	- Es canvia el servei d’avatars aleatoris perquè l’anterior donava errors.
	- Es corregeixen errors en el codi quan s’eliminava un compte remot.
	- Es corregeix que en una versió, un capítol nou s’afegís a l’element erroni.
- **Serveis:**
	- Es canvien els serveis d’obtenció d’enllaços de MEGA per a evitar un nou comportament de MegaCMD que impedia exportar els enllaços ja existents.
	- Les publicacions a Bluesky esmenten corectament els comptes dels fansubs que en tenen.
	- Es corregeix el text «Altres» a les notificacions mensuals del Telegram.

## 2025-01-23 - Versió 5.3.1
- **Catàleg:**
	- Es corregeix que els continguts d’imatge real es mostressin com a «Anime» a l’autocompletat.
- **Administració:**
	- Es corregeix l’error en accedir a la llista de notícies.
	- S’afegeix l’enllaç de Bluesky a la llista de fansubs.
- **Serveis:**
	- Els missatges de Bluesky esmenten correctament els fansubs que tenen perfil a Bluesky.

## 2025-01-17 - Versió 5.3.0
- **General:**
	- S’ha canviat l’estructura interna de directoris i ara tot el sistema s’allotja a /srv/fansubscat/
	- S’han unificat els diferents fitxers de configuració en un de sol.
	- S‘han actualitzat els gèneres de MyAnimeList.
	- Es canvia el funcionament de sèries i versions movent diversos camps a les versions.
	- Els fansubs poden enllaçar al seu Bluesky.
	- S’han mogut totes les cadenes de text a un fitxer perquè sigui possible utilitzar el codi de Fansubs.cat per a altres portals en altres llengües (resta pendent el tauler d’administració).
	- S’ha documentat el procés d’instal·lació del codi en un servidor partint de zero.
- **Catàleg:**
	- Es canvia el format dels URLs perquè incloguin el nom del fansub i puguin canviar segons la versió.
	- En canviar de pestanya de versió en una sèrie, també canvia el títol, portada, imatge de fons i sinopsi, si aquella versió les té diferents.
	- Als apartats del web que no mostren versions concretes, es mostra el títol, portada i sinopsi de la versió marcada com a principal.
	- Els resultats de la cerca mostren el nombre d’elements resultant.
	- Les imatges de previsualització a les xarxes socials passen a mostrar el logo i nom del fansub en lloc de l’estat de les diferents versions.
	- S’afegeix un enllaç a la pàgina d’estat dels servidors al peu del web.
	- Es pot enllaçar a divisions concretes.
	- Es corregeix que les pàgines d’incrustació no informessin bé els atributs socials.
- **Administració:**
	- S’afegeix una opció per a veure un resum de les darreres visualitzacions i comentaris a la pàgina principal.
	- La fitxa de sèrie passa a ser més genèrica i se’n mou el títol, la sinopsi i les imatges a la versió.
	- S’unifica la nomenclatura «temporada»/«volum» en «divisió».
	- Es pot afegir immediatament un capítol a la sèrie sense sortir de la pàgina de la versió.
	- Es permet importar puntuació, portada i sinopsi de MyDramaList.
	- La majoria dels camps passen a tenir una ajuda integrada que n’explica els detalls i el funcionament.
	- Si algú ha editat la fitxa mentre algú altre l’estava editant, es mostra un error i no es trepitgen els canvis.
	- Es pot canviar la versió principal d’una sèrie a la seva fitxa.
	- En afegir un contingut relacionat, apareix una finestra per a cercar-lo en lloc de fer servir un combo.
	- Les divisions a la pàgina d’edició de la versió es poden plegar i desplegar.
	- S’incorporen moltes validacions addicionals a l’hora de desar les fitxes.
	- S’unifica la manera de mostrar els títols dels capítols entre les diferents seccions del portal.
	- Les sèries sense versions i les versions sense enllaços es mostren en gris.
	- Els fansubs inactius es mostren en gris.
	- En afegir una versió i seleccionar una sèrie, es mostren primer les sèries sense cap versió.
	- Els enllaços de la versió no mostren la variant si només n’hi ha una.
	- S’elimina el camp «logo» dels fansubs (no s’utilitzava).
	- S’elimina l’apartat «Servidors d’emmagatzematge» que permetia consultar-ne l’estat (l’API externa moltes vegades no funciona).
	- Si s‘elimina un administrador, se’l desconnecta a la següent petició.
	- Els comentaris de la versió tenen el mateix format que a «Darrers comentaris».
	- Si no hi ha cap administrador donat d’alta, es permet un autoregistre (per a instal·lacions noves).
	- La pantalla d’error és més bonica.
- **Serveis:**
	- Nou servei (manual) per a sincronitzar els títols amb MyAnimeList.
	- Nou servei per a generar les cadenes de llengua per al JavaScript.
	- Els missatges de Bluesky ara es fan mencionant els fansubs si tenen perfil a Bluesky.

## 2025-01-03 - Versió 5.2.13
- **General:**
	- Es corregeix que el portal de hentai mostrés el fons del portal normal en alguns casos.

## 2024-12-14 - Versió 5.2.12
- **General:**
	- S’actualitza la generació de les imatges de fons del portal.
- **Administració:**
	- Es permet generar imatges de «Continguts més populars» d’un fansub en concret.
	- Es corregeix la validació dels enllaços a les fitxes de les versions perquè no doni problemes amb els espais a imatge real.
	- Es corregeix que no es poguessin pujar imatges del calendari d’advent de 1080x1920px.

## 2024-11-18 - Versió 5.2.11
- **General:**
	- S’afegeixen recursos gràfics utilitzats en publicacions a xarxes socials.
- **Catàleg:**
	- A les fitxes, no es mostren mai més capítols completats que el total que n’hi ha.
	- Les redireccions de «slugs» antics es fan depenent del tipus de sèrie, i es permet redirigir al portal de hentai o al normal.
- **Administració:**
	- En pujar capítols a una versió i desar-la, s’aplica el mateix «timestamp» a tot (això fa que s’agrupin sempre els capítols correctament).
	- El total de capítols en desar es compta excloent els films enllaçats (impedia desar fitxes completades).

## 2024-09-11 - Versió 5.2.10
- **Catàleg:**
	- S’agrupen els elements de «Darrers capítols publicats» si s’han publicat amb menys de 30 minuts de diferència.
	- Es corregeix que es mostressin zero resultats de cerca als catàlegs on no es pot filtrar per doblat/subtitulat.

## 2024-09-09 - Versió 5.2.9
- **Catàleg:**
	- Es permet filtrar l’anime per contingut doblat o subtitulat.
- **Administració:**
	- L’apartat «Continguts més populars» ara mostra per defecte els del teu fansub (com a la resta de pàgines d’estadístiques).
	- Es corregeix el títol de «Conversions pendents».

## 2024-09-04 - Versió 5.2.8
- **Administració:**
	- S’augmenta i verifica la llargada màxima dels títols de capítols de 200 a 500 caràcters.
	- S’afegeix el nou apartat «Conversions pendents».

## 2024-08-27 - Versió 5.2.7
- **Principal:**
	- A l’apartat de fansubs del portal de hentai, s’amaga la categoria d’imatge real (no existeix en hentai).
- **Catàleg:**
	- S’ordenen els elements igualats en ordre a la categoria «Més populars» per total consumit en lloc d’alfabèticament.
- **Administració:**
	- S’ordenen els elements igualats en ordre a l’apartat «Continguts més populars» per total consumit en lloc d’alfabèticament.
- **Serveis:**
	- Es generen 5 recomanacions setmanals per al manga hentai en lloc de 10 (permet un millor funcionament donada la poca quantitat de manga hentai).

## 2024-08-18 - Versió 5.2.6
- **Catàleg:**
	- Al lector de manga paginat, es força automàticament la càrrega de les imatges de la pàgina anterior i següent (en alguns casos no es carregaven fins que s’arribava a la pàgina corresponent).

## 2024-08-16 - Versió 5.2.5
- **Catàleg:**
	- S’amaguen els comentaris dels usuaris amb un «shadowban» excepte per a ells mateixos.
- **Administració:**
	- Es permet consultar el detall de versions i carpetes que fan servir cada compte remot.
	- L’ordenació del selector de comptes remots a les versions és per ordre numèric natural.
	- S’afegeix un camp «espòiler» a la llista de comentaris.
	- Els comentaris d’usuaris amb un «shadowban» es mostren en gris.

## 2024-08-13 - Versió 5.2.4
- **Catàleg:**
	- A la fitxa de la sèrie, es mostra preseleccionada la primera temporada amb algun capítol no vist.
- **Administració:**
	- En canviar el nom d’una sèrie, si la primera temporada té el mateix nom, també es canvia automàticament.
	- Es mou el camp «Mostra els números dels capítols» de la sèrie a la versió.
	- Es reorganitzen els camps dels formularis.
	- S’afegeix un advertiment quan es tria que una sèrie té parts llicenciades.
	- Per defecte, les versions agafen el títol de la descripció informativa de la sèrie, si no en tenen.
	- S’afegeix una icona d’ajuda per al camp de títol de la temporada/volum.
- **API:**
	- Es corregeixen els errors en dues consultes.

## 2024-08-12 - Versió 5.2.3
- **Catàleg:**
	- Les sèries ja no mostren «En emissió» o «En publicació», sinó el nombre de capítols previst.
- **Administració:**
	- Les finestres modals amb ajuda en alguns camps s’han estandarditzat i se n’ha corregit el disseny.
	- Els comptes remots mostren l’espai utilitzat.
	- S’elimina el camp que enllaçava amb Tadaima.cat.
	- S’elimina el camp «En emissió/publicació».
	- Es canvien els camps «Recomanable» i «Recomana sempre» per un únic desplegable.
- **API:**
	- Els mangues es consideren en publicació o finalitzats depenent de si tenen alguna versió en procés o no.
- **Serveis:**
	- S’implementa un nou servei que comprova l’espai disponible a tots els comptes remots.
	- Es corregeix un error introduït a l’obtenció d’enllaços en eliminar el camp «durada» de les sèries.

## 2024-08-11 - Versió 5.2.2
- **General:**
	- S’informa de les consultes a base de dades que són lentes.
- **Administració:**
	- Es corregeix la validació de versió completada (no comptava correctament el nombre de fitxers penjats).
	- Es corregeix que la icona de tancament de les finestres modals no es mostrés a la dreta.
	- Es millora l’ajuda al camp «Nombre de capítols» de les temporades.
	- Es modifica el sistema de comptes remots perquè informi de l’emmagatzematge disponible (WIP) i s’hi afegeix ajuda als camps.
	- Es mouen els camps «resolució per defecte» i «durada per defecte» de la versió i sèrie (respectivament) a les carpetes remotes.

## 2024-06-22 - Versió 5.2.1
- **Catàleg:**
	- S’afegeix la portada de la sèrie a la llista de darrers comentaris.
	- Es mostren les respostes dels fansubs a la llista de darrers comentaris.
- **Usuaris:**
	- Es mostren els totals basant-se en el camp «vist/llegit», no en el total de temps visualitzat.
	- Se separen les estadístiques del portal normal i del hentai.

## 2024-06-22 - Versió 5.2.0
- **Catàleg:**
	- Els comentaris desen el darrer capítol vist per l’usuari i permeten indicar si hi ha espòilers.
	- Els darrers comentaris són visibles a la pàgina principal del catàleg.
	- Les respostes dels fansubs també s’oculten correctament quan hi ha comentaris ocults.
	- Els avatars dels comentaris es mostren de la mida correcta quan encara no s’han carregat.
	- S’indica que l’extensió de manga està disponible també per al Mihon.
	- Es canvien alguns missatges a l’usuari perquè siguin genèrics en lloc de contenir el nom del portal.
- **Usuaris:**
	- Els correus del portal de hentai indiquen que el compte és compartit amb el web principal.
- **Administració:**
	- Es corregeix el text «Edició versions de manga» a «Edició de versions de manga».

## 2024-06-10 - Versió 5.1.10
- **Catàleg:**
	- Es corregeix que les antigues URLs de sèries hentai redirigissin per error a un domini inexistent.
- **Usuaris:**
	- Es permet canviar el nom d’usuari (sempre que no el faci servir algú altre).
- **Administració:**
	- Es canvien les icones del porta-retalls.
- **Eines:**
	- Els darrers capítols penjats es processen abans que els antics.

## 2024-05-12 - Versió 5.1.9
- **Administració:**
	- S’afegeix una validació per a enllaços de MEGA erronis als camps de baixada de fitxers originals.
- **Catàleg:**
	- Es corregeix que els OVAs sense temporada apareguin sempre per davant de capítols normals a «Continua mirant».
- **Serveis:**
	- Es corregeix un error que feia que alguns registres no escrivissin correctament el nom del fitxer.

## 2024-05-10 - Versió 5.1.8
- **Administració:**
	- Es poden veure les valoracions i comentaris a la llista de versions i la llista de comentaris a les estadístiques de la versió.

## 2024-05-10 - Versió 5.1.7
- **Administració:**
	- Es permet als fansubs respondre comentaris.
- **Catàleg:**
	- Es mostren les respostes a comentaris per part dels fansubs.
- **Serveis:**
	- Es corregeix un error en enviar missatges a Telegram amb el caràcter «_».

## 2024-05-06 - Versió 5.1.6
- **Administració:**
	- Es permet pujar fitxers de fins a 500 MiB.

## 2024-05-04 - Versió 5.1.5
- **General:**
	- Es passa a utilitzar enviament de correus mitjançant SMTP via PHPMailer.

## 2024-04-27 - Versió 5.1.4
- **General:**
	- S’afegeixen robots que es comporten malament a robots.txt per a impedir-ne la indexació.
- **Catàleg:**
	- Se soluciona un error pel qual se sumaven les estadístiques de temps de visualització d’usuaris anònims entre ells.

## 2024-04-27 - Versió 5.1.3
- **Catàleg:**
	- Es comprova que el navegador té els beacons activats abans d’utilitzar-los, i si no els hi té, s’utilitza una petició Ajax.

## 2024-04-26 - Versió 5.1.2
- **General:**
	- Es redueixen els llums de Nadal al portal de Hentai.cat per a evitar que es vegin malament sobre el logo en ser diferent a Fansubs.cat.
- **Catàleg:**
	- Les visualitzacions de hentai es consideren vàlides quan se n’ha vist un 50% i no un 80% com al contingut general.
- **Serveis:**
	- Es permet utilitzar un altre host de Mastodon per a Hentai.cat.

## 2024-04-23 - Versió 5.1.1
- **Administració:**
	- Es canvia l’avís de canvi d’identificador per a fer-lo més destacable.
	- S’identifiquen els elements hentai amb un color vermell fosc.

## 2024-04-23 - Versió 5.1.0
- **General:**
	- Se separen els webs en dos dominis: Fansubs.cat i Hentai.cat (material per a adults).
	- Es canvia la CDN de FontAwesome perquè darrerament hi ha hagut problemes amb la càrrega d’icones.
- **Administració:**
	- S’afegeix un nou camp als fansubs que indica si fan hentai o no. S’utilitza per a excloure’ls de les llistes de fansubs i filtrar-ne les notícies.
- **Eines:**
	- Es crea un script per a la generació dels fons de pàgina a partir de les caràtules.

## 2024-04-09 - Versió 5.0.14
- **General:**
	- S’han actualitzat les biblioteques a les darreres versions disponibles.
- **Principal:**
	- La icona de Bluesky ara és la correcta.

## 2024-04-06 - Versió 5.0.13
- **Catàleg:**
	- Les visualitzacions dels usuaris es consideren completades a nivell estadístic quan se n’ha vist un 80% i no un 85% com fins ara.

## 2024-03-12 - Versió 5.0.12
- **Catàleg:**
	- Es canvia «Mangues serialitzats completats» per «Mangues completats» als títols de les seccions.
- **Administració:**
	- Es permet pujar fitxers CBR (format RAR).
	- Es corregeix un error en el format d’imatge dels logos dels fansubs.
- **Serveis:**
	- Els tweets d’imatge real esmenten «imatge real» i no «acció real».

## 2024-01-26 - Versió 5.0.11
- **Catàleg:**
	- Se separa l’apartat «Completats fa poc temps» en dos: serialitzats i films/one-shots.
	- L’opció «Fitxa a l’atzar» ara té en compte les preferències de l’usuari (llista negra, sèries cancel·lades, etc.)
	- Es mostra l’opció de valorar una versió als usuaris anònims, convidant-los a registrar-se (com ja es fa amb els comentaris).
- **Administració:**
	- S’afegeixen a les estadístiques el total d’usuaris (i els que ha visualitzat alguna cosa), comentaris i valoracions positives i negatives.

## 2024-01-24 - Versió 5.0.10
- **Catàleg:**
	- S’ha solucionat que l’últim capítol visualitzat no es desés correctament en el cas de sèries que reinicien la numeració a cada temporada.
	- S’ha corregit que, en alguns casos, tot i tenir correctament desat l’últim capítol visualitzat, no es mostrés el següent a «Continua mirant».
	- S’afegeix l’atribut «title» a algunes icones que no el tenien.

## 2024-01-04 - Versió 5.0.9
- **General:**
	- El missatge d’avís (incloent el del dia dels Sants Innocents) es mostra correctament per sobre de la capçalera de les sèries.
- **Administració:**
	- S’impedeix que administradors assignats a un fansub concret creïn notícies en nom de Fansubs.cat o altres fansubs.
	- S’afegeix una validació de format a les carpetes de MEGA.
	- Es permet veure els darrers comentaris deixats pels usuaris.
- **Catàleg:**
	- Es permet als usuaris deixar comentaris a les fitxes de cada sèrie.
	- A la selecció de millors de l’any es mostren les sèries creades enguany, no emeses enguany.
	- Si un usuari fa anys el mateix dia que una selecció especial, també se li mostra el missatge de felicitació.
	- Se soluciona que una icona del portal no es mostrés correctament el dia dels Sants Innocents.
- **Usuaris:**
	- S’afegeixen les valoracions i els comentaris a les estadístiques.
- **Eines:**
	- S’importen com a ja comprimits els fitxers antics amb el títol «Recompressió per a anime.fansubs.cat».

## 2023-12-27 - Versió 5.0.8
- **Administració:**
	- S’afegeixen validacions addicionals i elements d’ajuda a alguns camps dels formularis.
	- Es canvien els processaments de fitxers a simplement «Desa els originals» i «No desis els originals».
	- Les novel·les lleugeres s’importen correctament com a tals de MyAnimeList.
	- S’importa l’estat «En emissió/publicació» de MyAnimeList.
	- El camp de baixades del fansub ara és obligatori.
	- Per defecte, les versions són recomanables.
- **Serveis:**
	- El processament de fitxers ja no depèn de la versió: si és un fitxer generat per a Fansubs.cat, s’importa tal qual; si no, es recomprimeix del tot.

## 2023-12-10 - Versió 5.0.7
- **General:**
	- Els llums de Nadal s’encenen el 5 de desembre i s’apaguen el 6 de gener.
- **Catàleg:**
	- Es crea un nou sistema de redireccions d’URLs per a URLs antigues que hagin canviat.
	- Petit canvi visual a la fitxa d’una sèrie que la fa més natural quan hi ha moltes etiquetes.
- **Administració:**
	- Es restableix correctament el funcionament dels camps de pujada de fitxers quan hi ha un error de validació.
	- Es canvia el selector de «Processament de fitxers per defecte» al camp dels usuaris perquè sigui igual que el de la versió.
	- S’aplica el valor del camp «Processament de fitxers per defecte» de l’usuari en crear una versió nova.

## 2023-12-03 - Versió 5.0.6
- **Advent:**
	- Petits canvis visuals al disseny del calendari.
- **Catàleg:**
	- Es mostra un missatge especial quan l’usuari fa anys.
	- Es corregeix que algunes sèries no es mostraven a «Continua mirant», especialment després d’haver-ne vist el capítol 9.
- **Administració:**
	- Es corregeix l’ordenació de les darreres visualitzacions.
	- Es comprova que el tipus d’imatge sigui el correcte i que les dimensions siguin dins del rang acceptat en el moment de seleccionar una imatge.

## 2023-11-28 - Versió 5.0.5
- **Catàleg:**
	- S’han corregit errors que impedien que, en fer servir Chromecast, es comptessin correctament les visualitzacions.
	- En emetre a Chromecast, es marca immediatament com a vst el capítol actual.
- **Administració:**
	- Es retornen els colors a la normalitat.
	- Es corregeix la mida de les icones dels fansubs.

## 2023-11-28 - Versió 5.0.4
- **Catàleg:**
	- S’ha corregit que l’apartat «Continua mirant» mostrés menys elements dels que corresponia.

## 2023-11-26 - Versió 5.0.3
- **Catàleg:**
	- S’ha afegit el nombre de capítols al selector de temporades.
	- S’ha corregit l’error que impedia que els vídeos de MEGA es reproduïssin al Firefox.
	- En marcar un fitxer com a vist, també es té en compte per al càlcul de recomanacions.

## 2023-11-25 - Versió 5.0.2
- **Catàleg:**
	- Es corregeix que els títols dels mangues incrustats es mostressin com a «S’està carregant...».
	- Si un fitxer no té previsualització, s’hi mostra la portada de la sèrie.

## 2023-11-23 - Versió 5.0.1
- **Catàleg:**
	- Es corregeixen errors de visualització en Firefox per a mòbils.

## 2023-11-22 - Versió 5.0.0
- **General:**
	- Nou disseny.
	- Unificació i reorganització del codi.
	- Tema fosc i tema clar.
	- S’han actualitzat les biblioteques a les darreres versions disponibles.
- **Principal:**
	- Versió inicial. Nova pàgina amb enllaços als diferents portals.
	- S’ha canviat el formulari de contacte.
	- S’ha afegit la política de privacitat.
	- S’ha modificat l’apartat «Qui som?».
	- S’ha afegit l’apartat «Enllaços».
- **Usuaris:**
	- Versió inicial. S’ha implementat el registre i l’inici de sessió.
- **Catàleg:**
	- S’ha reimplementat la cerca i el filtrat de sèries.
	- S’ha implementat l’autocompleció en cercar.
	- S’ha mogut tot el contingut explícit a subportals nous.
	- S’ha reimplementat el seguiment de visualitzacions.
	- El reproductor de vídeo permet el mode imatge sobre imatge i triar la velocitat de reproducció.
	- Nou lector de manga amb possibilitat de saltar entre capítols i canviar la configuració al moment.
	- S’han canviat les URLs de les sèries: ja no tenen el tipus.
- **Notícies:**
	- S’ha reimplementat la cerca i el filtrat de notícies.
	- S’ha eliminat l’apartat d’estadístiques, l’arxiu i la llista de fansubs.
- **Administració:**
	- L’opció de mostrar els números dels capítols s’ha mogut de la versió a la sèrie.
	- Canvis en les resolucions de les imatges que cal pujar a les fitxes.
	- Es permet penjar un fitxer de música amb el manga per a utilitzar-lo com a música de fons (actualment no s’utilitza).
	- Noves pàgines de gestió de la comunitat.
	- L’apartat «Continguts més populars» ara discrimina entre contingut normal i explícit.
	- S’elimina l’apartat «Historial de cerques».

## 2023-07-15 - Versió 4.3.1
- **Serveis:**
	- Es permet publicar en més d’un canal de Telegram.
- **Catàleg:**
	- Es canvia l’enllaç de Hitotsume de Discord a Telegram.

## 2023-07-12 - Versió 4.3.0
- **General:**
	- Adaptació del codi a PHP 8.2.
- **Catàleg:**
	- Possibilitat de mostrar una pàgina d’error per copyright.
- **Administració:**
	- S’impedeix introduir caràcters japonesos als «altres noms» de les fitxes.
	- No es permeten cometes dobles a la carpeta d’emmagatzematge.

## 2023-02-13 - Versió 4.2.11
- **API:**
	- S’amaguen els decimals (quan són zero) als números de volums.
- **Catàleg:**
	- S’amaga el hentai correctament segons l’opció de l’usuari en cercar.
- **Eines:**
	- S’ignoren els fitxers «Denegat.mp4» i «favicon.ico» en cercar fitxers no indexats.

## 2023-02-04 - Versió 4.2.10
- **General:**
	- S’afegeix suport per al canal de Telegram.
	- S’afegeix enllaç al canal de Telegram al peu de pàgina.
- **Administració:**
	- Es trunquen els decimals de les temporades com cal a la pantalla d’edició de la versió.

## 2023-01-21 - Versió 4.2.9
- **Administració:**
	- Es trunquen els decimals de les temporades quan són zero.
	- Es valida que els enllaços de MEGA siguin vàlids en el moment de desar el formulari de la versió.

## 2023-01-04 - Versió 4.2.8
- **General:**
	- Es permet que les temporades i volums tinguin decimals.
- **Administració:**
	- Es permet generar imatges de continguts més vistos per a anys sencers i per al període total.
	- Si una imatge de continguts més vistos no té cap element, es genera una imatge igualment i no un error com fins ara.
- **Catàleg:**
	- Es corregeix un bug que feia que es mostressin versions ocultes.

## 2023-01-02 - Versió 4.2.7
- **Serveis:**
	- No es fan publicacions a les xarxes del contingut explícit.

## 2023-01-01 - Versió 4.2.6
- **Administració:**
	- Es permet donar d’alta capítols amb el número de capítol 0.

## 2022-12-28 - Versió 4.2.5
- **Administració:**
	- S’informa correctament del «referrer» en validar URLs d’enllaços.
- **Catàleg:**
	- El calendari d’advent es deixa de mostrar el 25 de desembre a les 12:00:00.
	- Es corregeixen les consultes mal formades que feien que el web donés error el 28 de desembre.
- **Serveis:**
	- Es corregeix un error que provocava que desapareguessin mangues en sincronitzar fitxers.
	- Es corregeix el funcionament perquè no s’informi de les sèries precreades però sense cap fitxer.
- **Eines:**
	- Nova eina per a comprovar l’eliminació de mangues en la sincronització.
	- Es corregeix una ordre a l’script de comprovació de llargada dels mangues.

## 2022-11-28 - Versió 4.2.4
- **Administració:**
	- Es permet personalitzar les imatges de l’advent al menú i a la capçalera del catàleg.
	- S’afegeixen traces per a verificar que la descompressió i còpia del manga es facin correctament.
	- Es corregeix l’error que assignava l’URL de Discord a l’URL de Mastodon.
- **Catàleg:**
	- Es mostra la imatge del calendari d’advent d’aquest any automàticament.
	- S’afegeix `rel="me"` als enllaços de Mastodon perquè es verifiquin.
- **Notícies:**
	- Es mostra la imatge del calendari d’advent d’aquest any automàticament.
	- S’afegeix `rel="me"` als enllaços de Mastodon perquè es verifiquin.
- **Serveis:**
	- S’ignoren els errors en invocar l’API de Mastodon.

## 2022-11-20 - Versió 4.2.3
- **General:**
	- S’afegeix suport per a Discord.
	- S’afegeix enllaç al Mastodon al peu de pàgina.

## 2022-11-20 - Versió 4.2.2
- **General:**
	- S’afegeix suport per a Mastodon.
- **Advent:**
	- Es corregeix la posició del fons per al calendari del 2022.
- **Catàleg:**
	- Es corregeix la generació de la og:url.

## 2022-11-14 - Versió 4.2.1
- **General:**
	- S’elimina el directori «storage».
- **Administració:**
	- S’afegeix un enllaç al calendari d’advent.

## 2022-11-10 - Versió 4.2.0
- **General:**
	- El manga s’emmagatzema correctament al servidor d’emmagatzematge.
- **Catàleg:**
	- Es modifica l’obtenció de les URLs d’imatges del manga.
- **API:**
	- Es modifica l’obtenció de les URLs d’imatges del manga.

## 2022-11-08 - Versió 4.1.14
- **Advent:**
	- Es corregeix que el dia 9 no es vegés correctament en mòbils.
	- Es corregeix que no funcionés el favicon.
- **Administració:**
	- Es marquen com a obligatoris els camps d’imatge dels calendaris d’advent.
- **Eines:**
	- S’afegeix un nou script per a compressió de vídeo amb suport per a «drag-n-drop».
	- S’omet el directori «Manga» en l’eina que cerca fitxers solts.

## 2022-11-02 - Versió 4.1.13
- **Administració:**
	- Es corregeix l’error que feia tornar a les darreres visualitzacions d’anime en refrescar les de manga/imatge real en un usuari d’un fansub.
	- Es corregeix l’arrodoniment del temps total a les estadístiques perquè no mostri mai «1 h 60 min».
- **Serveis:**
	- Es corregeix l’arrodoniment del temps total al resum mensual via Telegram perquè no mostri mai «1 h 60 min».

## 2022-10-31 - Versió 4.1.12
- **General:**
	- Es canvia l’URL del calendari d’advent de nadal.fansubs.cat a advent.fansubs.cat i se’n fan les redireccions corresponents.
- **Catàleg:**
	- S’afegeix una nova secció de recomanacions per a Tots Sants (components de terror).
	- Les capçaleres de les taules de capítols no es mostren si no n’hi ha cap.
- **Administració:**
	- Es corregeix el títol de l’apartat «Continguts més populars».
- **Eines:**
	- Els correus de notificació especifiquen el remitent correctament.

## 2022-10-07 - Versió 4.1.11
- **Administració:**
	- Es modifica la generació de la carpeta d’emmagatzematge perquè no inclogui asteriscos.

## 2022-10-04 - Versió 4.1.10
- **Catàleg:**
	- Es corregeix l’error en enviar el formulari de contacte.

## 2022-09-12 - Versió 4.1.9
- **Catàleg:**
	- Es canvia «Contacta’ns» per «Contacta amb nosaltres».
- **Notícies:**
	- Es canvia «Contacta’ns» per «Contacta amb nosaltres».
- **Administració:**
	- Es modifica la generació de la carpeta d’emmagatzematge perquè no inclogui punts a l’inici ni al final.
- **Serveis:**
	- Es corregeix el nombre de versions noves d’imatge real al resum mensual via Telegram.

## 2022-08-01 - Versió 4.1.8
- **Administració:**
	- Les estadístiques d’imatge real per fansub no tenen mínim (si es deixava a 20, quasi tot era «Altres»).
- **Serveis:**
	- Es canvia «hentai» per «contingut explícit» als missatges del Telegram.
	- Es corregeix un camp erroni en una consulta a la base de dades (impedia que les versions es marquessin soles com a finalitzades).

## 2022-07-12 - Versió 4.1.7
- **Administració:**
	- Corregida l’ordenació dels extres a les estadístiques de la versió (ara apareixen al final).
	- Corregit el canvi de posició respecte del mes passat a les imatges per al Twitter.

## 2022-07-08 - Versió 4.1.6
- **Administració:**
	- Solucionat l’error que mostrava seguidors iguals al mes anterior quan no n’hi havia cap.

## 2022-07-05 - Versió 4.1.5
- **Catàleg:**
	- S’ha solucionat l’error que feia que en saltar al següent capítol es canviés de versió en alguns casos.

## 2022-06-26 - Versió 4.1.4
- **Administració:**
	- Si un usuari està associat a un fansub i té nivell 2, pot editar (només) el seu fansub.

## 2022-06-24 - Versió 4.1.3
- **Catàleg:**
	- S’ha solucionat el problema de MEGA amb navegadors Firefox (no carregaven els vídeos).
- **Administració:**
	- A les estadístiques de la versió, els capítols s’ordenen primer per temporada/volum i després per número.

## 2022-06-23 - Versió 4.1.2
- **Catàleg:**
	- Les fitxes permeten mostrar films enllaçats d’altres fitxes a la llista de capítols.
	- Si una temporada té nom, ara ja no s’hi mostra «Temporada X» a davant.
- **Administració:**
	- Es permet introduir films enllaçats a les sèries d’anime i imatge real (nou botó «Afegeix film enllaçat».
	- A la versió, és obligatori introduir un títol per als films enllaçats (i s’hi mostra un avís en lloc dels enllaços).
	- S’ha corregit l’adreça de les imatges de tipus d’enllaç (no es carregaven).
	- No es mostren les divisions (temporades o volums) amb zero capítols a la secció d’enllaços de la versió.

## 2022-06-23 - Versió 4.1.1
- **Administració:**
	- Corregida l’obtenció d’enllaços de MEGA.

## 2022-06-22 - Versió 4.1.0
- **Catàleg:**
	- Llançament públic del portal d’imatge real.
	- S’activen les recomanacions i elements relacionats d’imatge real.
	- La capçalera enllaça a imatge real.
	- Es canvia el recompte de «més de X continguts» a grups de 25 per al cas d’imatge real.
- **Notícies:**
	- La capçalera enllaça a imatge real.
- **Administració:**
	- Corregit el recompte de temps d’imatge real, no mostrava hores i minuts.

## 2022-06-21 - Versió 4.0.10
- **Administració:**
	- Corregida l’ordenació dels especials a la pàgina d’estadístiques de la versió.
- **Serveis:**
	- S’afegeix un missatge amb les estadístiques del mes al resum mensual del Telegram.
	- Es corregeix el color del contingut d’imatge real per al Discord.

## 2022-06-19 - Versió 4.0.9
- **Administració:**
	- S’ha corregit l’error en editar recollidors de notícies.
	- Ara s’activa i desactiva el camp «URL d’Archive.org» segons si és un fansub històric o no.
- **Serveis:**
	- Es corregeix l’obtenció de notícies de Mangadex d’El detectiu Conan en català perquè es faci via API.
	- S’afegeix un nou servei que publica els continguts més populars al Telegram en acabar el mes.

## 2022-06-18 - Versió 4.0.8
- **Catàleg:**
	- Corregides les consultes de material relacionat, no filtraven per tipus quan calia i de vegades sortien buides en alguns casos o en canviava el nombre a cada execució.
- **Administració:**
	- S’ha canviat el text de la portada afegint-hi referències a imatge real i a l’ajuda.
	- El títol de les imatges de rànquings mensuals canvia segons el tipus.
	- Els noms dels elements als rànquings mensuals es mostren d’un color diferent si són hentai.
	- Els avisos de capítols es mostren o s’amaguen en canviar les opcions de visualització i no després de desar.
	- Corregit «Temp.» per «Vol.» a les versions de manga.
	- Corregit un error a les estadístiques de les versions d’anime.

## 2022-06-17 - Versió 4.0.7
- **Catàleg:**
	- Canviades les imatges de previsualització per a xarxes socials de les pàgines principals.
	- Canviat el CSS de les icones perquè apareguin correctament centrades.

## 2022-06-16 - Versió 4.0.6
- **Catàleg:**
	- La portada a les imatges de previsualització per a xarxes socials tenia una línia d’un píxel d’alçada a sota, s’ha solucionat.
- **Administració:**
	- S’ha corregit un error que indicava que hi havia múltiples variants de capítols quan no era així.
	- S’ha afegit la generació d’imatges de rànquings mensuals d’anime/manga/imatge real per al Twitter.

## 2022-06-15 - Versió 4.0.5
- **Catàleg:**
	- Les imatges de previsualització per a xarxes socials es desen durant 8 hores. Així se sobrecarrega menys el servidor.
- **Administració:**
	- Correcció de «llegit» per «visualitzat» a les estadístiques d’imatge real.
- **Serveis:**
	- Es generen tweets i missatges a Discord per a nous continguts d’imatge real.

## 2022-06-14 - Versió 4.0.4
- **General:**
	- S’afegeix aquest registre de canvis.
- **Administració:**
	- Solució a l’error que impedia afegir capítols a una fitxa.
	- S’afegeix el número de versió dels portals a la capçalera.

## 2022-06-13 - Versió 4.0.3
- **Catàleg:**
	- Es mostra entre parèntesis l’autor de la versió en el cas dels fansubs independents (a la previsualització de xarxes socials i a les fitxes). A la resta de llocs continua sent «Fansub independent» a seques.
- **Administració:**
	- S’admeten identificadors no numèrics en el cas d’imatge real (MyDramaList requereix un «slug»).
	- S’afegeix un camp nou «Autor de la versió» vàlid només per a fansubs independents.
	- Es canvia el tractament de diversos camps perquè no sigui possible introduir-hi dades si no es compleixen certes condicions.
	- S’inhabilita la pujada de portades per a temporades que no siguin de manga.
- **Serveis:**
	- S’actualitzen les puntuacions de continguts d’imatge real mitjançant web scraping a MyDramaList (no hi ha API pública).

## 2022-06-12 - Versió 4.0.2
- **Catàleg:**
	- Afegida una redirecció de les URLs de les portades anteriors a les noves (problemes de la memòria cau del Tachiyomi).
- **API:**
	- S’admeten identificadors majors de 10000 (nous) i menors o iguals (antics). Soluciona problemes amb el Tachiyomi.
	- Es retorna error si l’identificador no és numèric (abans es mostrava una resposta buida).
- **Administració:**
	- Solució a l’error que impedia actualitzar versions als administradors de fansubs.

## 2022-06-11 - Versió 4.0.1
- **Catàleg:**
	- Solució a l’error que feia que en manga no es poguessin visitar les pestanyes de One-shots i Serialitzats.

## 2022-06-10 - Versió 4.0.0
- **General:**
	- S’ha unificat el codi dels portals d’anime, manga i (en el futur) imatge real en un de sol, anomenat catàleg.
	- S’elimina Google Analytics.
- **Catàleg:**
	- Es canvien alguns textos per a fer-los més genèrics i que serveixin alhora per a anime, manga i imatge real.
	- L’enllaç principal de la capçalera enllaça a www.fansubs.cat i no al portal actual.
	- La previsualització per a xarxes socials mostra el tipus de còmic.
- **Advent:**
	- Nou codi que llegeix la configuració dels calendaris de la base de dades.
- **Administració:**
	- Es pot especificar el tipus de còmic a la fitxa dels mangues: manga, manhwa, manhua o altres.
	- Es poden posar opcionalment portades a les temporades d’anime (de la mateixa manera que ja es podia als volums de manga).
	- S’han afegit avisos quan es modifica algun camp important per al sistema (identificador de sèrie, processament dels vídeos, carpeta d’emmagatzematge).
	- Els calendaris d’advent ara són editables al tauler d’administració.
	- S’ha mogut el camp de durada dels capítols de la fitxa de l’anime a la de la versió. S’ha d’especificar en HH:MM:SS. Als enllaços automàtics es calcula automàticament en importar-los.
	- S’ha unificat «animes relacionats» i «mangues relacionats» en una sola llista de «contingut relacionat». Al web públic es continuen separant.
	- Canviat "usuari" per "administrador", per a no confondre’ls amb usuaris reals.
	- S’ha eliminat Google Drive com a compte d’autoimportació (no es feia servir i el codi estava desfasat).
- **Serveis:**
	- Als tweets i missatges es mostra el tipus de còmic.

## 2022-06-06 - Versió 3.10.9
- **Eines:**
	- Correcció d’un error a l’script de conversió per a Windows.

## 2022-06-03 - Versió 3.10.8
- **Serveis:**
	- No es publica contingut explícit al Discord.

## 2022-06-02 - Versió 3.10.7
- **Anime:**
	- Afegit l’enllaç "Comenta-ho a HitotsumeCAT" amb la URL d’invitació al Discord.
	- Corregit que no es mostressin els controls d’iPhone en passar a pantalla completa.
	- Actualitzat FontAwesome.
- **Manga:**
	- Afegit l’enllaç "Comenta-ho a HitotsumeCAT" amb la URL d’invitació al Discord.
	- Actualitzat FontAwesome.
- **Serveis:**
	- Possibilitat de notificar via webhooks de Discord de les novetats d’anime/manga.

## 2022-05-12 - Versió 3.10.6
- **API:**
	- Nou endpoint intern per a canviar la miniatura d’un enllaç.
- **Administració:**
	- El camp «hidden» es defineix automàticament depenent de si la versió té enllaços o no.
	- S’elimina l’opció «Amaga aquesta versió mentre estigui buida» a les fitxes.
- **Eines:**
	- Nou script per a regenerar totes les miniatures de capítols.
	- Els scripts que processen fitxers informen automàticament de la durada i la miniatura en processar-los.

## 2022-05-04 - Versió 3.10.5
- **Administració:**
	- Es canvia el valor per defecte del processament de vídeo a «Recomprimeix el vídeo i l’àudio».
	- Ja no es mostra el nombre de resultats a les pàgines de cerques (era una consulta massa pesada). Es pot forçar passant el paràmetre «show\_results».

## 2022-05-03 - Versió 3.10.4
- **Administració:**
	- Ara la pàgina de manteniment també mostra animes/mangues sense cap gènere.
- **Eines:**
	- Nou script per a comprovar la taxa de bits màxima dels fitxers de vídeo.
	- Penjats els scripts de conversió de fitxers al format del portal, tant per a Linux com per a Windows. Inclouen una limitació a la taxa de bits.
	- Canviat l’script que comprova i migra els fitxers nous a la darrera versió.

## 2022-04-27 - Versió 3.10.3
- **Anime:**
	- Imatge de xarxes socials generada automàticament amb les dades de les versions.
- **Manga:**
	- Imatge de xarxes socials generada automàticament amb les dades de les versions.

## 2022-04-16 - Versió 3.10.2
- **Anime:**
	- Actualitzada la consulta de més populars.
	- Actualitzats els gèneres per a les recomanacions de Sant Jordi perquè encaixin amb els darrers de MyAnimeList.
- **Manga:**
	- Actualitzada la consulta de més populars.
	- Actualitzats els gèneres per a les recomanacions de Sant Jordi perquè encaixin amb els darrers de MyAnimeList.
- **Administració:**
	- Es pot veure el total de tota la història del portal a «Els més populars».
	- Corregit el càlcul de visualitzacions (només mostraven la versió més alta; ara mostren la suma de versions).

## 2022-04-13 - Versió 3.10.1
- **Anime:**
	- Nova llista d’animes: «Recentment completats».
- **Manga:**
	- Nova llista de mangues: «Recentment completats».
- **Administració:**
	- En editar mangues i animes, es desa la data de compleció perquè les webs puguin fer-la servir.

## 2022-04-10 - Versió 3.10.0
- **Administració:**
	- Nova pàgina de manteniment per a verificar animes i mangues no enllaçats a MyAnimeList, i per a comprovar les diferències de gèneres informats.
	- El funcionament dels gèneres a les fitxes internes s’ha adaptat al nou format de MyAnimeList, agrupant-los per tipus. S’han sincronitzat els diferents gèneres.
	- S’ha canviat que els enllaços d’edició/estadístiques/supressió/etc no saltin de línia (problema causat per mangues/animes amb noms molt llargs).
	- S’elimina l’opció de buidar les visualitzacions a la pàgina de manteniment.
	- S’elimina l’opció de buidar l’historial de cerques a la pàgina de manteniment.
	- S’elimina l’opció de buidar el registre d’accions a la pàgina de manteniment.
- **Serveis:**
	- S’ha migrat a l’API v4 de Jikan (abans fèiem servir la v3).
	- Es tenen en compte les temporades/volums a banda de l’anime/manga per a fer la mitjana de puntuacions.

## 2022-03-16 - Versió 3.9.26
- **Administració:**
	- No s’actualitza la data d’actualització d’un manga si no es penja cap capítol.

## 2022-01-07 - Versió 3.9.25
- **Administració:**
	- Nou avís en esborrar un capítol, indicant que se’n perdran les estadístiques.

## 2022-01-06 - Versió 3.9.24
- **Administració:**
	- Es valida que hi hagi resolució informada en afegir un enllaç a un capítol.

## 2022-01-03 - Versió 3.9.23
- **Administració:**
	- Nova pàgina per a veure l’estat dels servidors d’emmagatzematge.

## 2021-12-28 - Versió 3.9.22
- **Anime:**
	- Si no hi ha cap servidor d’emmagatzematge, no es mostren els enllaços d’emmagatzematge.
	- Correcció de l’error que feia que les icones del reproductor de vídeo no es veiessin als Sants Innocents.

## 2021-12-04 - Versió 3.9.21
- **Advent:**
	- Es permeten enllaços al protocol "javascript:" per a indicar que una casella encara no està llesta.

## 2021-12-01 - Versió 3.9.20
- **Anime:**
	- Correcció del disseny de les imatges que enllacen al calendari d’advent.
- **Manga:**
	- Correcció del disseny de les imatges que enllacen al calendari d’advent.
- **Advent:**
	- Correcció d’un error que feia que no s’obrissin les caselles.

## 2021-11-29 - Versió 3.9.19
- **Advent:**
	- Canvis al disseny per al 2021.

## 2021-11-21 - Versió 3.9.18
- **Anime:**
	- Es mostra l’enllaç al calendari d’advent automàticament quan toca.
	- Les cerques mostraven animes ocults; s’ha solucionat.
- **Manga:**
	- Es mostra l’enllaç al calendari d’advent automàticament quan toca.
	- Les cerques mostraven mangues ocults; s’ha solucionat.
- **Advent:**
	- Nova imatge de fons.
- **Administració:**
	- Estadístiques anuals a «Els més populars».
	- L’usuari «Administrador» pot ometre la recreació d’enllaços d’anime amb una casella de selecció.
- **Serveis:**
	- Corregida consulta que feia petar la generació de recomanacions.
	- Corregides les comes en alguns tweets.

## 2021-11-03 - Versió 3.9.17
- **Advent:**
	- Nou calendari d’advent del 2021.
- **Administració:**
	- Nova pàgina «Els més populars».
- **Serveis:**
	- Es recomanen animes i mangues encara que no tinguin puntuació, i si es força la recomanació, també si estan per sota del llindar.

## 2021-09-24 - Versió 3.9.16
- **Anime:**
	- Nou paràmetre «show\_hidden» per a mostrar animes ocults.
- **Manga:**
	- Nou paràmetre «show\_hidden» per a mostrar mangues ocults.
- **Serveis:**
	- Un Tortosí Otaku canvia de nom a Kukafera no Fansub (i en canvia l’obtenció).

## 2021-08-24 - Versió 3.9.15
- **API:**
	- Si un enllaç s’ha actualitzat mentre es convertia, es descarta.
- **Eines:**
	- Nou script per a detectar fitxers que són al servidor però no estan enllaçats a la web.
- **Serveis:**
	- S’augmenta l’interval entre crides a l’API de Jikan de 4 a 10 segons (actualització de puntuacions).

## 2021-08-10 - Versió 3.9.14
- **Anime:**
	- Es corregeix «web» a «webs» si són diversos fansubs.
- **Manga:**
	- Es corregeix «web» a «webs» si són diversos fansubs.

## 2021-08-08 - Versió 3.9.13
- **Notícies:**
	- S’incorporen notícies d’Un Tortosí Otaku.
- **Serveis:**
	- S’incorpora l’obtenció de notícies d’Un Tortosí Otaku.

## 2021-08-01 - Versió 3.9.12
- **Anime:**
	- El «tooltip» d’opcions no es tancava, solucionat.
- **Serveis:**
	- Se soluciona l’obtenció de data de les notícies de Projecte Nou Món.

## 2021-07-19 - Versió 3.9.11
- **Anime:**
	- Canvis als textos d’avís a les fitxes: diferencien fansubs i fandubs, entre altres.
- **Manga:**
	- Canvis als textos d’avís a les fitxes.

## 2021-07-13 - Versió 3.9.10
- **Administració:**
	- Se soluciona que el camp «perdut» es perdi en inserir un nou anime.

## 2021-07-11 - Versió 3.9.9
- **API:**
	- Solució per a alguns capítols de manga que no mostraven el títol.
- **Serveis:**
	- S’obtenen només les notícies de Projecte Nou Món que contenen l’etiqueta «Fansub».

## 2021-07-01 - Versió 3.9.8
- **Manga:**
	- S’afegeix redirecció per a un volum antic de «La Tomo és una noia!» al Piwigo.
- **Anime:**
	- Millores a la implementació de Google Cast.

## 2021-06-25 - Versió 3.9.7
- **Notícies:**
	- S’incorporen notícies de Projecte Nou Món.
- **Administració:**
	- Correcció d’error en desar les relacions anime-manga.
- **Serveis:**
	- S’incorpora l’obtenció de notícies de Projecte Nou Món.

## 2021-06-21 - Versió 3.9.6
- **Notícies:**
	- S’incorporen notícies de YacchySubs.
	- Es corregeix «L’enhorabona» per «Enhorabona».
- **Serveis:**
	- S’incorpora l’obtenció de notícies de YacchySubs.

## 2021-06-02 - Versió 3.9.5
- **Anime:**
	- Si es produeix un error, se surt de la pantalla completa.
	- Millores a la implementació de Google Cast.
- **Administració:**
	- Les gràfiques de manga comencen a comptar el 01/2021 i no el 06/2020.

## 2021-05-16 - Versió 3.9.4
- **Anime:**
	- El total d’animes (arrodonit) ja no és un text; es calcula en base a la base de dades.
- **Manga:**
	- El total de mangues (arrodonit) ja no és un text; es calcula en base a la base de dades.

## 2021-05-06 - Versió 3.9.3
- **API:**
	- Ja no es compten per duplicat les lectures al Tachiyomi (error causat per un canvi a la implementació del Tachiyomi).

## 2021-05-05 - Versió 3.9.2
- **Anime:**
	- Es desa l’origen de les visualitzacions igual que al manga.
- **Administració:**
	- Es mostra l’origen de les visualitzacions igual que al manga.

## 2021-05-04 - Versió 3.9.1
- **Anime:**
	- Millores i correccions a la implementació per a incrustació.
- **Manga:**
	- Millores i correccions a la implementació per a incrustació.
- **Administració:**
	- Millores als registres generats en editar elements.

## 2021-05-03 - Versió 3.9.0
- **Anime:**
	- Suport per a Google Cast!
	- Canviat el reproductor de vídeo de Plyr a VideoJS.
- **Administració:**
	- Solució d’error quan les visualitzacions tenen zero bytes en total.

## 2021-05-01 - Versió 3.8.2
- **General:**
	- Nou sistema de seguiment de visualitzacions: per mida o temps.
- **Anime:**
	- S’afegeix el fansub i la portada als enllaços d’anime (per a una futura implementació de Google Cast).
	- Gestió automàtica dels Sants Innocents i de Sant Jordi.
	- Actualitzat FontAwesome.
	- Corregida la cerca: no tenia en compte els espais en el cas dels gèneres.
- **Manga:**
	- Gestió automàtica dels Sants Innocents i de Sant Jordi.
	- Actualitzat FontAwesome.
	- Corregida la cerca: no tenia en compte els espais en el cas dels gèneres.
- **API:**
	- Se soluciona l’error pel qual no desava res al registre.
- **Administració:**
	- Es mostra el navegador de les visualitzacions.
	- Per defecte, es filtren els esdeveniments més habituals del registre del sistema.
	- Se soluciona l’error pel qual es defineixen igual tots els enllaços de baixada dels diferents fansubs d’una versió.
	- Se soluciona que el camp «perdut» es perdi entre actualitzacions.
	- Ja no es mostren el temps mitjà de visualització ni lectura als gràfics d’anime i manga.

## 2021-04-03 - Versió 3.8.1
- **Anime:**
	- S’envia l’identificador de reproducció a l’emmagatzematge.
- **API:**
	- S’afegeixen algunes crides al registre.
- **Administració:**
	- Gràfics diaris a les pàgines d’estadístiques de versions.

## 2021-04-01 - Versió 3.8.0
- **Anime:**
	- Millores de notificació d’errors de reproducció.
	- Canvis en la visualització de les resolucions.
	- Actualitzades les dependències.
- **Manga:**
	- Actualitzades les dependències.
- **API:**
	- Nou endpoint «change\_link\_episode\_duration», per a corregir errors de durada remotament.
- **Recursos:**
	- Versió inicial. Nou portal amb informació per a fansubejar (wiki de BookStack).
- **Administració:**
	- Nou tipus de processament de fitxers en importar-los a l’emmagatzematge.
	- Corregits els noms dels capítols al verificador d’enllaços.
- **Eines:**
	- Versió inicial. Scripts d’ús intern per a la gestió i comprovació de fitxers.

## 2021-03-15 - Versió 3.7.10
- **Anime:**
	- En acabar un vídeo, es mostra un botó per a repetir el vídeo actual o saltar al següent.
	- Es desa IP i agent d’usuari de les visualitzacions per a associar-les a un usuari.
	- Millores de notificació d’errors de reproducció.
- **Manga:**
	- Es desa IP i agent d’usuari de les visualitzacions per a associar-les a un usuari.
- **Administració:**
	- Es mostra una icona identificativa al costat dels enllaços.
	- Es mostren usuaris a les visualitzacions (anonimitzats).
	- Corregit un error que feia que es veiessin errors duplicats.

## 2021-03-15 - Versió 3.7.9
- **Administració:**
	- Nou tipus de processament de fitxers en importar-los a l’emmagatzematge.
- **Anime:**
	- Correcció de codi als URLs d’incrustació.
- **Manga:**
	- Correcció de codi als URLs d’incrustació.

## 2021-03-11 - Versió 3.7.8
- **Administració:**
	- Els enllaços d’emmagatzematge s’esborren en canviar l’enllaç de MEGA.

## 2021-03-10 - Versió 3.7.7
- **Serveis:**
	- Els tweets fan servir la mateixa lògica que la pàgina per als noms de capítols.

## 2021-03-08 - Versió 3.7.6
- **Anime:**
	- S’amaga el cursor del ratolí en reproduir el vídeo.
	- Actualització del reproductor de vídeo.
	- Millores de notificació d’errors de reproducció.
	- S’afegeix un mètode per a configurar la URL de l’emmagatzematge.
- **Administració:**
	- Canvis en la gestió d’enllaços d’emmagatzematge.

## 2021-03-03 - Versió 3.7.5
- **Anime:**
	- Millores de notificació d’errors de reproducció.
- **Administració:**
	- Es pot especificar el tipus d’importació de fitxers de MEGA a l’emmagatzematge.

## 2021-03-03 - Versió 3.7.4
- **Anime:**
	- Ara s’envia correctament el referrer als servidors d’emmagatzematge.
	- Millores de notificació d’errors de reproducció.
- **Administració:**
	- Correcció d’errors al verificador d’enllaços.
- **Serveis:**
	- Els fansubs s’ordenen per ordre alfabètic als tweets.

## 2021-03-02 - Versió 3.7.3
- **Administració:**
	- Quan es canvien enllaços de MEGA, s’esborra la versió de l’emmagatzematge.

## 2021-03-01 - Versió 3.7.2
- **Notícies:**
	- S’incorporen notícies d’Ou ferrat.
- **Administració:**
	- L’obtenció d’enllaços amb ampersands ara funciona correctament.
- **Serveis:**
	- S’incorpora l’obtenció de notícies d’Ou ferrat.

## 2021-02-28 - Versió 3.7.1
- **Anime:**
	- S’utilitzen enllaços directes a servidors d’emmagatzematge si existeixen.
- **Administració:**
	- Es poden filtrar els registres per a ocultar-ne els missatges més comuns.
	- Solució d’errors a la pàgina de verificació d’enllaços.
	- L’obtenció d’enllaços amb espais ara funciona correctament.

## 2021-02-26 - Versió 3.7.0
- **API:**
	- Nous mètodes interns: get\_unconverted\_links i insert\_converted\_link.
- **Administració:**
	- Es poden configurar carpetes d’emmagatzematge.
	- Solució d’errors a la pàgina d’enllaços de la versió de manga.

## 2021-02-25 - Versió 3.6.7
- **Administració:**
	- Es poden importar alhora enllaços directes i de MEGA.
	- Noves pàgines d’enllaços de versions d’anime i de manga.
- **Anime:**
	- Solució d’errors a la pàgina d’incrustació.
- **Manga:**
	- Solució d’errors a la pàgina d’incrustació.

## 2021-02-23 - Versió 3.6.6
- **General:**
	- Diverses petites correccions i millores de codi.
- **Anime:**
	- Millores als informes d’errors de reproducció.
- **Administració:**
	- Es poden importar enllaços directes.

## 2021-02-20 - Versió 3.6.5
- **General:**
	- Diverses petites correccions i millores de codi.
- **Anime:**
	- Millores als informes d’errors de reproducció.
- **Administració:**
	- Nous gràfics amb els orígens de les visualitzacions i lectures, i nombre d’enllaços per fansub.

## 2021-02-19 - Versió 3.6.4
- **Anime:**
	- La cerca es fa sobre anime i després sobre manga.
	- No es mostren les versions ocultes.
- **Manga:**
	- La cerca es fa sobre manga i després sobre anime.
	- No es mostren les versions ocultes.
- **Administració:**
	- Es permet ocultar versions d’anime i manga.
	- Les relacions de manga-manga, anime-anime i manga-anime són ara bidireccionals, no cal donar-les d’alta als dos costats.

## 2021-02-18 - Versió 3.6.3
- **Anime:**
	- Es despleguen o no els extres d’una versió segons la configuració.
- **Manga:**
	- Es despleguen o no els extres d’una versió segons la configuració.
- **Administració:**
	- Es permet especificar si els extres d’una versió han d’estar desplegats o no per defecte.
	- S’augmenta el límit intern de variables màximes enviades en un formulari (soluciona l’error amb «One Piece»).

## 2021-02-16 - Versió 3.6.2
- **General:**
	- Canvis a la base de dades per a permetre múltiples enllaços per fitxer.

## 2021-02-16 - Versió 3.6.1
- **General:**
	- Diverses petites correccions i millores de codi.
- **Manga:**
	- S’informa dels errors de migració d’URLs del Piwigo a les noves.

## 2021-02-13 - Versió 3.6.0
- **General:**
	- Diverses petites correccions i millores de codi.
- **Anime:**
	- Si es produeixen errors de reproducció, s’informen.
	- S’ha canviat el reproductor de l’iframe de MEGA al reproductor Plyr.
	- S’ha adaptat el codi de càrrega de fitxers de MEGA al reproductor Plyr.
	- Ja no es mostrarà mai publicitat (provenia del reproductor de MEGA).
- **Manga:**
	- Petites correccions d’errors.
- **Administració:**
	- Nova pàgina de visualització d’errors de reproducció.
	- Verificació d’enllaços directes.
	- L’informe de cerques ara té en compte les cerques per gènere.

## 2021-02-07 - Versió 3.5.2
- **Anime:**
	- Si un anime no tenia valoració per edats, no es mostrava; s’ha corregit.
- **Serveis:**
	- Els tweets s’escurcen automàticament si són massa llargs.
	- Els tweets diferencien entre fansubs i fandubs.

## 2021-02-04 - Versió 3.5.1
- **Anime:**
	- S’agrupen les temporades buides en una única línia. En prémer-la, es mostren totes (com al manga).
	- Si els capítols estan perduts, també s’agrupen com a buits.
	- S’han agrupat films separats en fitxes juntes, i s’han afegit redireccions de les URLs velles a les noves.
- **Manga:**
	- Si els capítols estan perduts, també s’agrupen com a buits.
- **Administració:**
	- Si l’anime/manga està obert/en publicació, mostra «Obert» i no «-1» al nombre de capítols.

## 2021-02-03 - Versió 3.5.0
- **Manga:**
	- Es llança l’extensió del Tachiyomi.
	- Nou enllaç a la part superior si s’hi accedeix amb Android indicant que hi ha l’extensió del Tachiyomi.
- **API:**
	- Els capítols mostren el nom del volum al títol.

## 2021-02-02 - Versió 3.4.8
- **API:**
	- Correcció d’errors.
- **Administració:**
	- Les visualitzacions via API es compten per separat.

## 2021-02-01 - Versió 3.4.7
- **Administració:**
	- Nou avís en afegir notícies de manera manual.
	- No es permet suprimir capítols quan això podria causar problemes d’integritat.

## 2021-01-30 - Versió 3.4.6
- **Manga:**
	- Els tweets fan servir «llegir» en lloc de «mirar».

## 2021-01-29 - Versió 3.4.5
- **Anime:**
	- La cerca admet el nom d’un gènere.
- **Manga:**
	- La cerca admet el nom d’un gènere.
- **API:**
	- Nous endpoints per a l’obtenció de manga recent, manga popular, cerca de manga, detalls de manga, capítols de manga i pàgines de manga (per a la futura extensió del Tachiyomi).

## 2021-01-25 - Versió 3.4.4
- **Manga:**
	- Es canvia el text «100 mangues» per «150 mangues».

## 2021-01-24 - Versió 3.4.3
- **Anime:**
	- Es canvia el text «Novetat» per una icona.
	- Es mostren els fandubs indicant-ho amb un avís i una icona.
- **Manga:**
	- Es canvia el text «Novetat» per una icona.
- **Administració:**
	- Es pot especificar si un fansub és fansub o fandub.

## 2021-01-21 - Versió 3.4.2
- **Administració:**
	- En carregar manga, s’ignoren els fitxers «__MACOSX».

## 2021-01-20 - Versió 3.4.1
- **Manga:**
	- S’agrupen els volums buits en una única línia. En prémer-la, es mostren tots.
	- Opció per a triar llegir el manga en sentit oriental o occidental.
	- Petites correccions d’errors.
- **Administració:**
	- Petites correccions d’errors.

## 2021-01-18 - Versió 3.4.0
- **Anime:**
	- Nova llista amb mangues relacionats.
- **Manga:**
	- Migració a un portal nou de manga, partint d’una còpia del d’anime.
	- Afegit un seguit de redireccions per a convertir els enllaços antics del Piwigo a enllaços nous.
- **Notícies:**
	- Barra lateral de menú en mòbils.
- **Administració:**
	- Gestió de manga i versions de manga, estadístiques de manga, etc.

## 2021-01-16 - Versió 3.3.2
- **Anime:**
	- Nova icona de «reprodueix» en passar per sobre de les portades.

## 2021-01-15 - Versió 3.3.1
- **General:**
	- Canvis interns de cara a l’estrena del nou portal de manga.
	- Diverses petites correccions i millores de codi.

## 2021-01-09 - Versió 3.3.0
- **General:**
	- S’apunta a la nova base de dades unificada.
	- Diverses petites correccions i millores de codi.
- **Notícies:**
	- Qüestió de seguretat per a evitar missatges brossa en els formularis de contacte.
	- S’elimina de la versió pública del web la pàgina d’estat dels recollidors.
- **Advent:**
	- Es mou el contingut a nadal.fansubs.cat i es fa configurable amb un fitxer.
- **Administració:**
	- Es permet l’edició de notícies, obtenidors i fansubs.
	- S’afegeix la pàgina d’estat de recollidors.
	- Es canvia el portal a admin.fansubs.cat, l’objectiu és que es gestioni tot el contingut de manera centralitzada aquí i no a cada subdomini.
	- S’han canviat tots els textos de «sèrie» a «anime».
- **Serveis:**
	- Correcció de l’obtenció de notícies d’AniMugen Fansub.
	- Correcció de l’obtenció d’imatges de notícies de Blogspot.

## 2020-12-27 - Versió 3.2.4
- **Anime:**
	- Les recomanacions mostren els animes pitjor valorats el dia dels Sant Innocents, i Comic Sans.

## 2020-12-26 - Versió 3.2.3
- **Anime:**
	- S’elimina l’enllaç al calendari d’advent.
- **Notícies:**
	- S’elimina l’enllaç al calendari d’advent.
- **Administració:**
	- Millorada la visualització dels noms dels capítols a les visualitzacions.

## 2020-12-07 - Versió 3.2.2
- **Advent:**
	- Correcció d’estils.

## 2020-11-28 - Versió 3.2.1
- **Advent:**
	- Correcció d’estils.

## 2020-11-25 - Versió 3.2.0
- **Anime:**
	- Enllaç al calendari d’advent a la part superior de la pàgina principal.
- **Notícies:**
	- Enllaç al calendari d’advent al lateral.
- **Advent:**
	- Versió inicial del calendari d’advent 2020.

## 2020-11-16 - Versió 3.1.12
- **Anime:**
	- A darreres actualitzacions, s’enllaça a la darrera versió actualitzada, si n’hi ha més d’una.
- **Serveis:**
	- Millor control dels errors en publicar tweets.

## 2020-10-28 - Versió 3.1.11
- **Anime:**
	- Canvi d’un text i petites millores de disseny.

## 2020-10-24 - Versió 3.1.10
- **Administració:**
	- Millores en la visualització de les darreres visualitzacions.

## 2020-10-23 - Versió 3.1.9
- **Administració:**
	- S’han mogut les darreres visualitzacions a una nova pàgina independent.

## 2020-10-22 - Versió 3.1.8
- **Serveis:**
	- Nou script per a importar les visualitzacions perdudes.

## 2020-10-21 - Versió 3.1.7
- **Anime:**
	- Millora del sistema de seguiment de visualitzacions.
	- Canvis de textos i del disseny per a mòbils.

## 2020-10-20 - Versió 3.1.6
- **Anime:**
	- Petits canvis de disseny.
- **Serveis:**
	- Corregit error al generador de recomanacions.

## 2020-10-19 - Versió 3.1.5
- **Anime:**
	- Canvis de disseny, textos i estructura del codi.
- **Administració:**
	- Canvis de codi en la pujada de fitxers.

## 2020-10-18 - Versió 3.1.4
- **Anime:**
	- Càrrega de portades d’anime, desvinculant-nos de MyAnimeList.
	- Més seguiment analític.
	- Si no hi ha imatge pujada, no es mostra el text d’error.
	- Corregit l’estil dels textos de temporades i novetat.
	- S’elimina l’opció del navegador de baixar els vídeos.
- **Administració:**
	- Es mostren les 10 darreres visualitzacions.

## 2020-10-17 - Versió 3.1.3
- **Anime:**
	- Icones a davant de cada secció.
	- Es fa un seguiment dels clics a les llistes.
	- Avís quan es consulta una fitxa amb versions amagades i nou paràmetre «f» per a mostrar-les totes.
	- Les recomanacions es mostren ara amb una imatge grossa.
- **Administració:**
	- Nous camps: «imatge destacada» i «mostra sempre com a recomanat».
- **Serveis:**
	- S’apliquen les recomanacions que tinguin marcat «mostra sempre com a recomanat».

## 2020-10-10 - Versió 3.1.2
- **Anime:**
	- S’especifica que el nombre de recomanacions són 12.
- **Serveis:**
	- Es modifica l’obtenció de notícies d’AniMugen Fansub (nou disseny).

## 2020-10-06 - Versió 3.1.1
- **Anime:**
	- Es mostren les darreres actualitzacions per damunt de les recomanacions.
	- Es canvien les descripcions de les llistes.

## 2020-10-04 - Versió 3.1.0
- **Anime:**
	- Nova llista amb recomanacions de sèries i films.
	- S’afegeixen icones a cada pestanya (Destacats, Films, Sèries).
- **Administració:**
	- Nou camp «recomanable» a les fitxes de versions.
- **Serveis:**
	- Nou script de generació de recomanacions setmanals.

## 2020-09-25 - Versió 3.0.9
- **Anime:**
	- Si hi ha més d’una versió d’una sèrie, es passa l’identificador per paràmetre.

## 2020-09-23 - Versió 3.0.8
- **Anime:**
	- Es clarifica al text de «Qui som?» que algun material és de baixa qualitat.
	- Per defecte, s’amaguen les sèries amb enllaços perduts.
- **Administració:**
	- S’afegeixen estadístiques diàries a banda de les mensuals.
- **Serveis:**
	- Es modifica l’obtenció de notícies de CatSub (nou disseny).
	- Es corregeixen els tweets (informaven malament del nombre de capítols).

## 2020-08-23 - Versió 3.0.7
- **Anime:**
	- Nova llista de mangues relacionats a la fitxa de cada anime.
- **Administració:**
	- Es poden afegir mangues relacionats a la fitxa de l’anime.
	- Es permet verificar enllaços només d’una versió.
- **Serveis:**
	- Si hi ha temporades definides, es fa servir el seu nom per als tweets.

## 2020-08-14 - Versió 3.0.6
- **Manga:**
	- Es modifica el tema del Piwigo perquè admeti imatges de més de 1200px d’amplada.
- **Administració:**
	- Les estadístiques comencen al juny de 2020.

## 2020-08-13 - Versió 3.0.5
- **Anime:**
	- S’afegeix un botó per a anar al Twitter dels fansubs.
	- Es permet especificar una versió concreta als enllaços a sèries (paràmetre «v»).
	- Millores al seguiment de Google Analytics.
- **Administració:**
	- Les estadístiques només mostren la darrera setmana.
	- Solució dels errors a les estadístiques de la versió del fansub.
- **Serveis:**
	- Es fan tweets automàtics amb nous capítols d’anime/manga afegits.
	- Ja no es fan tweets automàtics de les noves notícies.

## 2020-07-01 - Versió 3.0.4
- **Anime:**
	- La cerca també cerca a les paraules clau.
- **Administració:**
	- S’afegeixen paraules clau a la fitxa de l’anime (per a la cerca).
- **Serveis:**
	- Es tanca la sessió de MEGA si l’obtenció de MEGA falla.

## 2020-06-28 - Versió 3.0.3
- **Anime:**
	- Correcció de la lògica de «novetat», es mostrava quan no tocava.
- **Administració:**
	- Nombre de resultats de cada cerca.

## 2020-06-24 - Versió 3.0.2
- **Anime:**
	- Indicador de «novetat».

## 2020-06-23 - Versió 3.0.1
- **Anime:**
	- S’informa de les cerques a la base de dades.
- **Administració:**
	- Consulta de cerques al portal d’anime.

## 2020-06-22 - Versió 3.0.0
- **Anime:**
	- Versió inicial. Nou portal d’anime.
- **Administració:**
	- Versió inicial. Nou portal d’administració.

## 2020-06-21 - Versió 2.4.6
- **General:**
	- Enllaç a les capçaleres al portal d’anime.

## 2020-06-16 - Versió 2.4.5
- **Serveis:**
	- Nou script per a enviar un tweet de manera manual.

## 2020-06-14 - Versió 2.4.4
- **General:**
	- Codi de seguiment de Google Analytics.

## 2020-06-11 - Versió 2.4.3
- **Notícies:**
	- Enllaç al Twitter al peu de la pàgina.
- **Serveis:**
	- Correcció del text dels tweets.

## 2020-06-10 - Versió 2.4.2
- **Serveis:**
	- S’envien tweets de cada notícia nova.

## 2020-05-03 - Versió 2.4.1
- **Manga:**
	- Versió inicial. Sols s’inclouen els temes visuals del Piwigo.
- **Notícies:**
	- Afegit selector de webs: Notícies, Manga i (en el futur) Anime.
	- Correccions de textos.

## 2020-01-11 - Versió 2.4.0
- **General:**
	- Codi actualitzat a PHP 7.3.
	- S’utilitza «utf8mb4» a les dades de les taules (permet emojis i altres caràcters especials).

## 2019-04-07 - Versió 2.3.9
- **Notícies:**
	- Apareix correctament «Versió històrica a Archive.org» als enllaços de fansubs històrics.
- **Serveis:**
	- Corregida l’obtenció de notícies d’AniMugen Fansub.
	- Corregida l’obtenció de notícies d’El Detectiu Conan en català (canviant Facebook per Mangadex).

## 2019-03-26 - Versió 2.3.8
- **Notícies:**
	- Els fansubs amb més de 2 anys d’inactivitat passen a «històrics» encara que el web continuï funcionant.

## 2018-12-16 - Versió 2.3.7
- **Serveis:**
	- Corregida l’obtenció de notícies d’AniMugen Fansub (nou disseny).

## 2018-07-09 - Versió 2.3.6
- **Notícies:**
	- Correcció per a l’estil de mida de text de les notícies de Lluna Plena.

## 2018-06-27 - Versió 2.3.5
- **Aplicació:**
	- Correcció per als enllaços que no eren clicables.

## 2018-06-26 - Versió 2.3.4
- **General:**
	- S’incorporen notícies d’AniMugen Fansub (només les que són en català).
- **Aplicació:**
	- Enllaç al portal de manga al menú principal.

## 2018-06-25 - Versió 2.3.3
- **Aplicació:**
	- Lògica d’avís i/o obligació d’actualització de l’aplicació.
	- Implementació parcial d’un lector de manga (desactivat).
	- Correcció de la URL de compartició.
	- Actualitzades les dependències.
- **Serveis:**
	- Nou script de detecció d’imatges no utilitzades.
	- Per raons tècniques, es limita la llargada dels fitxers d’imatge a 140 caràcters.

## 2018-02-25 - Versió 2.3.2
- **Notícies:**
	- Afegides les quatre barres a la icona de la pàgina.
- **Aplicació:**
	- Actualitzades les dependències.

## 2018-02-20 - Versió 2.3.1
- **Aplicació:**
	- La transició de notícia a imatge funciona correctament.
	- Neteja i millora de codi en general.

## 2018-02-16 - Versió 2.3.0
- **Notícies:**
	- Enllaços a l’aplicació i noves capçaleres per a l’aplicació.
- **Aplicació:**
	- Versió inicial. Permet veure les notícies i rebre notificacions push.
- **API:**
	- L’endpoint de notícies també permet fer cerques.

## 2017-09-18 - Versió 2.2.4
- **Notícies:**
	- Cerca de notícies.
	- Arreglada una de les imatges de capçalera.
	- Eliminat color de fons de la pàgina (abans era una imatge).

## 2017-09-14 - Versió 2.2.3
- **Serveis:**
	- Corregida l’obtenció d’imatges de CatSub.

## 2017-09-13 - Versió 2.2.2
- **General:**
	- Canvi de directoris per al nou servidor.

## 2017-08-24 - Versió 2.2.1
- **Serveis:**
	- S’incorporen notícies del Facebook d’El Detectiu Conan en català.

## 2017-07-21 - Versió 2.2.0
- **General:**
	- Codi actualitzat a PHP 7.0 i MariaDB 10.1.
- **Notícies:**
	- Correccions de textos.
	- S’utilitzen URLs HTTPS a les dades de xarxes socials.

## 2017-05-22 - Versió 2.1.5
- **General:**
	- S’incorporen notícies de Shinsengumi no Fansub.
- **Notícies:**
	- Actualitzat el logo de CatSub.
- **API:**
	- Millorades les respostes d’error i corregida alguna consulta.

## 2017-01-07 - Versió 2.1.4
- **General:**
	- Es defineix correctament la codificació UTF-8 a la connexió a la base de dades.

## 2016-12-29 - Versió 2.1.3
- **Notícies:**
	- Corregida la URL de la imatge de previsualització.

## 2016-12-28 - Versió 2.1.2
- **Notícies:**
	- El 28 de desembre, Comic Sans.

## 2016-12-27 - Versió 2.1.1
- **Serveis:**
	- Corregida l’obtenció de Lluna Plena no Fansub a causa d’un error en el codi d’una notícia.

## 2016-10-03 - Versió 2.1.0
- **API:**
	- Nous mètodes per a obtenir fansubs i notícies.
- **Serveis:**
	- Corregida l’obtenció de Ronin Fansub (ara també té hora).

## 2016-09-10 - Versió 2.0.5
- **General:**
	- S’incorporen notícies d’AnliumSubs, Els millors animes i Ronin Fansub.
- **Notícies:**
	- S’escurça el text de «Torna a la pàgina principal» perquè no es talli.
	- Ja no es mostra el mètode d’obtenció a la pàgina d’estat.
- **Serveis:**
	- Es corregeix l’ús de majúscules als mesos en blogs de WordPress.

## 2016-07-22 - Versió 2.0.4
- **General:**
	- S’incorporen notícies de Bleach - Sub Català i Ebi no Fansub.
	- Es detecta i informa del nombre de notícies recollides a cada obtenció.

## 2016-07-21 - Versió 2.0.3
- **General:**
	- S’incorporen notícies de Barretina de Palla no Fansub.
- **Notícies:**
	- Pàgina d’estadístiques.
	- Els noms dels fansubs a la barra lateral es limiten a una línia.

## 2016-07-09 - Versió 2.0.2
- **Serveis:**
	- S’incorporen notícies del fòrum de Lluna Plena no Fansub.

## 2016-07-06 - Versió 2.0.1
- **General:**
	- S’incorporen notícies de RuffyNatsu no Fansub.
- **Notícies:**
	- Logo i icona de Minina no Fansub.
	- Corregit el CSS erroni de la selecció dels filtres.
- **Serveis:**
	- L’obtenció del tipus «un sol cop» es fa correctament a la primera execució.

## 2016-07-05 - Versió 2.0.0
- **Notícies:**
	- Nou sistema d’obtenció i visualització completament independent dels RSS i de MoonMoon.
	- Pàgines refetes de zero.
	- Filtre de notícies.
	- Pàgina d’estat.
	- Pàgina de contacte.
- **API:**
	- Versió inicial. Permet forçar una actualització de les notícies a petició.
- **Serveis:**
	- Versió inicial. Se separa part web i part d’obtenció de notícies.

## 2016-01-10 - Versió 1.0.6
- **Notícies:**
	- S’incorporen notícies de Dengeki Daisy Cat i Yoshiwara no Fansub.
	- Si una notícia no té títol o enllaç, no s’importa.
	- Corregida la lògica d’obtenció del blog de Lluna Plena no Fansub.
	- Es canvia de pàgina correctament al blog de XOP Fansub.

## 2015-09-12 - Versió 1.0.5
- **Notícies:**
	- No s’importen les fitxes de Lluna Plena (notícies sense l’etiqueta «Notícies»).
	- L’interval d’actualització passa de 900 a 300 segons.

## 2015-08-21 - Versió 1.0.4
- **Notícies:**
	- Si falla l’obtenció de notícies d’algun dels blogs de Blogger, es reintenta 3 vegades deixant cada cop més espai entre peticions.
	- Si s’obtenen zero notícies, es tracta com a error.
	- Es passa l’HTML de les notícies per Tidy per a assegurar que no hi ha HTML mal format.

## 2015-08-17 - Versió 1.0.3
- **Notícies:**
	- Bàner d’afiliat perquè webs externs ens enllacin.
	- L’interval d’actualització dels blogs de Blogger passa d’1 a 2 segons.

## 2015-08-16 - Versió 1.0.2
- **Notícies:**
	- Ara es pot enllaçar a les notícies d’un fansub en concret.

## 2015-08-15 - Versió 1.0.1
- **Notícies:**
	- L’interval d’actualització dels blogs de Blogger passa de 0,75 a 1 segon.

## 2015-08-14 - Versió 1.0.0
- **Notícies:**
	- Versió inicial. Sistema basat en MoonMoon, un agregador d’RSS.

