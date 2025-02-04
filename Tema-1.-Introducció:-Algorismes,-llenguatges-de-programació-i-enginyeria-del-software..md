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

Necessiten compilador: Pascal, C, C++, .NET, …     
![image](https://github.com/user-attachments/assets/44793621-dd7d-4d92-a1e3-824c733e87c6)















 





 