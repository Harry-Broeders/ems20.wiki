# Installatiehandleiding 

Op deze pagina vind je een beknopte handleiding om de voor EMS20 benodigde software te installeren op je eigen pc.

De volgende software moet geïnstalleerd worden.

- Code Composer Studio.
- SimpleLink CC32XX SDK.
- Tera Term.
- UniFlash.

## Code Composer Studio
Deze Integrated Development Environment (IDE) zul je gebruiken om software te ontwikkken voor de CC3220S en kan gedownload worden van [http://processors.wiki.ti.com/index.php/Download_CCS](http://processors.wiki.ti.com/index.php/Download_CCS#Download_the_latest_CCS).

Start de installatie. 
Nadat je de licentievoorwaarden hebt geaccepteerd kun je een installatiedirectory kiezen. 
Wij adviseren je om het default door CCS gekozen directory te gebruiken. 
Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

Vervolgens moet je de productfamilie kiezen die je wilt installeren.
Je moet hier "SimpleLink™ Wi-Fi® CC32xx Wireless MCUs" selecteren. 
Omdat je ook het MSP430 bordje dat je bij EMS10 hebt gebruikt nog wilt gebruiken, moet je ook "MSP430 ultra-low power MCUs" selecteren.
Klik daarna twee keer op "Next".
De rest van de installatie wijst zichzelf.

Als je CCS opstart moet je een zogenoemde workspace kiezen. 
Let er op dat er **geen spaties** in de padnaam van de workspace mogen voorkomen! 

## SimpleLink CC32XX SDK
Open Code Composer Studio en kies "View, Resource Explorer". Scrol naar beneden om de SimpleLink CC32XX SDK te vinden. Klik op "Download and install".

![Download and install SimpleLink CC32XX SDK](install_simplelink_sdk_01.png "Download and install SimpleLink CC32XX SDK")

Vink ook de "SimpleLink Academy" optie aan.

![Check the SimpleLink Academy option](install_simplelink_sdk_02.png "Check the SimpleLink Academy option")

## Compileer de driverlib
Om programma's die gebruik maken van de driverlib (onderdeel van de SimpleLink SDK) stap voor stap te kunnen debuggen, moet de driverlib opnieuw gecompileerd worden.

Kies in het menu van CCS voor "Project" en vervolgens voor "Import CCS projects...".

Klik op de "Browse" knop en selecteer het directory waar de laatste versie van de simplelink\_cc32xx\_sdk geïnstalleerd is, onder `C:\ti\simplelink_cc32xx_sdk_3_20_00_06\source\ti\devices\cc32xx`.

![Recompile the driverlib](driverlib_101.png "Recompile the driverlib")

Klik op "Select Folder".

![Recompile the driverlib](driverlib_102.png "Recompile the driverlib")

Klik op "Finish".

Kies in het menu voor "Project" en vervolgens voor "Build Project".

Wacht tot het bericht `**** Build Finished ****` verschijnt in het Console window. 

## Tera Term
Je hebt een terminal-emulatie programma nodig omdat veel van de demoprogramma's van TI gebruik maken van een (virtuele) terminalverbinding om statusinformatie en errors te rapporteren.
We hebben gekozen voor Tera Term omdat dit programma zelf herkent welke (virtuele) seriële poorten beschikbaar zijn.
In de tutorials van TI wordt dit programma ook gebruikt.
Je kunt het programma downloaden van [https://osdn.net/projects/ttssh2/releases/](https://osdn.net/projects/ttssh2/releases/).
De installatie wijst zichzelf.

## UniFlash
Je gebruikt dit programma om het flash memory op het CC3220S LAUNCHXL board te flashen.
Je kunt het programma downloaden van [http://processors.wiki.ti.com/index.php/Category:CCS_UniFlash](http://processors.wiki.ti.com/index.php/Category:CCS_UniFlash) 
De installatie wijst zichzelf.