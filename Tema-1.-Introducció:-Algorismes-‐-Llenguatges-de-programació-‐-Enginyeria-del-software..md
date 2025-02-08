## ALGORISMES   

### Definicions
+ Programa:
Podríem definir un programa com un conjunt d’instruccions que ens permeten, donada una situació inicial, arribar a la situació final que nosaltres desitgem.   
_(p.e. el programa de roba delicada de la rentadora ens permet donada una situació inicial (un conjunt de peces de roba delicades y brutes) arribar a una situació final que nosaltres desitgem (aquestes peces de roba netes i sense fer malbé)_    

+ Programa informàtic:   
És un conjunt d’esdeveniments ordenats de manera que se succeeixen de forma seqüencial en el temps, un darrere l’altre, aplicades sobre un conjunt de dades.
> [!Note]    
> Les dades són qualsevol informació que passem a l’ordinador.   
Així dons podríem dir que qualsevol programa informàtic (i, generalitzant, qualsevol programa) realitza un conjunt d’instruccions de forma que, a partir d’una situació i unes dades inicials, arribem a una situació y a unes dades finals.     

+ Algorisme:
Un algorisme és un mètode de resolució d’un problema amb un nombre finit de passos.     
_Exemple: Com es fa una truita a la francesa?_     
Característiques desitjables dels algorismes:     
   - Finits    
   - Llegibles   
   - Portables    
   - Modificables    
   - Escalables   
   - Eficients   
   - Estructurats   
   - Modulars   

+ Aplicació informàtica: 
Conjunt de programes enllaçats convenientment.    

## CODIS

### Definicions

+ Codi màquina:     
Seqüència de codis binaris (formada per 0s i 1s) que conformen operacions que un sistema pot executar sense necessitat de fer-ne prèviament cap interpretació. El codi màquina és específic per cada sistema concret.     

+ Codi font:     
El codi font d'un programa informàtic són un conjunt d'instruccions escrites en un llenguatge de programació determinat. Un cop hem escrit el nostre programa tindrem un conjunt de fitxers de text que contenen totes les instruccions.      

+ Codi objecte:     
El procés anomenat **compilació** és la traducció del codi font dels fitxers del programa en fitxers en format binari que contenen les instruccions en un format que el processador pot entendre. El contingut d’aquests fitxers s’anomena **codi objecte**. Aquest codi objecte és el nostre codi font convertit a codi màquina, però encara no pot ser executat per l’ordinador.     

+ Codi executable:      
El codi executable és el resultat d’enllaçar el codi objecte amb les biblioteques del sistema. Aquest codi resultant és el programa executable que podrà funcionar directament sobre el nostre sistema. El codi executable serà interpretat directament per l’ordinador.     

### Compilació
Traducció del codi font dels fitxers del programa en fitxers en format binari.    

#### Fases de la compilació

+ Anàlisi lexicogràfic:     
Es llegeix de manera seqüencial tot el codi font buscant paraules reservades, operacions, símbols de puntuació, etc.      
Internament, es converteixen totes les paraules reservades en tokens (o components lèxics).         
<mark>Es comprova, per tant, si les instruccions que apareixen al codi font estan correctament escrites</mark>     

+ Anàlisi sintàctica-semàntica:    
S'agrupa els tokens obtinguts i es comprova si són gramaticalment correctes, és a dir si el codi està escrit de manera coherent. També es comprova la coherència dels tipus de dades.     
<mark>Es comprova, per tant, si les instruccions que apareixen al codi font tenen sentit.</mark>     

+ Generació de codi intermedi:    
Es genera una representació interna en un llenguatge similar a l'assemblador per facilitar-ne l'optimització i posterior traducció a codi objecte.    

+ Optimització de codi:     
Es revista el codi intermedi generat i s'optimitza perquè sigui més fàcil i ràpid d'executar per l'arquitectura de destí del codi objecte.    

+ Generació de codi:    
Es genera el codi objecte en llenguatge màquina, però amb algunes posicions de memòria sense assignar, ja que hi falta el codi que enllaçarà amb les biblioteques estàtiques que el programa utilitzi.    

**L’enllaçador** és l’encarregat d’inserir al codi objecte les funcions de les llibreries que són necessàries per al programa i de dur a terme el procés de muntatge generant un arxiu executable.     
**Una llibreria** és una col·lecció de codi predefinit que facilita la tasca del programador a l’hora de codificar un programa.     

<img width="551" alt="image" src="https://github.com/user-attachments/assets/31f1da88-c30b-49fb-af9b-bf12d071688c">

## LLENGUATGES DE PROGRAMACIÓ      

### Definició         
Conjunt d'instruccions, operadors, i regles sintàctiques i semàntiques que es poden utilitzar per crear programes que controlin el comportament lògic i mecànic d’un determinat dispositiu.     
>[!Note]    
> El dispositiu, tot i ser el cas més habitual, no te perquè ser un ordinador.     

Un llenguatge que permet establir una comunicació entre l’home i la màquina. El llenguatge de programació identificarà el codi font, que el programador desenvoluparà per indicar a la màquina, una vegada aquest codi s’hagi convertit en codi executable, quins passos ha de donar.    

### Generacions dels llenguatges     

#### 1ª Generació - Llenguatges de baix nivell     

Únicament n'hi ha un: **el codi màquina.**     

Originàriament, tots els programes s'escrivien directament com a seqüències de 0s i 1s de grans proporcions, ja que era l'únic que la màquina podia entendre.      

La seva estructura està totalment adaptada als circuits impresos dels ordinadors o processadors electrònics i molt allunyada de la forma d’expressió i anàlisi dels problemes propis dels humans (les instruccions s’expressen en codi binari).     

> Exemple:     
> Codi màquina de l'arquitectura MIPS de 32 bits.     
> Sumar el contingut dels registres 1 i 2 i deixar el resultat al registre 6    
>
> [   op    |   rs    |    rt   |   rd   |shamt| funct  ]     
>      0         1          2        6      0      32       decimal     
>    000000   00001      00010     00110  00000  100000     binari      

#### 2ª Generació - Llenguatges de baix nivell     

El principal llenguatge és el **llenguatge assemblador.**     

Donada la complexitat de programar amb llenguatge màquina, es defineixen uns noms per les seqüències de programació més freqüents, anomenats mnemònics, que es corresponen amb instruccions de codi màquina.     

Cada llenguatge assemblador és específic d’una arquitectura, per això també se l’anomena llenguatge màquina.     

En general, s’utilitza per: programar controladors (drivers) o aplicacions de temps real, ja que requereix un ús molt eficient de la velocitat i de la memòria.     

El llenguatge assemblador s'ha de convertir prèviament en codi màquina per poder ser executat.     
 
El procés de conversió el realitza un programa anomenat assemblador.     

> Exemple:     
> Llenguatge assemblador de l'arquitectura x86     
>    
> Carregar el registre AL amb el valor 97 (61 en hexadecimal)       
>	**MOV AL, 61h**     
> L'equivalent en codi màquina seria    
>     [ op   |  r   |   val ]     
>       MOV    AL      61h     
>      10110   000   01100001 o B061 en hexadecimal   

#### 3ª Generació - 3GL Llenguatges d'alt nivell

Són llenguatges que intenten ser similars al llenguatge humà, de manera que el codi sigui més entenedor i intuïtiu.   

S’utilitzen quan es vol desenvolupar aplicacions grans i complexes, on es prioritza el fet de facilitar i comprendre com fer les coses (llenguatge humà) per sobre del rendiment del programari o del seu ús de la memòria.    

Són llenguatges de propòsit general i no són específics d'una arquitectura concreta, sinó que cada arquitectura necessitarà disposar del compilador o intèrpret per un llenguatge d'alt nivell concret.    

Per poder ser executats, els programes escrits en llenguatges d'alt nivell s'han de convertir en codi màquina utilitzant un **compilador** o un **intèrpret**.    

Compilador:    

Necessiten compilador: Pascal, C, C++, .NET, ...    
<img width="551" alt="image" src="https://github.com/user-attachments/assets/44793621-dd7d-4d92-a1e3-824c733e87c6"/>           

Intèrpret:    

L’intèrpret és un programa que tradueix el codi d’alt nivell a codi de bytes, però, a diferència del compilador, ho fa en temps d’execució.      

El codi interpretat no és executat directament pel sistema operatiu, sinó que fa ús d’un intèrpret. (Màquina virtual de Programari)          

Necessiten intèrpret: Java, JavaScript, PHP, ASP, Python, ...    

<img width="551" alt="image" src="https://github.com/user-attachments/assets/3ab5238a-101c-453d-a189-5ebb77782fd8"/>        

#### 4ª Generació - 4GL Llenguatges de propòsit específic.      
Disposen d'instruccions per executar tasques molt concretes per reduir el codi que caldria crear amb un llenguatge 3GL i per evitar errors.     

Aporten un nivell molt alt d’abstracció en la programació.    

Inclouen eines orientades al desenvolupament d’aplicacions (IDE) que permeten definir i gestionar bases de dades, dur a terme informes (p.ex.: Oracle reports), consultes (p.ex.: Informix 4GL), mòduls… , escrivint molt poques línies de codi o cap.    

Aquests llenguatges de programació de quarta generació estan orientats, bàsicament, a les aplicacions de negoci i al maneig de bases de dades.    

Alguns exemples de llenguatges de quarta generació són Visual Basic .NET, ABAP de SAP, FileMaker, PHP, ASP, PL/SQL.     

#### 5a Generació - 5GL Llenguatges de propòsit específic.    

S'utilitzen principalment en intel·ligència artificial o sistemes experts.     

En lloc d’executar només un conjunt d’ordres, l’objectiu d’aquests sistemes és "pensar" i anticipar les necessitats dels usuaris.    

El programador només ha de proposar les restriccions (equacions) que defineixen el problema sense programar cap algorisme i el llenguatge és capaç de resoldre’l.    

Aquests sistemes es troben encara en desenvolupament.    

Alguns exemples de llenguatges de cinquena generació són Lisp o Prolog.    

> Exemple: LISP Calcular el factorial d'un nombre N     
> <img width="500" alt="image" src="https://github.com/user-attachments/assets/1f783edb-a00e-4d0c-ada9-04540076f657"/>    

### Classificació dels llenguatges    

Hi ha diverses característiques que ens permeten classificar els llenguatges de programació:    

- Segons el nivell d'abstracció    
- Segons la forma d'execució    
- Segons el paradigma   

#### Segons el nivell d'abstracció    
El nivell d'abstracció estableix una distància entre el codi màquina i el llenguatge natural.     
Com més alt sigui el nivell d'abstracció, més allunyat estarà del codi màquina.     

- Llenguatges de baix nivell
    - Llenguatge màquina
    - Llenguatge assemblador
- Llenguatges d’alt nivell
    - Llenguatges 3GL, 4GL i 5GL.

<img width="299" alt="image" src="https://github.com/user-attachments/assets/08e8d9b0-f9a6-4923-9f01-9f633f06c808"/>     

#### Segons la forma d'execució    

Segons la forma d'execució, podem classificar els llenguatges en:    
- Llenguatges compilats   
- Llenguatges interpretats   
- Llenguatges virtuals  
  
**Llenguatges compilats**    
Un programa anomenat **compilador** s'encarrega de traduir el codi font en codi executable (codi màquina) per a una arquitectura donada. Es compila completament el programa sencer per generar un fitxer binari (o fitxer executable).    

Exemples: Fortran, C, C++, Pascal   

**Llenguatges interpretats**    
Un programa anomenat **intèrpret** tradueix a temps real les instruccions del codi font durant l'execució del programa. No s'interpreta el codi font sencer sinó només les parts que s'utilitzin durant una execució.   

Exemples: Javascript, Perl, Python, PHP   

**Llenguatges virtuals**    
Un compilador tradueix el codi font a un codi intermedi (bytecode) optimitzat que posteriorment és interpretat per una màquina virtual que genera el codi executable. El codi intermedi generat és multiplataforma, i així vàlid per qualsevol sistema que disposi de la màquina virtual.   

Exemples: Java, Microsoft .NET / Mono, Dalvik (Android)    

#### Segons el paradigma

El paradigma de programació és un enfoc particular per la construcció del programari que s'aplica als llenguatges d'alt nivell.    
Cada paradigma pot facilitar la programació o afegir funcionalitats a l'hora crear un programa, i cadascun te avantatges i desavantatges.    
Un llenguatge concret pot utilitzar més d'un paradigma de programació.    

Podem parlar dels següents paradigmes:   

- Paradigma imperatiu    
   - Paradigma estructurat    
   - Paradigma d'orientació a objectes    
- Paradigma declaratiu
   - Paradigma lògic    
   - Paradigma funcional    

### Paradigmes dels llenguatges de programació         

#### Paradigma imperatiu    
Descriu la programació com una seqüència d'instruccions que canvien l'estat del programa.    
Un programa imperatiu és una llista d'instruccions que indiquen al sistema com realitzar una tasca.      
El codi màquina és per definició un llenguatge imperatiu.    

Exemples: Fortran, Pascal, BASIC, C, Perl, PHP, ...    

Una tècnica de programació de tipus imperatiu és la <mark>programació estructurada.</mark>    

- Utilitza la tècnica de disseny descendent (top-down):

  - Modula el programa creant porcions més petites de programes amb tasques especifiques, que se subdivideixen en altres subprogrames, cada vegada més petits.   

  - Subprogrames = funcions o procediments que han de resoldre un únic objectiu o tasca.    

- Utilitza 3 estructures: Seqüència, selecció i iteració.    

#### Paradigma d'orientació a objectes    

En aquest cas el programa no està orientat a funcions i procediments sinó a <mark>objectes.</mark>         

> [!Note] 
> Objecte: combinació d’atributs (dades) i mètodes (funcions i procediments) que ens permeten interactuar amb ell. En definitiva són conjunts d’objectes que interactuen entre ells a través de crides a mètodes.       
> Representen alguna cosa del mon real: un llibre, un cotxe, una comanda, un empleat, ...    

Exemples: C++, C#, Java, Python, JavaScript,...    

#### Paradigma declaratiu    

Paradigma de programació basat en el desenvolupament de programes especificant o ‘declarant’ un conjunt de condicions, proposicions, afirmacions, restriccions, equacions o transformacions que descriuen el problema i detallen la seva solució.     

Exemple: SQL    

#### Paradigma funcional   

Variant del paradigma declaratiu que avalua un problema utilitzant funcions aritmètiques i evitant treballar amb dades variables o d'estat del programa. Dóna la major prioritat a l'ús de funcions i la interacció entre elles.    
S’utilitza principalment en àmbits d’investigació científica i aplicacions matemàtiques.    

Exemple: Lisp

#### Paradigma lògic    

Es basa en la idea d'utilitzar predicats lògics per representar programes i realitzar càlculs.    

Conté una base de coneixement sobre la qual es realitzen consultes. Aquesta representa la informació dels sistema representada com a relacions entre dades i regles lògiques que permeten deduir conseqüències a partir de combinacions entre els fet i, en general, altres regles.    

S’utilitza en intel·ligència artificial: sistemes experts, processament de llenguatge humà.   

Exemple: Prolog    

### Sistema de tipificació de dades      

Els sistemes de tipificació varien significativament entre llenguatges.    

Els tipatges es poden categoritzar en:   

  - Fort i dèbil: Segons com es combinen les dades.     
  - Estàtic i dinàmic: Segons quan es comproven els tipus de dades.     

#### Llenguatge fortament tipat
Controlen el tipus de dades que es declara.    
Exemples: C++, C#, Java    

> Exemple:    
> <image with="500" src="https://github.com/user-attachments/assets/d0bfc610-fe0a-4e87-97f1-d1dbf1926d80"/>    

#### Llenguatge dèbilment tipat    
No controlen el tipus de dades que declaren.    
Exemples: Basic, JavaScript, Php, Perl    

> Exemple:    
> <image width="350" src="https://github.com/user-attachments/assets/4c38720e-3688-4992-887e-0298bf71d61e"/>    

#### Llenguatge amb tipatge estàtic    

Quan el txequeig de tipus es realitza durant el temps de compilació i la variable conté un tipus de dada fixat. (Pot canviar el valor, però no el tipus)    
Permet que els errors de programació es detectin abans.    
L’execució del programa és més eficient.     

Llenguatges amb tipatge estàtic: C, C++, Java.    

#### Llenguatge amb tipatge dinàmic    
Una variable pot prendre valors de diferents tipus en diferents moments de l’execució.     

Llenguatges amb tipatge dinàmic: Python, Ruby.   

## ENGINYERIA DEL SOFTWARE    

### Definició
Àrea de la informàtica que pretén oferir mètodes per produir software de qualitat al cost més baix possible i complint uns terminis de temps establerts.     

### Objectius   

Crear un producte:    
- de qualitat            - de fàcil us per l’usuari			 	
- econòmic               - de fàcil manteniment per el desenvolupador    
- fiable                 - utilitzant un procés de desenvolupament correcte    
- eficient               - amb gestió eficaç de recursos disponibles    

### Cicle de vida del software    

Període de temps en el que s'engloben els processos, activitats i tasques involucrades en el desenvolupament, l’explotació i el manteniment d’un producte software.    
Comprèn tot el temps de vida del software, des de la seva definició de requeriments fins que finalitza els seu ús comercial.     

### Cicle de desenvolupament    

Subconjunt del cicle de vida del software que comença en l’anàlisi del producte i acaba en el moment en que es lliura a l’usuari.    

Etapes:    
   - anàlisi   
   - disseny    
   - codificació    
   - proves    
   - documentació    
   - explotació    

#### Etapa d'anàlisi    
Mitjançant aquesta etapa es descobreix tot el que s'espera del software. Per això, es realitza una exhaustiva investigació per arribar a una comprensió precisa dels requeriments o característiques que ha de tenir el programa. D'aquesta forma, s'escull o crea l'arquitectura o estructura on operarà.    

#### Etapa de disseny     
S'exploren les possibles alternatives, tasca que requereix de molta atenció. Es consideren tots els aspectes de la implementació tecnològica, com el hardware, el llenguatge i la xarxa. Tot això serveix per presentar alguns models de procés, guions gràfics, prototips o, inclús, una simulació del disseny.    

#### Etapa de codificació    
És l'etapa medular del desenvolupament, ja que implica crear el codi amb el llenguatge de programació indicat per produïr el software. Per això, s'han d'identificar correctament les variables i el seu abast, crear algoritmes i estructures de dades adequades, garantir una lògica de l'aplicació senzilla 
 i documentar el codi.    

#### Etapa de proves    
Es busca confirmar que la codificació ha sigut correcta i que els software no conté errors i realitza correctament les tasques que hauria de fer.     
Idealment les proves les ha de fer personal diferent del que he realitzat la codificació.     

#### Etapa de documentació    
Es crea la documentació per l'usuari, que haurà d'indicar de manera clara i completa com utilitzar l'aplicació.     
Es crea la documentació per l'equip de desenvolupament que explicarà el funcionament intern del programa per permetre'n el manteniment futur o realitzar modificacions.     

#### Etapa d'explotació    
Es prepara el software per la seva distribució.     
Si és necessari es crea un sistema d'instal·lació automatitzat per facilitat la tasca a l'usuari final.      
Es comença a distribuir comercialment, en format digital o físic (caldrà crear el packaging, documentació, etc.)     

### Metodologies del software

Una metodologia és un estratègia que defineix unes pautes alhora de generar un projecte de software. Les metodologies defineixen unes fases, regles, eines, procediments, tècniques i documentació.     

Existeixen dos tipus de metodologies claramente diferenciables, les metodologies **àgils** i les **pesades/tradicionals**.     
Les metodologies pesades donen molta importància a la documentació i planificació exhaustiva mentre que les metodologies àgils prioritzen aspectes més orientats al dia a dia.     

### Models de desenvolupament pesats o tradicionals    

#### Model en cascada    

Model definit per Winston W. Royce el 1970. És un model de desenvolupament seqüencial. S’anomena així perquè el progrés del desenvolupament avança com un flux descendent passant d'una etapa a la següent fins a finalitzar.    

<image width="500" src="https://github.com/user-attachments/assets/4c73d55a-932b-4785-ac02-56819f2a1a6c"/>    

#### Característiques    

- Cada fase comença només quan s’ha acabat completament la fase anterior.     

- Al final de cada fase es fa una revisió tècnica i de progrés del projecte.   

- Es poden fer iteracions entre etapes només en el moment de finalització de cadascuna.    

- Ajuda a prevenir que s’allarguin les dates d’entrega i els costos esperats.     

#### Inconvenients     

- No reflexa el procés real de desenvolupament del software.    

- És molt lent passar per tot el cicle perquè s’ha de completar del tot cada etapa per avançar.     

- És un model molt ideal en el que es considera que els requeriments es podran definir tots al principi.    

#### Model incremental     

- Intenta corregir la necessitat de que la seqüència de passes de desenvolupament sigui no lineal.    

- Va creant el sistema afegint-hi components funcionals anomenats increments.     

- A cada increment s’actualitza el sistema amb noves funcionalitats o requisits sobre la versió prèvia.    

- Cada increment va ampliant l’anterior fins a completar el desenvolupament.      

<image width="600" src="https://github.com/user-attachments/assets/2082d80b-724a-440d-b4b4-9628f83aaa3f"/>    

#### Avantatges    

- No és necessari conèixer tots els requeriments al principi.   

- Permet entregar parts operatives de l'aplicació abans de finalitzar el desenvolupament del software.   

#### Inconvenients     

- Seguim tenint un problema del model en cascada: si es modifiquen o corregeixen els requisits inicials la rectificació és costosa ja que són un pas previ al disseny incremental.   

- És més difícil estimar el cost del projecte.   

#### Model en espiral    

Consisteix en una sèrie de cicles que es repeteixen en forma d'espiral, començant des del centre. Es sol interpretar com que dins de cada cicle de l'espiral es segueix un model en cascada (però no té perquè ser necessàriament així).   

L'eix principal del model és l'avaluació de riscos. Es comença avaluant les possibles alternatives de desenvolupament per una característica, s'opta per la de risc més assumible i es completa un cicle de l'espiral.    

Es torna a avaluar les diferents noves alternatives i riscos i es completa una altra volta de l'espiral, repetint fins al moment en què el producte és acceptat pel client.    

Cada cicle està dividit en 4 fases:    

1. identificar els objectius a implementar.    
2. avaluar les diferents alternatives i valorar els riscos.    
3. desenvolupar i verificar el producte (implementació).     
4. planificar el que es desenvoluparà al següent cicle.     

<image width="400" src="https://github.com/user-attachments/assets/39573ebd-e635-401e-bbeb-992907718503"/>   

#### Diferències amb els models anteriors    

- A cada cicle es busquen diferents alternatives per assolir els objectius del projecte.     
- S'avalua els riscos de cada alternativa.    
- El projecte evoluciona progressivament a cada cicle i aprèn de si mateix.    
- S’adapta bé a qualsevol tipus d’activitat.     
- Permet iniciar més d'un cicle simultàniament per treballar en paral·lel.     

### Models de desenvolupament àgils     

Les metodologies àgils de desenvolupament de software cerquen proporcionar en poc temps petites peces de software en funcionament per augmentar la satisfacció del client.    
Aquestes metodologies utilitzen enfocaments flexibles i el treball en equip per oferir millores constants. Normalment, el desenvolupament àgil de software implica que petits equips autoorganitzats de desenvolupadors i representants empresarials es reuneixin regularment en persona durant el cicle de vida de desenvolupament del software. La metodologia àgil afavoreix un enfocament senzill de la documentació de software que accepta els canvis que puguin sorgir en les diferents etapes del cicle de vida, en comptes de resistir-se a ells.     

A inicis de l'any 2001 un grup de desenvolupadors van redactar el <mark>Manifest per el desenvolupament àgil de software.</mark> En aquest manifest descriuen 4 característiques fonamentals que s'haurien de prioritzar per sobre d'altres qüestions:    

- **Les persones i les interaccions** abans que els processos i les eines.    
- **El software en funcionament** abans que la documentació exhaustiva.    
- **La col·laboració amb el client** abans que la negociació contractual.    
- **La resposta davant del canvi** abans que l'aferrament a un pla.    

Les principals metodologies àgils per el desenvolupament de software són: **kanban**, **scrum** o **programació extrema (XP)**.    

#### Metodologia Kanban     

Kanban, una paraula japonesa que combina «Kan» (visual) i «Ban» (tarjeta), reflexa l'essència del mètode: l'us de targetes visuals per representar tasques i el seu estat dins d'un projecte.   

<image width="500" src="https://github.com/user-attachments/assets/b33aee58-ca01-49c0-bca9-13c562fd968a"/>      

#### Passes clau per integrar Kanban en un entorn de treball

**1. Definir el flux de treball en cada projecte**    
El primer pas és crear un tauler visual accessible per tot l'equip, on es representen les diferents fases del flux de treball. Aquest tauler ha de tenir columnes que indiquin l'estat de les tasques, des del començament fins a la finalització. Cada tasca es representa mitjançant una targeta que es mou a través del tauler a mesura que avança per les diferents etapes del procés. Això permet que, amb una simple ullada, tot l'equip pugui conèixer l'estat dels projectes i assignar noves tasques de manera efectiva.    

Kanban es basa en el desenvolupament incremental, dividint el treball en parts més manejables. Cada targeta al tauler representa una part del treball i conté la informació necessària perquè l'equip entengui la càrrega de treball i les prioritats Aquest enfocament visual facilita la identificació de colls d'ampolla i assegura que el treball avanci de manera fluida a través de les diferents fases del projecte.

**2. Fases del cicle de producció**
Kanban es basa en el desenvolupament incremental, dividint el treball en parts més manejables. Cada targeta al tauler representa una part del treball i conté la informació necessària perquè l'equip entengui la càrrega de treball i les prioritats Aquest enfocament visual facilita la identificació de colls d'ampolla i assegura que el treball avanci de manera fluida a través de les diferents fases del projecte.

**3. Stop starting, start finishing**    
Aquest lema és fonamental a Kanban: prioritzar la finalització de les tasques en curs sobre l‟inici de noves tasques. Limitar el treball en curs és crucial per mantenir un flux de treball controlat i evitar la sobrecàrrega de l'equip. En centrar-se a completar tasques abans d'assumir-ne de noves, es millora l'eficiència i es redueix el risc d'errors.   

**4. Controlar el flux**    
Kanban no es limita a un sol projecte; es pot aplicar a múltiples projectes i tasques simultàniament. Això permet als equips gestionar un flux constant de treball, recopilant i analitzant la informació de cada targeta per fer un seguiment efectiu del progrés.    

#### Principis de la metodologia Kanban     

**1. Visualització de totes les tasques**     
El tauler de Kanban exposa totes les tasques de manera clara i accessible, permetent que cada membre de l'equip identifiqui ràpidament les seves responsabilitats i l'estat actual del projecte.    

**2. En procés**     
Més que un simple model de gestió, Kanban és un sistema de millora contínua, enfocat a assolir els objectius del projecte de manera més eficient i efectiva.    

**3. Priorització segons importància i urgència**     
Kanban fomenta un enfocament a la qualitat sobre la quantitat. Les tasques es realitzen de manera eficient i amb alta qualitat, eliminant el que és superflu i concentrant-se en el que realment importa per a l'èxit del projecte.    

**4. Seguiment del temps**     
La capacitat de prioritzar tasques entrants i gestionar imprevistos és una de les fortaleses de Kanban. En visualitzar el flux de treball, és possible ajustar les prioritats segons les necessitats canviants del projecte, garantint una resposta àgil a qualsevol nova demanda.     

#### Avantatges     

**Transparència**    
Els temps de lliurament es tornen més predictibles i fiables. Tot l'equip sap exactament quina és la seva tasca i en quina fase del cicle es troba, cosa que millora la coordinació i redueix la incertesa.     
**Evita tasques ineficients**     
Kanban ajuda a evitar la sobreproducció i ús ineficient de recursos. Això no només optimitza els materials disponibles, sinó que també redueix el malbaratament i millora l'eficiència global del projecte.      
**Control de les tasques**     
La metodologia facilita un control més precís de l'esforç i la planificació, cosa que resulta en una productivitat més gran. La rotació d'inventaris augmenta i la necessitat d'emmagatzematge es redueix optimitzant els recursos.     
**Flexibilitat**     
Amb un equip ben informat i enfocat, Kanban ofereix una resposta àgil a tasques imprevistes mantenint l'eficiència sense sacrificar la qualitat del treball.   

#### Metodologia SCRUM    

El marc “Scrum”, tal com el coneixem avui, es va introduir per primera vegada en un article de la Harvard Business Review el 1986 "El nou joc de desenvolupament de nous productes (The New New Product Development Game)", escrit per Hirotaka Takeuchi i Ikujiro Nonaka. Takeuchi i Nonaka van prendre el terme "Scrum" del rugbi, explicant que “com al rugbi, els membres de l'equip es passen la pilota entre si, a mesura que avancen com una unitat pel camp de joc”.    

<image width="500" src="https://github.com/user-attachments/assets/2c38d119-72be-4cd6-aa0b-c5186ebeb08d"/>     

El marc de Scrum és heurístic: es basa en l'aprenentatge continu i en l'ajust als factors fluctuants. Reconeix que l'equip no ho sap tot al principi d'un projecte i que evolucionarà al llarg de l'experiència. L'scrum està estructurat per ajudar els equips a adaptar-se de manera natural a les condicions i els requisits dels usuaris canviants, amb el canvi de prioritats integrat en el procés i cicles de llançament curts perquè l'equip pugui aprendre i millorar constantment.   

<image width="500" src="https://github.com/user-attachments/assets/969c4521-6208-4156-b382-8f64a9713ad8"/>     

La metodologia Scrum es basa en tres pilars: <mark>els esdeveniments, els rols i els artefactes.</mark>         

#### Esdeveniments SCRUM     

**1. Organitzar la feina pendent.** Per començar un sprint de Scrum, el líder de l'equip (també conegut com a Scrum Master) identificarà quina feina extreure de la llista de tasques pendents, és a dir, la feina que s'ha de realitzar.    

**2. Sprint Planning.** Es tracta de realitzar una sessió de planificació de l'sprint. Abans de començar l'sprint de Scrum, necessitem saber en què ens enfocarem. Durant la sessió de planificació de l'sprint, s'avaluarà en quina part del treball pendent se centrarà el teu equip durant aquest sprint de Scrum específic.    

**3. Inici de l'sprint de Scrum.** En general, un sprint dura dues setmanes, encara que podem tenir sprints més curts o més llargs depenent del que funcioni millor per a cada equip. Durant l'sprint, l'equip treballarà en les tasques pendents que s'han establert durant la sessió de planificació de l'sprint.    

**4. Daily Stand Up.** S'organizen reuniones diaries d'actualització de l'Scrum. La Daily Stand Up és una reunió diària per a l'equip de desenvolupament durant 15 minuts. L'objectiu fonamental d'aquestes reunions és planificar el treball de les hores següents i inspeccionar l'avenç del treball.    

**5. Sprint Review** Quan s'ha acabat l'sprint de Scrum, l'equip s'ha de reunir per fer una revisió de l'esprint. L'sprint review tindrà com a màxim una durada de 4 hores per a sprints d'un mes. Durant aquest temps, l'equip presentarà el treball "acabat" per a l'aprovació o la inspecció dels participants.      

**6. Sprint Retrospective** Al final de cada esprint, l'equip es pren un temps per analitzar com es va desenvolupar i què es podria millorar en el futur. 

#### Artefactes SCRUM     

**1. Product Backlog.** Product Backlog, el treball pendent del producte
El "Product Backlog" és l'artefacte Scrum que recull la llista del treball que cal fer. L'encarregat del Product Backlog és el "product owner" que ha de classificar els elements d'aquesta llista. Els elements de la llista del Product Backlog són opcions on l'equip pot treballar durant un sprint de Scrum. Els encarregats del projecte han de reordenar i actualitzar sovint el treball pendent del producte, en funció de la nova informació i la llista de requisits que obtinguin dels clients, del mercat o de l'equip del projecte.     

**2. Sprint Backlog.** L'Sprint Backlog representa la sèrie de treballs o productes amb què l'equip s'ha compromès durant l'sprint de Scrum. Aquests elements s'extreuen de la llista de treball pendent del producte durant la sessió de planificació de l'sprint.      

**3. Increment del producte.** L'increment del producte és el que lliuraràs al final de cada sprint. Aquest artefacte Scrum pot consistir en un nou producte o funció, una millora o correcció d'errors, o qualsevol altra cosa depenent del teu equip. L'increment es presentarà durant la revisió de l'sprint. En aquest moment, es lliurarà o no en funció del que els participants de l'Scrum pensin sobre l'increment i pel que fa a si està “Acabat” o no. 

#### Rols d'SCRUM    

**1. Product Owner.** El "Product Owner" o responsable del producte, és la persona a càrrec de la llista de feina pendent del producte (product backlog). Està connectat a les necessitats de l'usuari i es centra a transmetre el punt de vista de l'usuari a l'equip i a altres executius involucrats. Els bons responsables de productes aporten claredat sobre què és el següent que cal lliurar segons la seva importància. En última instància, haurien de ser ells els que decideixin quan alguna cosa està a punt per ser lliurada (amb una tendència a fer lliuraments amb freqüència).    

**2. Scrum Master.** L'"Scrum Master" és la persona que dirigeix ​​els diferents esdeveniments de l'Scrum. Considereu-l'ho el gerent del projecte i facilitador de Scrum. L'Scrum Master ha de promoure les reunions diàries d'actualització i organitzar les reunions de planificació, revisió i anàlisi retrospectiva de l'sprint.     

**3. Equip Scrum.** L'equip de Scrum són totes les persones que estan treballant a l'sprint. Els membres de l'equip han d'autoorganitzar-se i ser col·laboratius per assolir l'objectiu de Scrum de millora contínua.      

#### Principis de la metodologia SCRUM     

**Control sobre el procés empíric.** Els equips Scrum creuen en la transparència, la inspecció i l'adaptació.     

**Autoorganització.** Tot i que l'equip Scrum tindrà rols i regles, cada membre Scrum està facultat per assumir la responsabilitat de les seves tasques i el seu treball. A Scrum es creu que la responsabilitat compartida produeix equips més creatius i dinàmics.     

**Col·laboració.** L'equip obtindrà els millors resultats si treballa en conjunt durant i després de l'sprint de Scrum.     

**Priorització basada en valors.** L'objectiu de l'sprint de Scrum és oferir el valor comercial més gran.     

**Durada limitada (timeboxing).** El procés Scrum té diverses activitats basades en el temps, com ara l'sprint en si, les reunions diàries d'actualització i l'anàlisi retrospectiva.     

**Desenvolupament iteratiu.** A Scrum, el teu primer producte no serà perfecte.     

#### Valors de la metodologia SCRUM     

La metodologia SCRUM no es pot entendre sense tenir en compte els seus valors:     

**Compromís:** L'equip Scrum és una unitat i els membres de l'equip han de confiar entre si. Els membres de l'equip Scrum estan compromesos amb l'sprint durant la durada i dedicats a la millora contínua per trobar la millor solució.     

**Valor:** Durant un Scrum, l'equip pot trobar problemes difícils que no tenen una resposta exacta. Els equips Scrum tenen el valor de fer preguntes obertes i difícils i respondre amb sinceritat per arribar a la millor solució.    

**Enfocament:** Durant qualsevol sprint de Scrum, l'equip Scrum farà treballs extrets d'una llista de tasques pendents del producte. L'equip Scrum es centra en el treball que han triat de la llista de treball pendent per fer els lliurables al final de cada esprint.      

**Actitud receptiva:** No tot anirà sobre rodes durant l'Scrum. Els membres de l'equip Scrum han d'estar oberts a noves idees i oportunitats que els ajudin a aprendre individualment i a millorar el seu producte o procés.      

**Respecte:** La col·laboració és la clau per entendre què és Scrum, i per donar suport a la col·laboració en equip, els membres de l'equip han de respectar-se entre si, respectar a l'Scrum Master i el procés Scrum.     

### Arquitectura de programari         

#### Definició.     

L'arquitectura, referida al programari, és un concepte que sorgeix ja als anys 60 i es refereix a una planificació basada en models, patrons i abstraccions teòriques, a l'hora de fer una peça de programari de certa complexitat i com a pas previ a qualsevol implementació. D'aquesta manera es disposa d'una guia teòrica detallada que ens permet entendre com encaixaran cadascuna de les peces del nostre producte o servei.      
Per tant, en arquitectura anomenem patró qualsevol solució general i reutilitzable per a problemes recurrents en enginyeria del programari en un context donat, són similars als patrons usats en la programació, però orientats específicament a l'estructura a un nivell superior i més genèric.      

A l'hora d'escollir un patró d'arquitectura sempre cal pensar en una sèrie de qüestions que determinen l'ús final que donarem al nostre programari:

**Cost:** Hi ha certs patrons més complexos, que requereixen més infraestructura i el desenvolupament dels quals pot ser més irregular, per tant, hem de saber quant estem disposats a invertir primer en el desenvolupament de la nostra aplicació.      
**Temps de desenvolupament:** Igualment, i molt relacionat amb això, ens hem de preguntar quant de temps disposem per desenvolupar el producte, i com de prop es trobaria la data de lliurament o de sortida al mercat.     
**Nombre d'usuaris:** Sens dubte un dels ítems crítics a l'hora de desenvolupar el producte és preguntar quin tipus de producte és i quants usuaris suporta. Funciona a través de web? És stand-alone? Ha de suportar càrregues elevades per disseny?, aquestes preguntes poden declinar-nos a triar patrons més o menys distribuïts, passant, per exemple, d'un de menys distribuït com el de capes al més distribuït o broker.     
**Nivell d'aïllament:** Un altre factor important que cal tenir en compte és si el nostre producte funciona de forma aïllada a la resta de productes de l'usuari o si s'ha d'integrar o permetre integracions de tercers. Algunes arquitectures, com la de capes, són més tancades i podrien dificultar aquestes integracions si ho escollim sobre d'altres.     

#### Patró Client-Servidor     

El patró client servidor és molt usat sobretot en el disseny de webs i serveis en línia, i es basa en el concepte de l'existència d'un servidor (que proporciona el servei) i una sèrie de clients, que demanen al servidor i reben una resposta del mateix.    

<image width="500" src="https://github.com/user-attachments/assets/2f50e92b-6702-4089-b017-a4c8c34305f9"/>    

#### Avantatges:

**Centralització:** Que tots els recursos disponibles s'hagin centralitzat en un únic punt, cosa que fa més senzill la seva administració i més difícil per a un client l'ús d'accions perjudicials.    
**Escalabilitat:** En funcionar de manera independent és més senzill millorar cada peça de manera separada o afegir nous nodes a la xarxa creada.    
**Manteniment simplificat:** En funcionar de manera independent i amb separació clara de responsabilitats, és més senzill mantenir cadascuna de les peces i fins i tot poder traslladar amb senzillesa el servidor a nou maquinari/programari si fos necessari.    

#### Desavantatges:     

**Disponibilitat:** En dependre d'un servidor per satisfer les peticions dels clients es requereix que aquest estigui actiu i disponible a cada moment, una caiguda del servidor o fins i tot una congestió a causa de la quantitat de peticions de clients resulta en una pèrdua de funcionalitat absoluta del servei.    
**Requisits:** Com que ha de satisfer un gran nombre de peticions, el programari i el maquinari del servidor són determinants a l'hora d'usar aquest patró, i fer servir algun deficient impactarà negativament en el funcionament del nostre sistema.     
**Distribució:** El client no té físicament el producte ni té accés als recursos utilitzats, qualsevol caiguda del servidor implicarà que el client no pugui accedir a la feina en curs.    

#### Patró de capes     

En aquest patró se subdivideix l'estructura del programa en un nombre de capes que representen una subtasca, cadascuna pertanyent a un nivell d'abstracció diferent. Cada capa està dissenyada per proporcionar un servei a la següent capa de més nivell. El model més utilitzat és el model de 3 capes.

<image width="250" src="https://github.com/user-attachments/assets/25184a0d-c8c4-4272-8aff-64129e1def24"/>    

#### Avantatges:     

**Capacitat de testeig:** En tenir cada capa per separat la implementació del testing és molt elevada respecte a altres patrons, ja que és possible fer tests sobre cada capa de manera separada.     
**Facilitat de desenvolupament:** A causa de l'alta distribució és molt més senzill coordinar un equip per desenvolupar-lo, ja que cada membre o equip té clar l'objectiu de cada capa i només cal crear una interfície clara de comunicació entre elles.    

#### Desavantatges:    

**Rendiment:** Com que cada funcionalitat està en una capa diferent normalment aquest patró pateix de menor rendiment que altres pel fet que qualsevol petició ha de travessar de forma individual cada capa de disseny.     
**Escalabilitat:** Com que cada capa depèn de l'anterior i de la interfície entre elles, modificar un programari que utilitzi aquest patró pot ser tediós i costós ja que per modificar qualsevol de les capes cal fer canvis en totes les anteriors, això es pot solucionar subdividint les capes en mòduls, però de qualsevol manera implica més esforç respecte a altres patrons.    

#### Patró master-slave      
Aquest patró consisteix en dos grups, el primer és anomenat el mestre (màster) i l'altre el grup d'esclaus (slaves). Els esclaus realitzen la tasca proposada pel mestre, computen els resultats i els envien novament a aquest, qui els presenta, emmagatzema o processa. Això es fa així per tenir una part que autoritza i dirigeix ​​els càlculs necessaris i altres parts que el processen de manera agnòstica a aquestes decisions.     

<image width="400" src="https://github.com/user-attachments/assets/aa01c289-ac96-4f57-8179-3ab176eea620"/>    

#### Avantatges    
**Gestió centralitzada:** Aquest patró destaca per al disseny de tasques multitasca ja que permet dividir les tasques en diferents mòduls que poden ser executats de forma independent.     
**Control:** En partir totes les tasques d'un únic node orquestrador, es manté més control ja que les tasques s'executen de manera independent i reben el context i el processament final d'un únic punt de l'execució.    
**Escalabilitat:** Essent totes les tasques executades de forma independent les unes de les altres és possible escalar fàcilment el sistema, de manera que afegir nous nodes esclaus s'acabi traduint en un més que possible augment del rendiment.     

#### Desavantatges      
**Implementació:** Per com aquest sistema ha de funcionar, independentment unes tasques d'altres, no sempre és possible implementar-lo per a tots els projectes, ja que per això ha d'existir la possibilitat de dividir-lo en mòduls que puguin actuar aïllats de l'execució principal del programa.     
**Dependència:** En molts casos una implementació d'aquest patró implica una forta dependència amb el sistema on s'hagi implementat que moltes vegades fa difícil portar-lo a altres màquines diferents.    

#### Patró model-vista-controlador (MVC)
Aquest famós patró, també conegut com a patró MVC, divideix una aplicació interactiva en tres parts diferenciades:     
- Model: Conté la funcionalitat central i les dades.     
- Vista: Mostra la informació a l'usuari, sempre és possible definir una o més vistes per a una mateixa aplicació.     
- Controlador: Maneja l'entrada de l'usuari. Això es fa per separar les representacions internes de la informació de les maneres en què es presenta i s'accepta la informació de l'usuari. D'aquesta manera es desacoblen els components i permet una reutilització eficient del codi.     
Aquest patró és molt popular en el desenvolupament d'aplicacions web, tant en el cas de la part del darrere (back-end) com la frontal (front-end), essent el patró base de molts frameworks coneguts com són el cas d'Angular i en algun llenguatge com Java amb el framework Spring.     

<image width="400" src="https://github.com/user-attachments/assets/293d63ab-23b8-4348-8369-0d5229b21128"/>    

#### Avantatges:    
**Fàcil col·laboració:** En separar fortament responsabilitats és possible desenvolupar moltes noves característiques sense necessitat moltes vegades de tocar totes les peces implicades, de manera que la col·laboració entre diferents desenvolupadors s'amplifica notablement.     
**Aplicacions multi-vista:** En aïllar les vistes de la resta de la lògica de l'aplicació és possible presentar les mateixes funcionalitats en diferents vistes que es poden adreçar fins i tot a diversos dispositius diferents.      

#### Desavantatges:     
**Complexitat:** És un patró complex que requereix que els desenvolupadors implicats tinguin molt clars els conceptes de responsabilitat assignats a cadascuna de les tres parts implicades.     
**En ocasions lent:** En comparació amb altres patrons desenvolupar amb aquest pot implicar tocar moltes i diverses peces i haver de seguir un flux de treball tancat que de vegades dificulta afegir canvis que per a qualsevol altre desenvolupament basat en un altre patró serien senzills.    

#### Patró broker     

Aquest patró s'utilitza per estructurar sistemes distribuïts amb components desacoblats. Aquests components poden interactuar entre si mitjançant la invocació de serveis remots de manera que publiciten les seves capacitats, sol·liciten un servei i un component, anomenat broker, s'encarrega de coordinar la comunicació entre els components. És per tant possible veure la seva similitud amb el patró master-slave.    

<image width="300" src="https://github.com/user-attachments/assets/74922f13-c728-4535-998c-0bbabd1fd0e4"/>     

#### Avantatges:     

**Escalabilitat:** Igual que el patró master-slave en ser totes les tasques executades independents les unes de les altres és possible escalar fàcilment el sistema i només cal disposar de nous servidors que puguin processar les peticions del broker.      
**Rendiment:** Com que consisteix en un gran nombre de nodes connectats al que simplement actua com un pont amb el client el rendiment pot mantenir-se sempre en altes escales ja que és possible redistribuir si és necessari i processar grans càrregues de peticions en moments de saturació.     

#### Desavantatges:     
**Cost:** Evidentment per implementar aquest sistema cal tenir un gran nombre de servidors, que han de ser mantinguts independentment, amb diferents peces de programari distribuïdes entre ells.      
**Manteniment:** A diferència d'un sistema centralitzat, aquest sistema distribuït implica que qualsevol falla es pot deure a qualsevol peça, igualment realitzar tasques de manteniment a la màquina broker, per exemple, pot implicar temps sense disponibilitat de servei.     










