# Installatiehandleiding 

Op deze pagina vind je een beknopte handleiding om de voor EMS20 benodigde software te installeren op je eigen pc.

De volgende software moet geïnstalleerd worden.

- Code Composer Studio.
- SimpleLink CC32XX SDK.
- Tera Term.
- UniFlash.

## Code Composer Studio
Deze Integrated Development Environment (IDE) zul je gebruiken om software te ontwikkken voor de CC3220S en kan gedownload worden van [http://processors.wiki.ti.com/index.php/Download_CCS](http://processors.wiki.ti.com/index.php/Download_CCS#Download_the_latest_CCS).

Start de installatie. Nadat je de licentievoorwaarden hebt geaccepteerd en een installatiedirectory hebt gekozen, moet je de productfamilie kiezen die je wilt installeren.
Je moet hier "SimpleLink™ Wi-Fi® CC32xx Wireless MCUs" selecteren.
Omdat je ook het MSP430 bordje dat je bij EMS10 hebt gebruikt nog wilt gebruiken, moet je ook "MSP430 ultra-low power MCUs" selecteren.
Klik daarna twee keer op "Next".
De rest van de installatie wijst zichzelf.

## SimpleLink CC32XX SDK
Open Code Composer Studio en kies "View, Resource Explorer". Scrol naar beneden om de SimpleLink CC32XX SDK te vinden. Klik op "Download and install".

![Download and install SimpleLink CC32XX SDK](install_simplelink_sdk_01.png "Download and install SimpleLink CC32XX SDK")

Vink ook de "SimpleLink Academy" optie aan.

![Check the SimpleLink Academy option](install_simplelink_sdk_02.png "Check the SimpleLink Academy option")

## Compileer de driverlib
Om programma's die gebruik maken van de driverlib (onderdeel van de SimpleLink SDK) stap voor stap te kunnen debuggen, moet de driverlib opnieuw gecompileerd worden.

Ga naar het directory waar je CCS geïnstalleerd hebt (waarschijnlijk `C:\\ti`).
Kijk welke versie van de simplelink\_cc32xx\_sdk geïnstalleerd is. Dit versienummer staat in de naam van de betreffende directory.

![Check SDK version](sdk_version.png "Check SDK version")

Open cmd.exe en type het commando `cd \ti\simplelink_cc32xx_sdk_2_10_00_04\source\ti\devices\cc32xx\driverlib\ccs\Release`.
Pas het versienummer van de sdk indien nodig aan!

![Recompile the driverlib](driverlib_01.png "Recompile the driverlib")

Type vervolgens het commando `C:\ti\ccsv8\utils\bin\gmake -f makefile.defs`.

![Recompile the driverlib](driverlib_02.png "Recompile the driverlib")

## Tera Term
Je hebt een terminal emulator nodig omdat veel van de demo programma's van TI gebruik maken van een (virtuele) terminal verbinding om statusinformatie en errors te rapporteren.
We hebben gekozen voor Tera Term omdat dit programma zelf herkent welke (virtuele) seriële poorten beschikbaar zijn.
Je hoeft dus niet meer zelf uit te zoeken via welke COM-poort je bordje bereikbaar is.
In de tutorials van TI wordt dit programma ook gebruikt.
Je kunt het programma downloaden van [https://osdn.net/projects/ttssh2/releases/](https://osdn.net/projects/ttssh2/releases/).
De installatie wijst zichzelf.

## UniFlash
Je gebruikt dit programma om het flash memory op het CC3220S LAUNCHXL board te flashen.
Je kunt het programma downloaden van [http://processors.wiki.ti.com/index.php/Category:CCS_UniFlash](http://processors.wiki.ti.com/index.php/Category:CCS_UniFlash) 
De installatie wijst zichzelf.
