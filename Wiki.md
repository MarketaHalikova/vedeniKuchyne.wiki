Semestrální úloha – Vedení kuchyně

Název:
MaKitch
 
![kuchař_logo.png](https://github.com/MarketaHalikova/vedeniKuchyne/blob/master/images/kuchar%CC%8C_logo.png)

Tým:
Johanna Švugerová, Markéta Halíková, Martin Weisser

Zadání úlohy:

Aplikace slouží pro správu receptů, potřebných surovin, skladových zásob, plánování jídel a nákupů surovin.

Popis aplikace:

Aplikace je směrována pro využívání v kuchyních závodních stravovacích zařízeních. Bude se skládat z hlavního okna ve kterém budou vytvořeny tři hlavní stage – pro správu receptů, skladu a nabídkovým menu. 
První zmiňovaná stage bude disponovat funkcemi jako vytvoření a mazání receptu nebo přidání suroviny do receptu. Uživatel bude informován o chybějících surovinách na skladě tvořící recepty.
Druhá stage, sklad, bude zobrazovat dostupné suroviny a jejich množství na skladě, vytvoření suroviny, editace suroviny a inventuru suroviny na skladě.
Třetí stage, nabídkové menu, bude obsahovat dva seznamy – seznam receptů a nákupní seznam – které budou obsahovat seznam dostupných receptů, respektive seznam surovin, které na skladě chybí a umožní jejich export do souboru. Recepty budou moci být přidávány a mazány.
Všechny zmiňované funkcionality budou prováděny ve vyskakovacích oknech po kliknutí na příslušný button.


Rozdělení práce:

Johanna Švugerová 
UseCase Diagram – správa receptů
Class Diagram – NakupniSeznam, Sklad
UI návrh + imp – nabídkové menu
Implementace - třídy NakupniSeznam, Sklad

Markéta Halíková
UseCase Diagram – správa skladu
Class Diagram – Surovina
UI návrh + imp – sklad a správa suroviny ve skladu
Implementace – třídy Surovina

Martin Weisser
UseCase Diagram – správa skladu a exportace údajů
Class Diagram – Recept, Menu
UI návrh + imp – recepty a přidání suroviny do receptu
Implementace - třídy Recept, Menu

poznm. rozdělení implementace je předběžné

Konvence:

Budeme dodržovat všeobecně využívané konvence. Na identifikátorech tříd jsme se shodli a jako identifikátory metod a proměnných budeme používat vystihující jména ve velbloudí notaci.


UseCase Diagram aplikace a jednotlivé scénáře
![](https://github.com/MarketaHalikova/vedeniKuchyne/blob/master/images/UseCase%20Diagram0.png)


Class Diagram


Návrhy obrazovek:

Obrazovka Recepty, úvodní obrazovka




Obrazovka Recepty - vyskakovací okno přidat recept




Obrazovka Recepty - vyskakovací okno upravit recept




Obrazovka Sklad




Obrazovka Sklad - vyskakovací okna




Obrazovka Menu






