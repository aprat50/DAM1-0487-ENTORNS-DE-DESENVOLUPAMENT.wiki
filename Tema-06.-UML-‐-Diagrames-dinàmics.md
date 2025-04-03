## Diagrames dinàmics (UML)    

Els diagrames dinàmics basats en UML constitueixen dos grups de diagrames:     

+ **Diagrames de comportament:** Il·lustren el comportament dels objectes dins del sistema i com interactuen aquests objectes entre sí. Aquests són esquemes molt més complets i adequats per a la implementació de sistemes.     

+ **Diagrames d'interacció:** Aquí és on s'il·lustren les interaccions entre diferents diagrames i tipus de diagrames. Per tant, aquests otorguen una visió més global i completa del sistema i de les seves parts.   

<image width="600" src="https://github.com/user-attachments/assets/339bc8f4-5053-4166-a28d-eeb6335a5b55"/>     

### Diagrama d'estats     

+ Representa l’estat d’un objecte en funció dels diferents inputs.      

+ L’objecte rep esdeveniments de l’exterior, cada esdeveniment provoca que l’objecte canviï d’estat.    

+ Un esdeveniment podria ser un missatge rebut, un error, un temps d’espera superior al planificat, etc.    

+ Els diagrames d’estats es dibuixen **per a una sola classe**, mostrant el comportament d’un sol objecte durant tot el seu cicle de vida.    

#### Notació

La següent imatge representa la notació bàsica d'un diagrama d'estats:     

<image width="300" src="https://github.com/user-attachments/assets/9a855154-9091-4d7a-9c5f-2952252f242b"/>     

+ **Estat**: Representa situacions durant la vida d’un objecte.      

+ **Transició**: Representa l’accés d’un estat a un altre. Habitualment tindrà sobreposat el nom de l’esdeveniment.    

+ **Estat inicial**: Indica l’estat inicial de l’objecte.     

+ **Estat final**: Indica l’estat final de l’objecte. Es pot donar el cas que un objecte no tingui un estat final.    

> Exemple: Diagrama d'estat de la classe Contribuent     
>  
> <image width="450" src="https://github.com/user-attachments/assets/47fb3355-5b9a-4286-80e5-fa5a96589669"/>     

> Exemple: Diagrama d'estat del canvi de marxes d'un cotxe automàtic     
>    
> <image width="450" src="https://github.com/user-attachments/assets/9a363027-78b9-40c5-8683-87e5b8e7dbc1"/>      

#### Exemple complert    

Un banc concedeix hipoteques. Una hipoteca pot estar en les següents condicions:     

+ Iniciada si ha rebut les dades del sol·licitant, les dades econòmiques del mateix i el preu del bé que vol adquirir.      
+ Rebent documentació. Per això es demana una nota al registre i la documentació que acrediti les dades proporcionades en l’inici.      
+ Una vegada s’ha rebut tota la documentació es posa en estudi. Quan la hipoteca està en estudi pot donar-se el cas que es posi en estat Standby perquè el client està en un registre de morosos. Fins que no es fa una verificació de solvència no passa de nou a estar en estudi.      
+ Per últim, la hipoteca pot arxivar-se en estat denegat amb les raons que siguin o bé pot passar a estar en estat atorgat.     
+ Si es concedeix la hipoteca pot passar a estar en estat signat o bé si el client així ho decideix es tanca sense signar.  

Diagrama d'estats resultant:    

<image width="650" src="https://github.com/user-attachments/assets/b149b6f3-ebc1-421d-a773-33a69928f876"/>     

### Diagrama de casos d'ús     

+ És la representació gràfica més simple de les interaccions entre un usuari i un sistema.     

+ El punt de vista que es fa servir per elaborar els diagrames de casos d’ús és el punt de vista de l’usuari final.     

+ Un cas d’ús és una funcionalitat o un servei que ofereix el sistema a modelitzar als seus usuaris finals.    

+ Només es mostra el nombre d'usuaris, el seu tipus i la manera com interactua amb el sistema.    

#### Característiques     

+ Diagrama simple.    

+ Mostra el disseny a un alt nivell.    

+ És un canal de comunicació entre totes les parts implicades.    

+ Aporta una visió general del sistema resultant.    

