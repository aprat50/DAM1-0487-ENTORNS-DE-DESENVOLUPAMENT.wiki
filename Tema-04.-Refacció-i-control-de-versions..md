## OPTIMITZACIÓ DE PROGRAMARI            
### REFACCIÓ DE CODI      

La refacció permet al programador realitzar canvis en el codi sense modificar el comportament de l'aplicació.   
S'empra per crear un codi més clar i senzill, facilitant la posterior lectura o revisió d'un programa. Es podria entendre com el manteniment del codi, per facilitar la seva comprensió, però sense afegir ni eliminar funcionalitats.      
Refactoritzar codi consisteix a crear un codi més net.    
La refacció ha de ser un pas aïllat en el disseny d'un programa. Hem d’evitar introduir errors de codi en reescriure o modificar algunes parts d'aquest. Si després de refactoritzar hem alterat el funcionament del codi, hem comès errors en refactoritzar. 
Es refactoritza per a:     
– Netejar el codi, millorant la consistència i la claredat.    
– Manteniment del codi, sense corregir errors ni afegir funcionalitats.     
– Eliminar el codi "mort", i modularitzar.     
– Facilitar el futur manteniment i modificació del codi.      

Alguns dels mètodes de refacció més comuns serien:         

- Canviar el nom d’un atribut, mètode, classe, etc.     
- Moure una classe, mètode, etc.    
- Extreure una variable o constant.    
- Convertir una variable local en un camp.    
- Extreure una interfície.    
- Extreure el mètode.    
- Canviar la signatura d'un mètode o funció (canviar el nom o el nombre de paràmetres que rep).     
- Inline code. Ens permet ajustar una referència a una variable o mètode en una sola línia de codi. (ajunta declaració, inicialització i crida).     


En efectuar una operació de refacció s’actualitzen totes les referències de manera que no hi ha cap conflicte.           

La majoria d'IDE porten integrades eines de refracció. Per exemple, Visual Studio, Visual Studio Code, l'Eclipse o Netbeans. 
Exemple en el Visual Studio:           

<image src="https://github.com/user-attachments/assets/9203b779-93ae-4b6e-ae24-7823dd2f9ee1" width="600"/>      

Generalment, el mateix editor de l'IDE ens mostrarà alguna icona que estarà associada a les eines de refacció, o bé, polsant alguna combinació de tecles (shortcut keys). Per exemple, en Visual Studio Code se'ns mostra una icona amb una bombeta, o bé podem polsar la combinació de tecles "Ctrl + ." perquè ens mostri les opcions de refacció per al codi seleccionat.     
Exemple en el Visual Studio Code:     

<image src="https://github.com/user-attachments/assets/6152211f-ac55-49d3-bc38-940f8a9b50c9" width="600"/>      

### OPTIMITZACIÓ DE PROGRAMARI AMB IA (INTEL·LIGÈNCIA ARTIFICIAL)     

En els darrers anys la millora, desplegament i evolució de la IA ha impactat en molts àmbits de la nostra vida, tant en l'àmbit personal com en el laboral, alterant fins i tot la forma de treballar. En un dels àmbits en què ha tingut més impacte és en el del desenvolupament d'aplicacions. Alguns IDE ja incorporen alguna IA en les seves darreres versions.     
La IA pot ser utilitzada en molts aspectes en el procés de desenvolupament de codi. Des del punt de vista dels entorns de desenvolupament les eines que més ens interessen són les de generació de codi (code generation) o assistents de codi (code assistant)     
Aquestes eines estan dissenyades per comprendre el context del nostre codi i oferir recomanacions intel·ligents mentre escrius. Poden autocompletar fragments de codi, suggerir mètodes i funcions rellevants, proporcionar exemples de codi i molt més.    
El secret darrere d'aquestes eines radica en els algoritmes d'intel·ligència artificial (IA) i aprenentatge automàtic (ML) que s'entrenen amb una gran quantitat de dades de codi font existent.      
Aquests models d'IA analitzen patrons en el codi per comprendre com s'estructuren els programes i com s'utilitzen diferents elements del llenguatge de programació.       

Dues de les eines més importants respecte a la generació de codi o assistents de codi són:

- [Github Copilot](https://github.com/features/copilot)       
- [TabNine](https://www.tabnine.com/)     

Totes dues eines proporcionen les següents funcions:     

- Autocompletat intel·ligent.      
- Suggeriments de codi.      
- Suggeriments de documentació.    
- Suport multiplataforma. Disponibles mitjançant extensions per varis IDE.
- Compatibilitat amb múltiples llenguatges. Són compatibles amb una alta gamma de llenguatges de programació.    
- Aprenentatge continu. 
- Github Copilot a més, com a eina pròpia de Github, s'integra amb aquest sistema de control de versions.     

Exemple, chatbot en línia dins del mateix editor de Visual Studio Code.     

<image src="https://github.com/user-attachments/assets/3db1f8e1-c61e-49f5-9a56-bbb949d67d16" width="650"/>    

Exemple, codi explicat per Github Copilot en Visual Studio Code. (opció Explain)     

<image src="https://github.com/user-attachments/assets/4c97e47f-b292-4ede-9a35-e2368060465c" width="500"/>     

Exemple, codi 'arreglat' per Github Copilot en Visual Studio Code. (opció Fix)        

<image src="https://github.com/user-attachments/assets/508971a9-7166-4f9e-bff4-78ecae376f86" width="650"/>      

### CONTROL DE VERSIONS         

Les eines de control de versions permeten mantenir un registre dels canvis de documents al llarg del temps.    
Pot ser un registre de canvis i qui els ha fet.     

En guardar un registre de versions permet tornar a versions anteriors.      
1. Permeten desfer errors     
2. Detectar en quin moment es van introduir     
3. Tornar a una versió per replantejar el projecte    

Els programes de control de versions estan pensats per treballar amb fitxers de codi (text). En aquests fitxers és senzill detectar els canvis respecte
versions anteriors. Així poden guardar un registre de canvis, no de fitxers.     

Els programes de control de versions són imprescindibles per projectes complexos en què intervenen diversos desenvolupadors, l'estructura del projecte és complexa, es fan canvis constants. Així i tot, és recomanable per a qualsevol mena de projecte.     

### REPOSITORI    

En els programes de control de versions el **repositori** és el "magatzem" on es desen els conjunts de canvis. Generalment és una carpeta amb informació dels fitxers i dels canvis.    
Cada cop que s’afegeixen canvis al codi es guarden al repositori i s’identifiquen amb un codi. Permet recuperar una versió concreta a partir del codi de versió.      

Existeixen tres tipus de repositoris:        

- **Repositoris locals**: Estan en una carpeta en el mateix ordinador on hi ha el codi.   
- **Repositoris remots**: Estan en una carpeta d’un servidor.    
- **Repositoris distribuïts**: Hi ha diversos repositoris relacionats.    

<image src="https://github.com/user-attachments/assets/24a41bb9-e073-44c4-a263-2c734df9e0d0" width="300"/>     

Existeixen dues arquitectures en els sistemes de control de versions:     

- Sistemes de control de versions centralitzats.     
- Sistemes de control de versions distribuïts.     

<image src="https://github.com/user-attachments/assets/7a94cceb-c148-4dfd-8d4b-105f232f39d0" width="500"/>      

#### SISTEMES DE CONTROL DE VERSIONS CENTRALITZATS (CVCS)

En un sistema de control de versions centralitzat un servidor actua com el repositori centralitzat principal que emmagatzema totes les versions de codi. En utilitzar el control de font centralitzat, cada usuari realitza les confirmacions directament a la branca principal, és un sistema que sol funcionar bé per equips petits, perquè els membres de l'equip tenen la capacitat de comunicar-se ràpidament perquè no hi hagi dos desenvolupadors que vulguin treballar amb la mateixa peça de codi simultàniament.    
En tractar-se d'un model client-servidor, un flux de treball centralitzat permet bloquejar arxius, de manera que qualsevol part del codi que s'estigui comprovant en aquell moment no serà accessible pels altres, això garanteix que només un desenvolupador pugui contribuir al codi a la vegada. Els membres de l'equip utilitzen branques per contribuir al repositori central, i el servidor desbloquejarà els arxius després de les fusions.     

Alguns exemples són:    

* Concurrent Versions System (CVS)    
* Perforce     
* Subversion (SVN)    
* Microsoft Team Fundation Server (TFS), ara anomenat Azure DevOps Server.    

<image src="https://github.com/user-attachments/assets/3e24a48c-734a-459c-bd71-6c733bc5443e" width="400"/>    

#### SISTEMES DE CONTROL DE VERSIONS DISTRIBUÏTS (DVCS)     

Un sistema de control de versions distribuït (DVCS) porta una còpia local del repositori complert a la computadora de cada membre de l'equip, perquè puguin confirmar, ramificar i fusionar de forma local. El servidor no necessita emmagatzemar un arxiu físic per cada branca, només necessita les diferències entre cada confirmació.
Els sistemes de gestió de codi font distribuïts, reflecteixen el repositori i tot el seu historial com una còpia local en discs durs individuals.   

Alguns exemples són:    
* Git     
* Mercurial    
* Bazaar     

<image src="https://github.com/user-attachments/assets/c3a677c5-2a8d-42a8-9bbc-0e2b6e7a1ad9" width="500" />    

### TRONC I BRANQUES    

El tronc és on es pugen les revisions.   

<image src="https://github.com/user-attachments/assets/168ffa64-7132-4048-9b56-3f3c5165c6cc" width="500"/>     

Els gestors de versions permeten crear branques que són canvis que es guarden a part del tronc. Aquestes branques permeten mantenir diferents fils de  programació.     

<image src="https://github.com/user-attachments/assets/751a0cc8-0e5b-4dfb-9f82-39b7c741a4e5" width="500"/>     

### TERMINOLOGIA      

- **Repositori (repository o depot)**: fa referència al lloc on es guarden els fitxers actuals i l’històric de canvis.     

- **Branca (branch)**: és una bifurcació del tronc o branca mestra  de l’aplicació que conté una versió independent de l’aplicació i a la qual poden aplicar-se canvis sense que afectin ni el tronc ni altres branques.        

- **Còpia de treball (working copy)**: fa referència a la còpia local  dels fitxers que s’han copiat del repositori, que és sobre la  qual es fan els canvis (és a dir, s’hi treballa, d’aquí el nom)  abans d’afegir aquests canvis al repositori.      

- **Bifurcació (fork)**: consisteix a crear un nou repositori a partir d’un altre. Aquest nou repositori, al contrari que en el cas de la clonació, no està lligat al repositori original i es tracta com un  repositori diferent.        

- **Clonar (clone)**: consisteix a crear un nou repositori que és una còpia idèntica d’un altre, ja que conté les mateixes revisions.       

- **Pujar (commit o check in)**: és afegir els canvis locals al  repositori. Cal destacar que no els envia al servidor; els canvis  queden emmagatzemats al repositori local que s’ha de sincronitzar.      
   
- **Baixar (check out)**: és copiar a l’àrea de treball local una versió des d’un repositori local, un repositori remot o una branca diferent.      

- **Pull o fetch**: és l’acció que copia els canvis d’un repositori (habitualment remot) en el repositori local. Aquesta acció pot provocar conflictes.      

- **Push**: són accions utilitzades per afegir els canvis del repositori local a un altre repositori (habitualment remot).  Aquesta acció pot provocar conflictes.      

- **Canvi (change o diff)**: representa una modificació concreta d’un document sota el control de versions.       

- **Sincronització (update o sync)**: és l’acció de combinar els canvis fets al repositori amb la còpia de treball local.       

- **Conflicte (conflict)**: es produeix quan s’intenten afegir canvis a un fitxer que ha estat modificat prèviament per un altre usuari. Abans de poder combinar els canvis amb el repositori s’haurà de resoldre el conflicte.      

- **Bloqueig (lock)**: alguns sistemes de control de versions en lloc d’utilitzar el sistema de fusions el que fan és bloquejar els fitxers en ús, de manera que només pot haver-hi un sol usuari modificant un fien un moment donat.      

- **Fusionar (merge o integration)**: és l’acció que es produeix quan es volen combinar els canvis d’una branca amb una altra. Pot generar comflictes.	  

- **Versió (version o revision)**: és el conjunt de canvis en un  moment concret del temps. Es crea una versió cada vegada  que s’afegeixen canvis a un repositori.     

- **Etiqueta (tag, label o baseline)**: permet afegir una etiqueta a  una pujada per poder identificar aquesta pujada concreta.      

- **Tornar a la versió anterior (revert)**: descarta tots els canvis produïts a la còpia de treball des de l’última pujada al repositori local.       

