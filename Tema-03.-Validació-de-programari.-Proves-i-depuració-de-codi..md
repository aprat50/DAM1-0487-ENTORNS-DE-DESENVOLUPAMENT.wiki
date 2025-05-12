## OPTIMITZACIÓ DE PROGRAMARI     

## PROVES DE SOFTWARE     

### PERQUÈ FER PROVES?    

És molt important realitzar proves abans de lliurar la versió definitiva de l'aplicació desenvolupada. Una aplicació informàtica no pot arribar a les mans d’un usuari final amb errades, ja que donarà la sensació de manca de professionalitat. El fet que una aplicació tingui errades disminuirà la confiança per part dels usuaris, i pot afectar a oportunitats futures.    

### EL FACTOR HUMÀ EN EL DESENVOLUPAMENT DE PROGRAMARI    

L’equip	de treball d’un projecte informàtic pot cometre errades. Les errades es	podran donar a qualsevol de les fases del projecte (anàlisi, disseny, codificació …).     
Algunes d’aquestes errades seran més determinants que d’altres i tindran més o menys implicacions en el desenvolupament futur del projecte.    
Un error no detectat a l’inici del desenvolupament d’un projecte pot arribar a necessitar cinquanta vegades més esforços per ser solucionat que si és detectat a temps. 
En un projecte de desenvolupament de programari està estipulat que es dedica entre um 30% i un 50% del cost de tot el projecte a la fase de proves.      
  

### QUE SÓN LES PROVES?    

- Les proves de software són tècniques que permeten verificar i validar un producte de software.    
      
- Les proves s'han de realitzar durant les diferents etapes del model iteratiu i incremental.     

<image src="https://github.com/user-attachments/assets/714f9b5c-d026-4892-80df-56c90b593d22" width=600/>

### PLANIFICACIÓ DE LES PROVES    

- Cal anar desenvolupant proves al llarg de totes les fases del projecte informàtic.           
    
- Existeix una guia per el pla de proves establerta a la normativa *IEEE 829-2008 *"Standard for Software and System Test Documentation"*.   

- Alguns continguts del pla de proves són:   

  - **Identificador del pla de proves**: p.ex. PlaClients     

  - **Descripció del pla de proves**: Abast, tipus, propietats, elements a provar,...      

  - **Elements del programari a provar**: Programari a tenir en compte en el pla de proves.     

  - **Elements del programari que no s’han de provar**.     

  - **Estratègia del pla de proves**: Tècnica capsa blanca o de capsa negra, eines a utilitzar,...      

  - **Definició de la configuració del pla de proves**: Sota quines condicions es pot alterar, finalitzar, suspendre o repetir el pla de proves.      

  - **Documents a lliurar**: Informació d’èxit o fracàs.      
  
  - **Tasques especials**: Tasques necessàries per preparar i executar les proves.      

  - **Recursos**: Recursos que cal per dur a terme el pla de proves.      

  - **Responsables i responsabilitats**: Responsables de cada pla de proves.      
  
  - **Calendari del pla de proves**: S’hi descriu també les tasques a realitzar, dependències, responsables, dates d’actuació, durada, fites del pla de proves. És habitual elaborar un Diagrama de Gantt.     
  
<image src="https://github.com/user-attachments/assets/f3561fe0-0dcf-4053-97d2-3bef28714022" width=450/>

### TIPUS DE PROVES     

Durant la fase de desenvolupament i posada en producció d'una aplicació es faran diferents tipus de proves. A continuació es descriuen les més habituals:    

  - Proves unitàries
  - Proves d’integració
  - Proves d’acceptació
  - Proves de sistema
  - Proves de validació

<image src="https://github.com/user-attachments/assets/3b6ad8ab-6cd2-421e-a215-db3ae1b4b17d" width="400"/>

#### PROVES UNITÀRIES     

- Són el tipus de proves de més baix nivell.      
- Es duen a	terme a	mesura que es va desenvolupant el projecte.     
- Les efectuen els mateixos programadors.     
- Tenen com a objectiu la detecció d’errors en les dades, en els algorismes i en la lògica d’aquests.      
- Les proves unitàries es podran dur a terme segons	un enfocament estructural (proves de capsa blanca) o segons un enfocament funcional (proves de capsa negra).  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bab47425-f005-4ac6-9a0e-9643c85f786f"/>       

#### PROVES UNITÀRIES DE CAPSA BLANCA     

