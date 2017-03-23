# Wat is Pogo-UWP?
PoGo-UWP is een UWP (Universal Windows Platform) client voor Niantic's Pokemon Go Android/IOS spel. 
Omdat dit een client is kan je in dezelfde wereld spelen als je vrienden die spelen op een Android of IOS.

# Waarom Pogo-UWP?
* Omdat er geen officiële client voor Windows is.

#Nog te doen
Ga naar de 'milestones' om te zien waar we mee bezig zijn!

# Bekende problemen:
Ga naar de 'issues' om te zien wat de bekende problemen zijn!
Hoe kan ik helpen
Als je feedback en/of een fout wilt rapporteren, gebruik dan de 'Github Issues' pagina.(Je hebt een gratis GitHub account nodig). Om dingen makkelijker te maken, a.u.b zoek dan eerst naar het probleem wat u heeft om duplicaties te voorkomen.
Elke vorm van hulp is gewaardeerd, voel je vrij om een pull request te maken als je denkt dat je mijn code kunt verbeteren of nieuwe dingen kunt toevoegen.


# Instructies (beginner)
* Minimum benodigde Windows build versie is 14393 (Anniversary Update)
* Creëer een [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account.
* Wijzig de opslag instellingen van SD card naar telefoon opslag (**thanks to [nr23730](https://github.com/nr23730)**)
* Zet het sideloaden van apps op je telefoon aan (ga naar instellingen -> bijwerken en beveiligen -> voor ontwikkelaars -> Kies de 'Apps sideloaden' radio button)
* Download de nieuwste release van [releases](https://github.com/mtaheij/PoGo-UWP/releases), gebruik Edge op je telefoon en kies voor het ..._arm.appxbundle bestand
* Als het downloaden klaar is, start het van de download tab. Er zal een bevestigingsvraag komen of je wilt installeren
* Wacht een paar minuten en de app zal in de lijst met geïnstalleerde apps verschijnen
* Start de app op je telefoon
* Voer een geldige Pokehash key in, verkrijgbaar op [deze](https://talk.pogodev.org/d/51-api-hashing-service-by-pokefarmer) website
* Log in
* Veel plezier!

** Als dit niet werkt, probeer dan de methode hieronder.

# Instructies(beginner):
* Creëer een [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account.
* Change your storage settings from SD card to phone storage (**thanks to [nr23730](https://github.com/nr23730)**)
* Zet het [Device Portal](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile) aan
* Download het *_arm.appxbundle bestand van [releases](https://github.com/mtaheij/PoGo-UWP/releases) naar je computer
* Navigeer naar de APPS pagina in het Device Portal
* Kies het *PokemonGo-UWP_version_x.x.x.x_arm.appxbundle* bestand onder "Install App"
* Klik op "Go" onder "Deploy" en wacht totdat "Done!" wordt getoond
* Start de app op je telefoon
* Voer een geldige Pokehash key in, verkrijgbaar op [deze](https://talk.pogodev.org/d/51-api-hashing-service-by-pokefarmer) website
* Log in
* Veel plezier!

# Steun mijn werk
Het doel van dit project is om te leren en te experimenteren, maar als je mijn werk wilt steunen, kies dan a.u.b een van de volgende opties:

* Doneer via [PayPal](https://www.paypal.me/TaheijICT)
* Download een van mijn gratis apps: TODO

# Instrucies (expert):
Ga naar de Dev Wiki

# FAQ:
> Wat is de versie van Windows die ik nodig heb?
PoGo-UWP werkt op alle Windows 10 apparaten, de minimale build versie van Windows moet 14393 (Anniversary Update) zijn.

> Zal dit werken op een Windows Phone 8.1?
Nee, maar als iemand de app wil overzetten naar Windows Phone 8.1 mag hij dat gerust doen!

> Ondersteunt de app AR & 3D?
Nee, op dit moment niet. Ik ben een solo ontwikkelaar, ik ben Niantic niet.

> Kan ik gewoon spelen met het account op mijn Android/IOS?
Ja.

> Zal het werken op low-end apparaten?
Het zou moeten werken. Ik heb het getest op een 512MB-ram emulator, dus ik denk dat het ook moet werken op echte apparaten.

> Device portal geeft de volgende foutmelding weer: 0x80073cf6?
verander je opslag instelling van SD kaart naar Telefoon Opslag. Meer info hier
Als je de app al had geinstalleerd, is opnieuw opstarten nodig.(door f1516904)

# Legaal:
De code is niet ondersteund, goedgekeurd en gesponsord door Niantic, The Pokemon Company, Nintendo of door enkele sub-divisies van PokemonGo. Dit is een onafhankelijke en onofficiele API voor leerzame doeleinden. Gebruik op eigen risico!

# Eer:
Deze client is gebaseerd op de [PoGo-UWP app van ST-Apps](https://github.com/ST-Apps/PoGo-UWP), de [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API), en gebruikt Assets van [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).
Met dank aan het [POGODEV](https://talk.pogodev.org/) team voor het onderhouden van een (weliswaar betaalde) API