> Exemple: Diagrama de casos d'ús d'una pàgina web tipus "Fòrum"     
>    
> <image width="500" src="https://github.com/user-attachments/assets/0e57da88-fc0e-4f9e-80bb-6f47b17db8ec"/>     

#### Notació    

La següent imatge mostra la notació utilitzada per a representar els diferents elements del diagrama de casos d'ús:    

<image width="500" src="https://github.com/user-attachments/assets/1e8105f1-0697-41a1-8315-13f624f41b09"/>    

#### Elements del diagrama de casos d'ús    

+ Actor:    
És un tipus de rol que duu a terme una entitat externa al sistema (usuaris, dispositius de hardware, altres sistemes, etc) que interactua amb ell intercanviant senyals i dades. Un actor no té per què interactuar amb totes les entitats.     

+ Cas d’ús:   
Representa una funcionalitat que ha de dur a terme l’aplicació.    

+ Relació:    
Serveix per representar les comunicacions que tenen els diferents actors i cas d’ús. Els casos d’ús poden estar comunicats entre ells.    

#### Tipus de relacions    

+ Associació:    
Es produeix entre actors i casos d’ús per a indicar quines accions pot fer l’actor.    

+ De dependència:    
Es produeixen entre casos d’ús per a representar que un cas d’ús concret utilitza o depèn d’un altre.    

  + Inclusió:    
  Un cas pot utilitzar-ne (incloure'n) un altre, permet extreure comportaments que són usuals des de més d'un cas d'ús.    

  + Extensió:    
  Quan un cas d’ús s’estén a un altre significa que el primer pot incloure part del comportament d’aquest que s’està estenent.        

  + [Quan utilitzar "include" o "extend"](https://www.abiztar.com.mx/articulos/casos-a-incluir-casos-a-extender.html)      

  + Generalització/especialització:    
  Es dona quan un cas d'ús o actor és una forma especialitzada d'un altre d'existent.   

   La generalització és el mateix tipus de relació vist des del punt de vista de les subclasses que tenen elements comuns i que permeten crear una superclasse que contindrà aquests elements comuns.   

> Exemple: Gestió de préstecs de llibres des del punt de vista de l'usuari "bibliotecari"    
>    
> <image width="500" src="https://github.com/user-attachments/assets/be8df520-3b8c-4ebe-b848-ed348fcba2c7"/>    

#### Identificació dels casos d'ús    

Dit de forma estructurada, els passos a seguir per a la creació dels casos d'ús serien:   

1. Identificar els usuaris del sistema.     
2. Trobar tots els rols que juguen els usuaris i que són rellevants al sistema.    
3. Per a cada rol, identificar totes les formes d'interactuar amb el sistema (objectius).   
4. Crear un cas d'ús per a cada objectiu.   
5. Estructurar els casos d'ús.   
6. Revisar i validar amb l'usuari.   

El primer de tot és **identificar tots els actors del sistema**.   
Cal saber qui o què interactuarà amb el sistema per tal de poder-se **preguntar quin és el seu objectiu o intenció en interactuar amb el sistema**.     
Un cop definits cal preguntar-se quins són els **objectius dels diferents actors dins del sistema** i trobar totes les formes d'interactuar que tenen amb el sistema. Cada forma d'interactuar correspon a un cas d'ús.   

#### Representació dels casos d'ús.    

A part dels diagrames utilitzarem també **Fitxes de casos d’ús**.    

<image width="500" src="https://github.com/user-attachments/assets/fbd4ed1a-d8d2-4b5f-a5b6-4592dafd768e"/>    

La fitxa de cas d'ús descriu de manera més detallada el cas d'ús.  

Contindrà:   
  + El nom del cas d'ús.     
  + La versió i la data.     
  + Una descripció informal del cas d'ús.     
  + Els actors que interactuen.     
  + Quan comença i quan acaba.     
  + El comportament esperat dels actors i del sistema.     
  + El flux principal d'esdeveniments i la seqüència de variacions possibles.     
  + Excepcions que puguin passar.    

> Exemple: Fitxa de casos d'ús de la gestió del préstec d'un exemplar d'un llibre.    
>    
> <image width="500" src="https://github.com/user-attachments/assets/d11292cd-6391-4f4c-9c28-f75fed862259"/>    











 













 
