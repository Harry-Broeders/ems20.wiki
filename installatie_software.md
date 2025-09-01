# Installatiehandleiding 

Op deze pagina vind je een beknopte handleiding om de voor EMS20 benodigde software te installeren op je eigen pc.

De volgende software moet geïnstalleerd worden.

- Code Composer Studio **versie 12.4**.
- SimpleLink CC32XX SDK **versies 6.10**.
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

3. Voer het bestand *CCS12.4.0.00007_win64.exe* uit.

![](Install_CCS_12_4_01.png)

4. Klik op *Next*, accepteer de licentie en klik vervolgens op *Next*.

![](Install_CCS_12_4_02.png)

5. Er worden enkele checks uitgevoerd.
   Volg eventuele aanwijzingen op en klik vervolgens op *Next*.

![](Install_CCS_12_4_04.png)

6. Accepteer het voorgestelde installatiedirectory door op *Next* te klikken.
   Wij adviseren je om het default door CCS gekozen directory te gebruiken.
   Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

![](Install_CCS_12_4_05.png)

7. Kies voor een *Custom Installation* door op *Next* te klikken.

![](Install_CCS_12_4_06.png)

8. Vink ***alleen*** *MSP430 ultra-low power MCUs* en *SimpleLink™ Wi-Fi® CC32xx Wireless MCUs* aan:

![](Install_CCS_12_4_07.png)

9.  Klik op *Next*.

![](Install_CCS_12_4_09.png)

![](Install_CCS_12_4_10.png)

![](Install_CCS_12_4_11.png)

10. Klik nog een aantal keer op *Next* en uiteindelijk op *Finish* om de installatie af te ronden.

![](Install_CCS_12_4_13.png)

Start je pc opnieuw op, als daarom gevraagd is.

![](Install_CCS_12_4_12.png)

Als je CCS opstart moet je een zogenoemde workspace kiezen.
Let er op dat er **geen spaties** in de padnaam van de workspace mogen voorkomen! 

## SimpleLink CC32XX SDK 6.10

Je zult een aantal voorbeeldprojecten krijgen die gebaseerd zijn op een specifieke versie van de softwarebibliotheek. We gebruiken hiervoor de SimpleLink CC32XX *Software Development Kit* (SDK) met **versie 6.10**.

1. Download versie 6.10 van de SimpleLink CC32XX SDK van [https://bitbucket.org/HR_ELEKTRO/dis10/downloads/simplelink_cc32xx_sdk_6_10_00_05.exe](https://bitbucket.org/HR_ELEKTRO/dis10/downloads/simplelink_cc32xx_sdk_6_10_00_05.exe).

2. Voer het bestand *simplelink_cc32xx_sdk_6_10_00_05.exe* uit.

![](Install_SDK_6_10_01.png)

3. Klik op *Next*, accepteer de licentie en klik vervolgens op *Next*.

![](Install_SDK_6_10_02.png)

4. Accepteer het voorgestelde installatiedirectory door op *Next* te klikken.
   Wij adviseren je om het default door CCS gekozen directory te gebruiken.
   Let er, als je zelf een installatiedirectory opgeeft, op dat er **geen spaties** in de padnaam mogen voorkomen!

![](Install_SDK_6_10_03.png)

5. Klik nog een keer op *Next* en uiteindelijk op *Finish* om de installatie af te ronden.

![](Install_SDK_6_10_04.png)

![](Install_SDK_6_10_05.png)

## Tera Term
Je hebt een terminal-emulatie programma nodig omdat veel van de demoprogramma's van TI gebruik maken van een (virtuele) terminalverbinding om statusinformatie en errors te rapporteren. 
We hebben gekozen voor Tera Term omdat dit programma zelf herkent welke (virtuele) seriële poorten beschikbaar zijn.
In de tutorials van TI wordt dit programma ook gebruikt.
Je kunt het programma downloaden van [https://github.com/TeraTermProject/teraterm/releases/download/v5.4.1/teraterm-5.4.1.exe](https://github.com/TeraTermProject/teraterm/releases/download/v5.4.1/teraterm-5.4.1.exe).
De installatie wijst zichzelf.