## INTRODUCCIÓ AL DISSENY ORIENTAT A OBJECTES

### UML (UNIFIED MODELING LANGUAGE)

#### Definició: 
El **llenguatge unificat de modelització** (UML) és un llenguatge de propòsit general per a la construcció de software orientat a objectes. Es basa en diagrames que estableixen les especificacions i documentació de qualsevol sistema.     

Tenim dues classificacions de diagrames:

  + **UML estàtic**: Format pels anomenats diagrames d’estructura que contenen els elements que haurà de tenir el sistema.  
  + **UML dinàmic**: Format pels anomenats diagrames de comportament que representen les accions i processos que es duran a terme entre els elements del sistema.     

UML va ser presentat l'any 1996 a l'OMG (Object Management Group), després dels esforços en conjunt de Ivar Jacobson, Grady Booch i James Rumbaugh, tres pioners del llenguatge de modelació. L'última versió és la 2.5.1.     

[Unified Modeling Language 2.5.1](https://www.omg.org/spec/UML/About-UML/#documents)     

#### Avantatges:

+ Permet representar de forma més fidedigna el món real.    
+ Aquests són més fàcils d’entendre i de fer-hi ampliacions o modificacions.     
+ Tots els implicats parlen el mateix idioma (analistes, dissenyadors, desenvolupadors, verificadors...)     
+ Aporta més estabilitat pel fet que es poden fer petites ampliacions o modificacions sense haver de canviar tota la modelització.     
+ Permet la possibilitat de reutilitzar codi de forma senzilla.     

#### Desavantatges:

+ UML no és una metodologia, és una notació.      
+ UML no és un llenguatge de programació.       
+ Pot resultar complex obtenir un coneixement complet de les possibilitats del llenguatge.     

### UML - DIAGRAMES ESTÀTICS    

Els diagrames estàtics estan formats pels també anomenats **diagrames estructurals**, similars al plànol inicial d'una construcció, o en aquest cas, al model arquitectònic del sistema. Només il·lustren el primer plànol de l'estructura del sistema i els seus diferents nivells. No descriuen dades d'interacció, nodes, ni actors.     

<image width="500" src="https://github.com/user-attachments/assets/f17c4481-2c45-4867-8bc9-82aaef586417"/>      

### DIAGRAMA DE CLASSES     

Les classes són el bloc principal per a la construcció de diagrames orientats a objectes. Són la base de l'estructura estàtica d'un sistema, o bé, d'una aplicació. 

És un dels diagrames basats en UML més utilitzats. Representa les classes que seran utilitzades dins el sistema i les relacions que existeixen entre elles, així com la seva composició d'atributs i mètodes. 

Porta vinculats conceptes que ajudaran a entendre’n la creació i el funcionament en la seva totalitat:      

+ Classe, atribut i mètode (operacions)     
+ Visibilitat   
+ Objecte. Instanciació   
+ Relacions. Herència, composició i agregació   
+ Classe associativa   
+ Interfícies     

#### Atributs    

Els atributs d'una classe es mostren amb almenys el seu nom, i també poden mostrar el seu tipus, el valor inicial i altres propietats.      
Els atributs també es poden mostrar amb la seva visibilitat: 

    +	Suport per atributs públics     
    #	Suport per atributs protegits     
    -	Suport per atributs privats     

#### Operacions    

Les operacions (mètodes) també es mostren amb almenys el seu nom, i també poden mostrar els seus paràmetres i els tipus de retorn.       
Les operacions poden mostrar la seva visibilitat:     

    +	Suport per operacions públiques     
    #	Suport per operacions protegides     
    -	Suport per operacions privades     

> Exemple: Classe Forma
>       
> <img width="122" margin="50" src="https://github.com/user-attachments/assets/fdffcbd8-966c-492c-b772-c9aeda124ab8" />       

#### Associacions de la classe     

Les classes es poden relacionar (associar-se) entre elles de diferents maneres:     

1. **Relació d’herència o generalització:**        

+ L'herència és un dels conceptes fonamentals de la programació orientada a objectes.     

+ Una subclasse obté tots els atributs i operacions de la classe de qui hereta, i pot substituir/modificar alguna part de la mateixa (públic i protected), així com afegir més atributs i operacions.   

> Exemple: Classe Forma. Subclasses Quadrat i Cercle.    
>    
> <image height="300" src="https://github.com/user-attachments/assets/e529b5e8-4fd3-4594-9e96-e430c068ca6f"/>     











   
