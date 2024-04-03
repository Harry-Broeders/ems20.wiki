# Installatiehandleiding 

Op deze pagina vind je een beknopte handleiding om de voor EMS20 benodigde software te installeren op je eigen pc.

De volgende software moet geïnstalleerd worden.

- Code Composer Studio versie 12.4.
- SimpleLink CC32XX SDK versies 6.10 en 5.30.
- Tera Term.

## Code Composer Studio (CCS)
Deze *Integrated Development Environment* (IDE) ga je gebruiken om software te ontwikkelen voor de CC3220S en de MSP430.
Je kunt deze IDE gebruiken onder Windows, Linux en macOS.
Deze handleiding beschrijft hoe je CCS installeert op Windows.

1. Download de versie 12.4 van CCS van [https://www.ti.com/tool/download/CCSTUDIO/12.4.0](https://www.ti.com/tool/download/CCSTUDIO/12.4.0).
   Je kunt kiezen tussen de *offline* of *web installer*. 
   Onze ervaring is dat de eerste (offline) versie vaak sneller werkt.
   Deze handleiding gaat ervan uit dat je de offline versie download (dat is een zip-file).

2. Pak de zip-file uit in een willekeurig directory.

3. Voer het bestand *ccs_setup_....exe* uit.

4. Klik op *Next*, accepteer de licentie en klik vervolgens op *Next*.

5. Er worden enkele checks uitgevoerd.
   Volg eventuele aanwijzingen op en klik vervolgens op *Next*.

6. Accepteer het voorgestelde installatiedirectory door op *Next* te klikken.
   Wij adviseren je om het default door CCS gekozen directory te gebruiken.
   Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

7. Kies voor een *Custom Installation* door op *Next* te klikken.

8. Vink ***alleen*** *MSP430 ultra-low power MCUs* en *SimpleLink™ Wi-Fi® CC32xx Wireless MCUs* aan:

   ![MSP430+CC32xx](MSP430+CC32xx.png)

9. Klik op *Next*.

10. Klik nog een aantal keer op *Next* en uiteindelijk op *Finish* om de installatie af te ronden.

Als je CCS opstart moet je een zogenoemde workspace kiezen.
Let er op dat er **geen spaties** in de padnaam van de workspace mogen voorkomen! 

## SimpleLink CC32XX SDK
Open Code Composer Studio en kies *View*, *Resource Explorer*.

Als je de onderstaande melding krijgt, klik dan op *Toegang toestaan*.

![driverlib_5_20_step_01](driverlib_5_20_step_01.png)

Klik vervolgens op *Agree and proceed*.

Klik op *Wireless connectivity*, *Embedded Software*, *"SimpleLink CC32xx SDK - versienummer"* en vervolgens op de drie puntjes boven elkaar en *Manage Versions*:

![driverlib_5_20_step_03](driverlib_6_10_step_03.png)

Kies naast de nieuwste SDK ook versie 5.20.00.06 zodat deze zichtbaar wordt in het lijstje. Druk op Apply:

![driverlib_5_20_step_03b](driverlib_6_10_step_03b.png)

Installeer nu SDK versie 5.20 via de drie puntjes en *Install*. De installatie wijst vanzelf.

![driverlib_5_20_step_03c](driverlib_6_10_step_03c.png)

## Compileer de driverlib
Om programma's die gebruik maken van de driverlib (onderdeel van de SimpleLink SDK) stap voor stap te kunnen debuggen, moet de driverlib opnieuw gecompileerd worden.

1. Kies in het menu van CCS voor *Project* en vervolgens voor *Import CCS projects...*.

2. Klik op de "Browse" knop en selecteer het directory waar de laatste versie van de simplelink\_cc32xx\_sdk geïnstalleerd is, onder `C:\ti\simplelink_cc32xx_sdk_5_30_00_08\source\ti\devices\cc32xx`.

![driverlib_101](driverlib_101.png)

3. Klik op *Map selecteren*.

![driverlib_102](driverlib_102.png)

4. Klik op *Finish*.

5. Kies in het menu voor *Project* en vervolgens voor *Build Project*.

6. Wacht tot het bericht `**** Build Finished ****` verschijnt in het Console window. 

## Tera Term
Je hebt een terminal-emulatie programma nodig omdat veel van de demoprogramma's van TI gebruik maken van een (virtuele) terminalverbinding om statusinformatie en errors te rapporteren. 
We hebben gekozen voor Tera Term omdat dit programma zelf herkent welke (virtuele) seriële poorten beschikbaar zijn.
In de tutorials van TI wordt dit programma ook gebruikt.
Je kunt het programma downloaden van [https://osdn.net/projects/ttssh2/releases/](https://osdn.net/projects/ttssh2/releases/).
De installatie wijst zichzelf.