Les proves de caixa blanca es centren en validar l'estructura interna d'un programa. Es necessita tenir el coneixement del codi i és recomanable fer un diagrama de flux per orientar-se.     

Es poden fer les següents proves:     

- Camí simple -> Dissenyar un cas de prova per a cada camí independent, de manera que executi almenys una vegada cada sentència.     
- Condicions -> Dissenyar una cas de prova per a cadascuna de les condicions del programa que s’avaluen a cert/fals.     
- Bucles -> Dissenyar els casos de prova de manera que s’intenti executar un bucle en diferents situacions límit.      

<image src="https://github.com/user-attachments/assets/280df212-524b-4596-97f2-edba90b9c736" width=450/> 

Passes per la prova del camí simple:     

- Obtenir un graf de fluxe a partir del disseny o del codi.       
- Obtenir la **Complexitat Ciclomàtica** del graf de fluxe.     
- Definir un conjunt bàsic de camins independents.      
- Determinar els casos de prova que permeten l’execució dels camins anteriors.      
- Executar cada cas de prova i comprovar que els resultats són els desitjats.     

COMPLEXITAT CICLOMÀTICA:     

És una mesura que determina el número màxim de camins independents d’un mòdul d’un programa.         
      
**CC = E – N + 2**        

E: Nombre de branques           
N: Nombre de nodes        

> Exemple       
> <img width="400" alt="image" src="https://github.com/user-attachments/assets/63631aa3-9b0a-472e-99a5-9673ceb9653d" />
> <image src="https://github.com/user-attachments/assets/31302068-ece4-472a-9da2-09ec947df543" width=300/>     
> Camins: CC= 8 branques - 7 nodes + 2 = 3     
>   
> Així, els  tres recorreguts que s’haurien de  tenir en compte són:           
> Camí 1: 1 – 2 – 3 – 4 – 5 – 6 – 2 – 7     
> Camí 2: 1 – 2 – 3 – 4 – 6 – 2 – 7     
> Camí 3: 1 – 2 – 7     
> Ara cal generar el codi que recorri els tres camins.      

Si es preparen casos de prova que originin l’execució de tots els camins es pot estar raonablement segurs que es cobreixen instruccions i decisions.      

Relació entre la **Complexitat ciclomàtica** i risc:     

<image src="https://github.com/user-attachments/assets/f29ef8cf-f191-4b2b-80aa-f0427f14a530" width="500"/>

#### PROVES UNITÀRIES DE CAPSA NEGRA    

Les proves de caixa negra es centren en validar els requisits funcionals sense fixar-se en el funcionament intern del  programa o funció. Aquestes proves proven la funcionalitat del  programa, per al qual es dissenyen casos de prova que comprovin les especificacions del programa.     

Cal identificar les condicions, restriccions i continguts de les entrades i les sortides de les funcions a avaluar.     

<img width="433" alt="image" src="https://github.com/user-attachments/assets/040ad768-90b7-4e62-8b16-f953c5cdc57c" />     

> Exemple:    
> Funció que retorna el mes a partir d’un valor numèric:     
> <img width="300" alt="image" src="https://github.com/user-attachments/assets/d34e3310-11e8-42f3-b8e1-71e86e3b5cb4" />         
> Cal seleccionar alguns valors que siguin representatius per a fer les proves:        
> ..., -2, -1, 0 Valors invàlids   
> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12  Valors vàlids    
> 13, 14, 15, ... Valors invàlids.     

**Tècnica de la Partició d'Equivalència**: aquesta tècnica divideix el camp d'entrada en classes de dades que tendeixen a exercitar determinades funcions del software. 
Representa un conjunt de valors vàlids i no vàlids.    

Si un paràmetre d'entrada ha d'estar comprès en un cert rang, apareixen 3 classes d'equivalència: por sota, en i por sobre del rang.           
Si una entrada requereix un valor concret, apareixen 3 classes d'equivalència: por sota, igual i por sobre del valor concret.     
Si una entrada requereix un valor d'entre els d'un conjunt, apareixen 2 classes d'equivalència: en el conjunt o fora d'ell.     
Si una entrada es booleana, hi ha 2 classes d'equivalència: si o no.     

<image src="https://github.com/user-attachments/assets/a35fdd07-2033-44ab-9e29-0c83a9cde9fd" width="400"/>        

#### PROVES D'INTEGRACIÓ      

