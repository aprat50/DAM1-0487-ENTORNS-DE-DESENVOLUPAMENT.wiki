## ENTORN DE DESENVOLUPAMENT INTEGRAT

Es defineix un Entorn de Desenvolupament Integrat (en anglès, Integrated Development Environment IDE) com un Programa informàtic que assisteix el programador en la tasca de dissenyar i codificar un software mitjançant la inclusió de múltiples eines destinades a aquesta finalitat.   

Existeixen dues pràctiques que permeten la creació de codi i el desenvolupament d'una aplicació:

- Sense IDE. Consisteixen en un editor de text més una eina externa de compilació.
- Amb IDE. Un Entorn de desenvolupament integrat habitualment ens proporciona les següents eines:
  - Editor de text.
  - Compilador.
  - Depurador.
  - Editor d'interfície gràfica d'usuari.
  - Control de versions.
  - Diagrames de classes.

### EXTENSIONS I EINES
A continuació es descriuen algunes de les eines que ens proporcionen els entorns de desenvolupament integrat. En la majoria d'IDE es poden instal·lar extensions addicionals a més de les ja integrades per defecte.     

#### GUI (Graphical User Interface)    

Les interfícies gràfiques d’usuari són un conjunt de funcionalitats que permeten incorporar, editar i eliminar components gràfics de forma senzilla en l’aplicació que s’està desenvolupant. Aquests components facilitaran la interacció de l’usuari amb l’ordinador.    

<image width="500" src="https://github.com/user-attachments/assets/2e01be06-087a-4d63-9e3d-cd03953dc18c"/>     

#### Editor de text    

És l’eina més utilitzada, permet crear i modificar els continguts desenvolupats. Hi trobarem el codi de programació que farà funcionar adequadament l’aplicació.   
Sempre que l’IDE reconegui el llenguatge de programació (o disposi del component adequat) l’editor oferirà:   
  - Syntax highlighting    
  - Code completion    
  - Error correction    
  - Folding regions    

**Syntax highlighting **(ressaltat de sintaxi): Les paraules clau seran reconegudes amb colors. Facilitarà molt la feina del programador.    

<image width="500" src="https://github.com/user-attachments/assets/d7f4bef5-f73b-428d-8e25-afcb83a03767"/>    

**Code completion** (Autocompletat de codi): Reconeixerà el codi que s’està escrivint, i ens proposarà com devem o podem completar-lo.   

<image width="450" src="https://github.com/user-attachments/assets/780ce216-1f16-4eec-bf85-adf61699c015"/>    

**Error corrector** (Corrector d’errors): Normalment la correcció d'errors en l'edició de codi es fà des d’un punt de vista de la sintaxi.    

<image width="500" src="https://github.com/user-attachments/assets/36fc1152-0179-49b3-8a1b-d80e54df9164"/>     
 
**Folding regions** (regions plegables): Permet l'ocultació de certes parts del codi, per facilitar la visualització d’aquells fragments més rellevants.     

<image width="700" src="https://github.com/user-attachments/assets/76c43c0f-a98f-456b-bcd2-e0cb2495387a"/>    

#### Compilador

L'Entorn de Desenvolupament Integrat sol incorporar un compilador, que permet la possibilitat de compilar l’aplicació que estem desenvolupant.     

Recordem les fases de compilació:    

<image heigth="400" src="https://github.com/user-attachments/assets/a74b2cba-d966-4de8-a773-fdfed93ec406"/>    

#### Depurador    

El depurador permet provar i depurar el codi font d’un programa i facilita la detecció d’errors.       

Aquestes són les funcionalitats típiques dels depuradors:       

- Permetre l’execució línia a línia del codi validant els valors que van adquirint les variables.      
- Posar en pausa el programa en una determinada línia de codi, fent ús d’un o diversos punts de ruptura (breakpoints).     
- Alguns depuradors permeten modificar el valor d'una variable mentre s’està executant el programa.      

<image width="400" src="https://github.com/user-attachments/assets/4c4f4fc4-674d-4d84-8554-81cd9c2521a9"/>    

### CRITERIS DE SELECCIÓ D'UN IDE    

Abans de decidir-nos per quin IDE utilitzarem haurem de valorar i tenir en compte les següents característiques:     

- Sistema operatiu.    
- Llenguatge de programació.     
- Eines disponibles.    
- Preu.    

#### Sistema operatiu.      

Pel que fa al sistema operatiu haurem de considerar:      

- Sistema operatiu amb què treballarem.     
- Sistema operatiu per al qual desenvoluparem.     

No tenen per què ser el mateix, ja que existeixen compiladors creuats (cross compilers). En aquest punt la restricció serà el compilador integrat a l'IDE.    

#### Llenguatge de programació.    

Cal que triem un IDE que suporti el llenguatge que volem per la plataforma que utilitzarem.       
Exemples:     

<img width="565" src="https://github.com/user-attachments/assets/081214ee-6973-49b3-aef4-5653d099de2b"/>     

Un IDE pot tenir suport per a més d'un llenguatge de programació (per exemple, Visual Studio amb C++, C#, Visual Basic, F#).   

#### Eines disponibles.    

Un altre aspecte que pot ser rellevant seran les eines addicionals que vinguin integrades a l’IDE:    
- Control de versions     
- Opcions de refacció disponibles   
- IA integrada amb l'IDE     
- Modelat invers UML     
etc.    

#### Preu.

Cal considerar el preu de la llicència de l’IDE. Alguns són gratuïts.    

> Exemple de preus de llicències:     
>   
> Visual Studio 2019 Community: gratuït, propietari, limitat     
> Visual Studio 2019 Enterprise: 5.999$ primer any + 2.569$ anuals o 250$ mensuals, propietari     
> Eclipse: gratuït, lliure    

### USOS PRINCIPALS D'UN IDE     

Tal com s'ha explicat en la definició d'un IDE el seu ús principal és **l'edició de programes i generació d'executables**. Però també hem de considerar el **desenvolupament col·laboratiu**.    

#### Edició de programes i generació d'executables.     

Aquesta és la finalitat principal d'un IDE. Permet l'edició del codi font i la compilació per convertir-lo en codi executable.      
L'edició de codi es beneficia de les eines anteriorment vistes (acoloriment de sintaxi, autocompletat, etc.)      

#### Desenvolupament col·laboratiu.      

El desenvolupament del codi es fa de manera descentralitzada i distribuïda, en què, diferents persones treballen en un mateix projecte.       
Per sincronitzar el codi s'utilitza algun sistema de control de versions. Els sistemes de control de versions consten d'aplicacions client i un servidor, que conté els repositoris dels projectes que s'han de sincronitzar.     

<image width="500" src="https://github.com/user-attachments/assets/a23c9218-cd27-4d48-94c7-2665da4fac8d"/>     



    






    


    

 



