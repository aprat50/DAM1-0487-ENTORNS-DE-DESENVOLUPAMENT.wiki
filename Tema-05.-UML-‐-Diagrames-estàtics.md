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

2. **Relació d'associació o associació:**     

+ Relació d’igual a igual entre classes.     

+ Es representen amb una línia contínua que connecta.     

+ Poden mostrar la **multiplicitat**, que és el nombre màxim d’enllaços possibles que es podran donar en una relació.          

> Exemples:    
>    
> <img width="400" src="https://github.com/user-attachments/assets/2fa2b55e-7f6e-4462-86fb-1451ecc17d27" />     

3. **Relació d'agregació:**     

+ Les dues classes que participen no tenen un estat d’igual, també s’anomena relació de tipus 'tot-part'.       

+ El temps de vida de l’objecte inclòs està condicionat pel temps de vida del que l’inclou. (L’objecte base utilitza a l’inclòs pel seu funcionament)      

+ Si desapareix l’objecte base no desapareixen els objectes inclosos que continuaran existint amb les seves funcionalitats pròpies.    

> Exemples:    
>    
> <image width="600" src="https://github.com/user-attachments/assets/355a9ef2-e851-42dd-bd2c-29687b028534"/>    

4. **Relació de composició:**     

+ Associacions que representen agregacions més fortes.     

+ Les parts no poden existir per si mateixes.     

+ Si desapareix l’objecte base també desapareixen els objectes inclosos.    

+ El temps de vida de l’objecte inclòs depèn del temps de vida de l’objecte base.     

> Exemples:     
>     
> <image width="600" src="https://github.com/user-attachments/assets/ac23dac1-3cfa-4755-8111-58725f05a394"/>     

> Exemple d'implementació d'un diagrama de classes senzill:  
>      
> Un magatzem que té comptes i clients.    
> Els comptes depenen del magatzem de forma que quan es destrueix el magatzem aquests desapareixen.    
> El magatzem necessita els clients per la seva funcionalitat, però si es destrueix el magatzem els clients continuen existint.   
>   
> <image height="250" src="https://github.com/user-attachments/assets/6d886698-c2a2-4b64-bede-98d565c86d0b"/>     

5. **Relació de dependència:**     

+ Es tracta d'una relació semàntica. Suposem que un canvi a la classe A provoca un canvi a la classe B, llavors diem que la classe B depèn de la classe A.
+ En la majoria dels casos, les dependències es reflecteixen en els mètodes d'una classe que utilizen l'objecte de l'altre classe com a paràmetre.    

+ Una relació de dependència és una relació d'"ús". Un canvi en una cosa en particular pot afectar a d'altres coses que l'utilitzen, i utilitzem una dependència quan és necessari indicar que una cosa utilitza una altra. 

+ Es representa amb una fletxa discontínua.     

+ L’objecte del qual surt la fletxa es considera l’objecte dependent.      

+ L’objecte al qual arriba la fletxa es considera l’objecte independent.     

> Exemple: La película depen de l'actor/actriu. Si no hi ha actor/actriu, la película no es pot fer.    
>    
> 
> <image width="450" src="https://github.com/user-attachments/assets/c63eb2c0-ff78-4d7e-84de-ba1b13ec7568"/>     

#### Classe associativa     

+ Quan l'associació té propietats o mètodes propis.     
+ Es representa una classe unida a la línia d’associació mitjançant una línia discontínua.     

#### Interfície     

+ Una interfície conté la declaració de les operacions sense la seva implementació, que hauran de ser implementades per una classe o component.    

> Exemple de classe associativa i interfície:    
>    
> <image width="550" src="https://github.com/user-attachments/assets/8f01afa5-50db-4367-8c7b-1fb7a09f0800"/>    

#### Notació

La imatge següent mostra de forma resumida la notació utilitzada en els diagrames de classes:   

<image width="600" src="https://github.com/user-attachments/assets/1d2011ad-082b-47c1-980e-e6969a423245"/>    

#### Exemple de Diagrama de classes

<image witdh="600" src="https://github.com/user-attachments/assets/5e21ec2d-7367-41ce-b8dc-7191497b4d20"/>   

El diagrama de classes UML representa les entitats i relacions d'una clínica veterinària. Aquest diagrama mostra diverses classes amb les seves respectives propietats, així com les associacions entre elles.

+ Classes:
1. **Persona**: Compta amb les propietats `email`, `dirección` i `teléfono`.
   - Subclasses:
     - **Fisica**: Propiedad `DNI`.
     - **Juridica**: Propiedad `CIF`.

2. **Animal**: Compte amb les propietats `Tipo`, `Nombre` i `Edad`.

3. **Histórico**: Compte amb la propietat `RefHistorico`.

4. **ElementoHistorico**: No té propietats especificades.

5. **Diagnóstico**: Compte amb les propietats `Fecha` i `Descripción`.

6. **Personal**: Compte amb les propietats `Nombre`, `Apellidos` i `FechaContratacion`.
   - Subclasses:
     - **Veterinario**: No té propietats especificades.
     - **Auxiliar**: No té propietats especificades.

7. **Factura**: Compte amb la proprietat `RefFactura`.

8. **ElementoFactura**: Compte amb les propietats `Elemento`, `Precio` i `Cantidad`.

### Relacions UML:
1. **Generalització/Inheritància**
   - `Persona` és la classe pare de `Fisica` i `Juridica`.
   - `Personal` és la classe pare de `Veterinario` i `Auxiliar`.

2. **Associació**
   - La classe `Persona` té una associació de 1 a * amb `Animal`.
   - La classe `Animal` té una associació de 1 a 1 amb `Histórico`.
   - La classe `Histórico` té una associació de 1 a * amb `ElementoHistorico`.
   - La classe `Animal` té una associació de * a 1 amb `Diagnóstico`.
   - La classe `Diagnóstico` té una associació de * a 1 amb `Personal`.
   - La classe `Factura` té una associació de 1 a * amb `ElementoFactura`.

### Cardinalitat:
- `Persona` té unacardinalitat de 1 a * amb `Animal`, el que significa que una persona (com a propietari) pot tenir múltiples animals, però cada animal té un únic propietari.
- `Animal` té una cardinalitat de 1 a 1 amb `Histórico`, indicant que cada animal té un únic historial que l’acompanya.
- `Histórico` té una cardinalitat de 1 a * amb `ElementoHistorico`, que mostra que un historial pot tenir múltiples elements històrics associats.
- `Animal` està relacionat amb `Diagnóstico` amb una cardinalitat de * a 1, mostrant que múltiples diagnòstics poden estar associats a un animal al llarg del temps, però cada diagnòstic fa referència a un únic animal.
- `Diagnóstico` té una cardinalitat de * a 1 amb `Personal`, significant que un nombre variable de diagnòstics pot ser realitzat per un únic membre del personal.
- Finalment, `Factura` té una cardinalitat de 1 a * amb `ElementoFactura`, reflectint que cada factura pot incloure múltiples elements de factura.

### Resum:
El diagrama de classes UML d'una clínica veterinària il·lustra un sistema organitzat que vincula propietaris (Persones) amb els seus animals, així com la registració del diagnòstic i la facturació. Les relacions entre classes reflecteixen l'estructura del negoci, amb clarors sobre la jerarquia (generalització) i les interdependències (associació) necessàries per a un funcionament eficient de la clínica.
   








	














 









   
