# Project "Debat Direct Automatisering": Definitieve Architectuur & Technisch Plan

*Laatste update: 6 juli 2025*
*Status: Definitief*

## 1. Inleiding & Filosofie

Dit document beschrijft de technische architectuur en de projectfasering voor de automatisering van het downloaden en verwerken van debatten van Debat Direct.

De gekozen filosofie is een **Hybride Architectuur** die de sterktes van GitHub en een dedicated server combineert. We hanteren een "gereedschapskist"-mentaliteit: de gebruiker is de **Projectleider**, en de AI-assistenten (Gemini en Grok) zijn gespecialiseerde gereedschappen die worden ingezet op basis van hun sterktes voor specifieke taken.

### Technische Vereisten
- **Besturingssysteem:** Ubuntu 22.04 LTS
- **Python:** 3.10+ met pip
- **Playwright:** Laatste versie
- **Docker:** Laatste stabiele versie
- **n8n:** Laatste versie

## 2. De Hybride Architectuur: Componenten

De architectuur bestaat uit drie kernonderdelen die samenwerken om een robuuste en schaalbare oplossing te bieden.

#### **A. Het "Blueprint" Kwartier (GitHub)**
Dit is de centrale bron van waarheid voor het *wat* en *waarom* van het project.
* **Code Opslag (Repository):** Alle Python-scripts worden beheerd in een publiek GitHub repository, inclusief versiebeheer via Git. Een `.gitignore` bestand wordt gebruikt om gevoelige data uit te sluiten.
* **Projectplanning (GitHub Projects):** De projectfasering, taken en voortgang worden visueel bijgehouden in een roadmap en kanban-bord.
* **Documentatie (GitHub Wiki):** Alle projectdocumentatie, inclusief dit architectuurplan en de installatiegids, wordt hier centraal vastgelegd.

#### **B. De "Machinekamer" (n8n op DigitalOcean)**
Dit is de 24/7 draaiende motor die het *hoe* en *wanneer* van de automatisering uitvoert.
* **Centrale Orkestrator:** Een enkele n8n-instantie, draaiend in een Docker-container op een DigitalOcean Droplet, stuurt alle workflows aan (zowel voor Debat Direct als voor toekomstige Discord-automatiseringen).
* **Continuous Deployment:** De n8n-workflow start met een `git pull` commando om altijd de meest recente versie van de Python-scripts uit de GitHub repository te halen voordat deze worden uitgevoerd.

#### **C. De "Werkbank" (GitHub Codespaces)**
Dit is de flexibele on-demand ontwikkelomgeving.
* **Ontwikkelen & Testen:** Als ontwikkelaar (op een Chromebook) gebruik je Codespaces om een volledige, vooraf geconfigureerde omgeving te starten voor het schrijven en testen van de Python-scripts. Na succesvolle tests worden de wijzigingen naar de GitHub repository gepusht.

## 3. Visueel Diagram van de Architectuur
```
                                  +-------------------------+
                                  |      GitHub             |
+---------------------+               |  - Code (Python Scripts)|
| Jij (op Chromebook) | ----+         |  - Planning (Projects)  |
+---------------------+     |         |  - Documentatie (Wiki)  |
^    |                |         +------------+------------+
|    | Gebruikt       |                      ^
|    |                | Push Code            | Git Pull (Haal laatste code op)
v    v                |                      |
+---------------------+     |         +------------+-------------------------------+
| GitHub Codespaces   | ----+         |      DigitalOcean Server                 |
| (Jouw Werkbank)     |               |  +-----------------------------------+ |
+---------------------+               |  | n8n (Orkestrator) -> Python       | |
|  +-----------------------------------+ |
|                  |                     |
|                  | Leest/Schrijft      |
|                  v                     |
|  +-----------------------------------+ |
|  | /data/debat-direct/ (Data Opslag) | |
|  +-----------------------------------+ |
+----------------------------------------+
```

## 4. Gedetailleerde Projectfasering

1.  **Fase 1: Download Automatisering (De Kern)**
    * **Doel:** Een betrouwbaar, gepland proces dat automatisch de juiste videofragmenten van Debat Direct downloadt op basis van de analyse van de `/markeringen` pagina.
2.  **Fase 2: Pinpoint Integratie**
    * **Doel:** De gedownloade video's uploaden naar Pinpoint via een geautomatiseerde browser-interactie en de resulterende transcripties downloaden. De 2FA-uitdaging wordt gemitigeerd met een `persistent context` sessiebestand.
3.  **Fase 3: Transcript Verwerking**
    * **Doel:** De ruwe transcripties samenvoegen, sprekersnamen corrigeren aan de hand van de `/in-de-zaal` sprekerslijst, en een opgeschoond, bruikbaar document genereren per debat.

## 5. Samenwerkingsprotocol (Rolverdeling AI Assistenten)

| Taak | Primaire Assistent | Rol & Verantwoordelijkheden | Ondersteunende Assistent |
| :--- | :--- | :--- | :--- |
| **Strategie & Architectuur** | **Gemini** | Bepaalt de projectfasering en ontwerpt de algehele technische architectuur. | **Grok** |
| **Code-ontwikkeling (Python)** | **Gemini** | Schrijft de primaire, robuuste code voor Fase 1 & 2. | **Grok** |
| **Server & Infrastructuur Setup** | **Gemini** | Leidt de stapsgewijze installatie en configuratie van de server. | **Grok** |
| **Creatieve & Taalkundige Taken** | **Grok** | Leidt de ontwikkeling van de logica voor het opschonen van transcripties (Fase 3). | **Gemini** |
| **Debugging & Kwaliteitscontrole**| **Gedeelde Rol** | De primaire assistent voor de taak levert de eerste oplossing. Bij falen wordt de ander ingeschakeld. | **Gedeelde Rol** |