Permeten comprovar la interacció entre els diferents mòduls d'un programa i les seves dependències.      
Una vegada s’han comprovat els components individuals del programa i s’ha garantit que no contenen errors, caldrà integrar-los per tal de crear un sistema complet que també haurà de ser provat.     
Les proves d'integració poden ser:     
- Incrementals ascendents: Provem primer els components de mes baix nivell. A continuació els de més alt nivell.
- Incremental descendent: Primer provem la part de més alt nivell i després la part de més baix nivell.    

Sovint utilitzem *stubs* parts de codi que 'simulen' les parts de baix nivell.    

> Exemple    
> BEGIN     
> Temperature = ThermometerRead(Outside)       
> IF Temperature > 40 THEN    
>    PRINT "It's HOT!"     
> END IF     
> END    
>       
> BEGIN ThermometerRead(Source insideOrOutside)       
>     RETURN 28     
> END ThermometerReadv          

<image src="https://github.com/user-attachments/assets/db6c5479-ebe6-4e0c-bfc9-51cd84ff480a" width="400"/>     

#### PROVES D'ACCEPTACIÓ     

Són proves que tenen com a objectiu comprovar el rendiment i la integritat de l’aplicació ja acabada amb dades reals. 
Es tracta de simular l’entorn d’explotació de  l’aplicació. L’objectiu de la prova d’acceptació és obtenir l’aprovació del client sobre la qualitat de 
funcionament del sistema  desenvolupat i provat.
En classifiquen en:    
  - Alfa: Consisteixen a convidar el client que vingui a l’entorn de desenvolupament a provar el sistema. Es treballa en un entorn controlat i el client 
sempre té un expert a mà per ajudar-lo a usar el sistema i per analitzar els resultats.     
    
  - Beta: Es fan després de les proves alfa i es desenvolupen en l’entorn del client, un entorn que és fora de control per al desenvolupador i l’equip de treball. El client es queda tot sol amb el producte i es tracta de trobar els errors, dels quals informarà el desenvolupador.           

#### PROVES DE SISTEMA I SEGURETAT     

Serveixen per validar l’aplicació una vegada aquesta hagi estat integrada en el seu entorn de treball. En aquest tipus de proves podem trobar diferents subtipus:    

- **Proves de rendiment**: Valoraran els temps de resposta de la nova aplicació, l’espai que ocuparà en disc, el flux de dades que generarà. *Per exemple, es pot probar un programa per identificar si compleix amb la quantitat de peticions concurrents que s'estableix des de l'inici.*
- **Proves de resistència**: Valoraran la resistència de l’aplicació per a determinades situacions del sistema. En aquests tipus de proves s'envien peticions a un sistema cada certs intèrvals de temps. *Pensant en una ciutat com un sistema imaginem que els automòbils són peticions i en certes hores del dia (les hores pic) el sistema té una quantitat de peticions, però en altres horaris imaginem que les peticions disminueixen. La ciutat segueix funcinant després d'aquests intèrvals? Pensa ara això mateix però en software.*   
- **Proves de robustesa**: Valoraran la capacitat de l’aplicació per suportar diverses entrades no correctes. *En aquest tipus de proves es solen enviar més peticions de les que el software podria atendre normalment per saber el comportament de l'aplicació.*        
- **Proves de seguretat**: Ajudaran a determinar els nivells de permisos dels usuaris, les operacions que podran dur a terme i les d’accés al sistema i a les dades.      
- **Proves d’usabilitat**: Determinaran la qualitat de l’experiència d’un usuari en la manera d’interactuar amb el sistema.           
- **Proves d’instal·lació**: Indicaran les operacions d’arrencada i d’actualització dels programaris.      

#### PROVES DE VALIDACIÓ I REGRESSIÓ      
 
Les **proves de validació** permeten comprovar si, efectivament, es compleixen els requisits proposats pel nostre sistema.      

Les **proves de regressió** cerquen detectar possibles nous errors o problemes que puguin sortir en haver introduït canvis o millores en el programari.     

### EXECUCIÓ DE LES PROVES    

1 Execució de les proves.    
2 Comprovar si s’ha produït algun error en l’execució de les proves.           
  2.1 Si no hi ha hagut cap error:      
      2.1.1 Es verifica la finalització de les proves.    
      2.1.2 Es valida si calen proves addicionals.      
            2.1.2.1 Si calen proves addicionals, cal validar  que no existeixin condicions anormals.      
  2.2 En cas d’haver trobat errors en l’execució de les proves, s’haurà de veure si aquests errors han estat deguts a:         
      2.2.1 Un defecte de programari.     
      2.2.2 Un defecte del disseny de les proves.     

