# Definitieve Geconsolideerde Installatiegids: Server Setup

*Laatste update: 6 juli 2025*
*Status: Definitief*

## Inleiding

Deze handleiding beschrijft de stapsgewijze installatie van een productie-klare server op DigitalOcean voor het "Debat Direct Automatisering" project. Na het voltooien van deze gids is de server volledig geconfigureerd om de n8n-workflows en Python-scripts te draaien.

## Vereisten

* Een DigitalOcean account.
* Een SSH-client (bijv. Termius voor Chromebook).
* Een SSH-sleutelpaar gegenereerd en de publieke sleutel bij de hand.

## Stapsgewijze Installatie

### Stap 1: Aanmaken van de DigitalOcean Droplet

1.  Log in bij je **DigitalOcean** account.
2.  Navigeer naar `Create > Droplets`.
3.  **Regio:** Kies **Amsterdam**.
4.  **Image:** Kies **Ubuntu 22.04 LTS (x64)**.
5.  **Plan:** Kies `Basic (Shared CPU) > Regular SSD`. Selecteer het plan van **1 GB RAM / 1 CPU / 25 GB SSD** (~$6/maand).
6.  **Authenticatie:** Selecteer **SSH Keys**. Klik op `New SSH Key` en plak je publieke SSH-sleutel. Geef de sleutel een herkenbare naam en zorg dat deze is aangevinkt.
7.  **Hostname:** Geef de Droplet een naam, bijv. `n8n-automation-server`.
8.  Klik op de `Create Droplet` knop.

Wacht tot de Droplet is aangemaakt en kopieer het **IP-adres**. Bewaar je private SSH-sleutel veilig en noteer het IP-adres; dit heb je constant nodig.

### Stap 2: Eerste Serverconfiguratie

Log in op je nieuwe server via je terminal. Vervang `<JOUW_DROPLET_IP>` met je eigen IP-adres.

```bash
ssh root@<JOUW_DROPLET_IP>