<image src="https://github.com/user-attachments/assets/9edb8f25-01b0-45b2-9623-db598486f94f" width="450"/>      

### FINALITZACIÓ: AVALUACIÓ I ANÀLISI D'ERRORS     

Per donar el projecte per tancat exitosament, caldrà efectuar una  avaluació i una anàlisi dels errors localitzats, tractats, corregits i  reavalauats.
Si no es pot donar per finalitzat el procés de proves, caldrà dur a terme  una replanificaicó del procés de proves per establir noves depuracions i  noves proves, planificant-les i dissenyat-les de nou.
Finalment, cal un informe que emmagatzemi l’experiència durant tot el procés de proves, que serà important per a futurs projectes.
L’informe haurà de donar resposta a:     

  - Nombre de casos de prova generats.    
  - Nombre d’errors	detectats a cada fase de projecte.     
  - Temps i recursos dedicats als procediments de proves.    
  - Tipus de proves dutes a terme.     
  - Tipus de proves que més errors han detectat.     
  - Nivell de qualitat del programari.     
  - Mòduls on més errors s’han detectat.     
  - Errors que han arribat fins als usuaris finals.    
  - Nombre de casos de prova erronis detectats.    

## DEPURACIÓ DE CODI     

### DEPURACIÓ DE CODI FONT     

Podriem dir que en una aplicació informàtica podem trobar-nos dos tipus d'errors en el codi:     
- Errors de compilació: Són fàcils de detectar gràcies a les eines que ens proporciona l'IDE.       
- Errors lògics: Són errors que superen la fase de compilació i es produeixen en temps d'execució, són els anomenats 'bugs'. Són difícils de detectar.    

La depuració de codi consisteix en executar el codi font pas a pas, observant els estats intermedis de les variables i les dades implicades per facilitar la correcció d’errors.     

Els procediments vinculats a la depuració del codi font són:     
- Identificar la casuística per poder reproduir l’error.     
- Diagnosticar el problema.    
- Solucionar l’error atacant el problema.      
- Verificar la correcció de l’error i verificar que no s’han introduït nous errors a la resta del programari.     

<mark>COMPTE!</mark> *Modificar el codi per solucionar un problema pot generar un altre error que hi estigui relacionat o que no tingui res a veure. --> Caldrà tornar a confirmar la correcta execució del codi una vegada finalitzada la correcció.*    

### EINES DE DEPURACIÓ DE CODI    

En la majoria d'IDE per iniciar la depuració de codi s'haurà d'executar el codi en mode 'Debug'. La majoria d'IDE ens proporcionen les següents funcionalitats:    

- Iniciar el procés de depuració.    
- Finalitzar el procés de depuració.    
- Reiniciar el procés de depuració.  
- Iniciar pas a pas (Step into), cada instrucció entrant en el codi dels mètodes o funcions.    
- Iniciar pas a pas (Step over), cada instrucció sense entrar en el codi dels mètodes o funcions.    
- Continuar l'execució de codi (Run to exit) a partir de la línia seleccionada.     
- Marcar següent instrucció. Indica quina serà la següent instrucció que s'executarà, permet saltar-se instruccions.          
- Inspecció ràpida. Mostra el valor de la variable seleccionada en una finestra flotant o un 'toast'.     
- Punt d'interrupció. Permet marcar sentències amb un punt d'interrupció, és a dir, el codi s'aturarà en arribar a aquest punt.    
- Eliminar punts d'interrupció. Permet eliminar tots els punts d'interrupció que el programador ha introduït al codi.     
- Finestra d'inspecció. Permet afegir variables i veure els seus valors en temps d'execució de codi, normalment mentre es depura pas a pas.    
- Finestra resultat. Molts IDE permeten enviar missatges de depuració a una finestra de sortida, aquests missatges poden ser visualitzats en temps d'execució o en finalitzar aquesta.   
- Finestra immediat. Alguns IDE proporcionen aquesta funcionalitat, que permet executar algún mètode o funció de forma immediata, per provar-la de forma aïllada.   

Cal veure cada Entorn Integrat de Desenvolupament (IDE) quines eines proporciona per a la depuració de codi.    

   



