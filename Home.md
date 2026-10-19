USER STORIES
User stories:
1.  Als Benutzer möchte ich mich anmelden, um sicher auf die Lagerverwaltungsanwendung zugreifen zu können.

1.  Als Benutzer möchte ich mich abmelden, um meine Sitzung sicher zu beenden.
1.  Als Lagerverwalter möchte ich ein neues Produkt anlegen, um es im Lager verwalten zu können.
1.  Als Lagerverwalter möchte ich  vorhandene Produktinformationen bearbeiten, um dessen Informationen aktuell zu halten.
1.  Als Lagerverwalter möchte ich ein Produkt löschen, um nicht mehr benötigte Artikel aus dem System zu entfernen.
1.  Als Benutzer möchte ich ein Produkt anhand seines Namens suchen, um es schnell finden zu können.
1.  Als Lagerverwalter möchte ich den aktuellen Lagerbestand anzeigen, um die verfügbaren Mengen jederzeit einsehen zu können.
1.  Als Lagerverwalter möchte ich einen Wareneingang erfassen, um den Lagerbestand automatisch zu erhöhen.
1.  Als Lagerverwalter möchte ich einen Warenausgang erfassen, um den Lagerbestand automatisch zu verringern.
1.  Als Lagerverwalter möchte ich verhindern, dass ein Warenausgang den verfügbaren Lagerbestand überschreitet, um negative Bestände zu vermeiden.
1. Als Benutzer möchte ich die Warenbewegungen eines Produkts einsehen, um Bestandsänderungen nachvollziehen zu können.




```mermaid
flowchart LR

%%==========================
%% Akteure
%%==========================
Benutzer([Benutzer])
Lagerverwalter([Lagerverwalter])
Lagerassistent([Lagerassistent])

%% Vererbung
Lagerverwalter -->|ist ein| Benutzer
Lagerassistent -->|ist ein| Benutzer

%%==========================
%% Systemgrenze
%%==========================
subgraph LVS["Lagerverwaltungssystem"]

Anmelden([Anmelden])
Abmelden([Abmelden])
BewegungEinesProduktEinsehen([Bewegung eines ProduktEinsehen])
ProduktAnlegen([Produkt anlegen])
ProduktBearbeiten([Produkt bearbeiten])
ProduktLoeschen([Produkt löschen])
ProduktSuchen([Produkt suchen])

LagerbestandAnzeigen([Lagerbestand anzeigen])

Wareneingang([Wareneingang erfassen])
Warenausgang([Warenausgang erfassen])

LagerbestandPruefen([Lagerbestand prüfen])
LagerbestandAktualisieren([Lagerbestand aktualisieren])

end

%%==========================
%% Gemeinsame Funktionen
%%==========================
Benutzer --- Anmelden
Benutzer --- Abmelden
Benutzer --- ProduktSuchen
Benutzer --- LagerbestandAnzeigen
Benutzer --- Wareneingang
Benutzer --- Warenausgang

%%==========================
%% Nur Lagerverwalter
%%==========================
Lagerverwalter --- ProduktAnlegen
Lagerverwalter --- ProduktBearbeiten
Lagerverwalter --- ProduktLoeschen
Lagerverwalter --- BewegungEinesProduktEinsehen

%%==========================
%% Include-Beziehungen
%%==========================
Wareneingang -.->|«include»| LagerbestandAktualisieren

Warenausgang -.->|«include»| LagerbestandPruefen
Warenausgang -.->|«include»| LagerbestandAktualisieren

```


## Aktivitätsdiagramm – Produkt anlegen

**Vorbedingung:** Der Benutzer ist als Lagerverwalter angemeldet.

## Aktivitätsdiagramm – Produkt anlegen

```mermaid
flowchart TD
    Start((Start)) --> Benutzer["Benutzer"]
    Benutzer --> Klicken["Auf Neues Produkt klicken"]
    Klicken --> Identitaet["Identität und Berechtigung prüfen"]
    Identitaet --> Rolle{"Ist der Benutzer Lagerverwalter?"}

    Rolle -->|Nein| Ende((Ende))
    Rolle -->|Ja| Eingabe["Produktinformationen eingeben"]

    Eingabe --> Pruefen["Prüfen, ob das Produkt bereits existiert"]
    Pruefen --> Existiert{"Ist das Produkt bereits vorhanden?"}

    Existiert -->|Ja| Fehler["Fehlermeldung anzeigen"]
    Fehler --> Ende

    Existiert -->|Nein| Speichern["Produktinformationen speichern"]
    Speichern --> Bestand["Lagerbestand aktualisieren: Neues Produkt mit Bestand 0 aufnehmen"]
    Bestand --> Ende
```
## Aktivitätsdiagramm – Produktinformationen bearbeiten

```mermaid
flowchart TD

    A([Start])
    B[Produkt auswählen]
    C[Produktinformationen anzeigen]
    D[Produktinformationen bearbeiten]
    E[Daten validieren]
    F{Sind die Daten gültig?}
    G[Fehlermeldung anzeigen]
    H[Änderungen speichern]
    I[Produktinformationen aktualisieren]
    J[Bestätigung anzeigen]
    K([Ende])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    F -- Nein --> G
    G --> D

    F -- Ja --> H
    H --> I
    I --> J
    J --> K
```

## Aktivitätsdiagramm – Produkt löschen

```mermaid
flowchart TD

    A([Start])
    B[Produkt auswählen]
    C[Produktinformationen anzeigen]
    D{Produkt löschen?}
    E[Abbrechen]
    F[Produkt aus der Datenbank löschen]
    G[Bestätigung anzeigen]
    H([Ende])

    A --> B
    B --> C
    C --> D

    D -- Nein --> E
    E --> H

    D -- Ja --> F
    F --> G
    G --> H
```
## Aktivitätsdiagramm – Produkt anhang seines Namen suchen

```mermaid
flowchart TD

    A([Start])
    B[Suchbegriff eingeben]
    C[Suche starten]
    D{Produkt gefunden?}
    E[Produktinformationen anzeigen]
    F[Kein Produkt gefunden anzeigen]
    G([Ende])

    A --> B
    B --> C
    C --> D

    D -- Ja --> E
    E --> G

    D -- Nein --> F
    F --> G
```
## Aktivitätsdiagramm – Lagerbestände anzeigen

```mermaid
flowchart TD

    A([Start])
    B[Lagerbestand aufrufen]
    C[Lagerbestandsdaten aus der Datenbank abrufen]
    D{Produkte vorhanden?}
    E[Lagerbestand anzeigen]
    F[Keine Produkte im Lager vorhanden anzeigen]
    G([Ende])

    A --> B
    B --> C
    C --> D

    D -- Ja --> E
    E --> G

    D -- Nein --> F
    F --> G
```


## Aktivitätsdiagramm – Wareneingang erfassen

```mermaid
flowchart TD
    Start((Start)) --> Benutzer["Benutzer"]
    Benutzer --> Klicken["Auf Wareneingang erfassen klicken"]

    Klicken --> Identitaet["Identität und Berechtigung prüfen"]
    Identitaet --> Rolle{"Ist der Benutzer Lagerverwalter oder Lagerassistent?"}

    Rolle -->|Nein| Ende((Ende))
    Rolle -->|Ja| Auswahl["Produkt suchen und auswählen"]

    Auswahl --> Eingabe["Menge eingeben"]
    Eingabe --> Pruefen["Eingaben prüfen"]
    Pruefen --> Gueltig{"Sind die Eingaben gültig und ist die Menge größer als 0?"}

    Gueltig -->|Nein| Fehler["Fehlermeldung anzeigen"]
    Fehler --> Eingabe

    Gueltig -->|Ja| Speichern["Produktinformation und Lagerbestand aktualisieren"]
    Speichern --> Ende
```


## Aktivitätsdiagramm – Warenausgang erfassen

```mermaid
flowchart TD
    Start((Start)) --> Benutzer["Benutzer"]
    Benutzer --> Klicken["Auf Warenausgang erfassen klicken"]

    Klicken --> Identitaet["Identität und Berechtigung prüfen"]
    Identitaet --> Rolle{"Ist der Benutzer Lagerverwalter oder Lagerassistent?"}

    Rolle -->|Nein| Ende((Ende))
    Rolle -->|Ja| Auswahl["Produkt suchen und auswählen"]

    Auswahl --> Eingabe["Menge eingeben"]
    Eingabe --> Pruefen["Eingaben prüfen"]
    Pruefen --> Gueltig{"Sind die Eingaben gültig und ist die Menge größer als 0?"}

    Gueltig -->|Nein| Eingabefehler["Fehlermeldung anzeigen"]
    Eingabefehler --> Eingabe

    Gueltig -->|Ja| Bestandspruefung["Verfügbaren Lagerbestand prüfen"]
    Bestandspruefung --> Ausreichend{"Ist die angeforderte Menge kleiner oder gleich dem verfügbaren Lagerbestand?"}

    Ausreichend -->|Nein| Bestandsfehler["Warenausgang ablehnen: Nicht genügend Bestand. Lagerbestand bleibt unverändert."]
    Bestandsfehler --> Eingabe

    Ausreichend -->|Ja| Speichern["Produktinformationen und Lagerbestand aktualisieren"]
    Speichern --> Ende
```

## Aktivitätsdiagramm – Warenbewegungen eines Produkts einsehen

```mermaid
flowchart TD
    Start((Start)) --> Benutzer["Benutzer"]
    Benutzer --> Klicken["Auf Warenbewegungen einsehen klicken"]

    Klicken --> Identitaet["Identität und Berechtigung prüfen"]
    Identitaet --> Rolle{"Ist der Benutzer Lagerverwalter?"}

    Rolle -->|Nein| Ende((Ende))
    Rolle -->|Ja| Auswahl["Produkt suchen und auswählen"]

    Auswahl --> Laden["Warenbewegungen des Produkts laden"]
    Laden --> Vorhanden{"Sind Warenbewegungen vorhanden?"}

    Vorhanden -->|Nein| Leer["Hinweis anzeigen: Keine Warenbewegungen vorhanden"]
    Leer --> Ende

    Vorhanden -->|Ja| Anzeigen["Diagramm mit Menge und Datum anzeigen"]
    Anzeigen --> Ende
```

## Aktivitätsdiagramm – Anmelden

```mermaid
flowchart TD
    Start((Start)) --> Benutzer["Benutzer"]
    Benutzer --> Klicken["Auf Anmelden klicken"]

    Klicken --> Formular["Anmeldeformular anzeigen"]
    Formular --> Eingabe["Benutzername und Passwort eingeben"]
    Eingabe --> Absenden["Auf Anmelden klicken"]

    Absenden --> Pruefen["Eingaben prüfen"]
    Pruefen --> Vollstaendig{"Sind alle Pflichtfelder ausgefüllt?"}

    Vollstaendig -->|Nein| Eingabefehler["Hinweis anzeigen: Benutzername und Passwort eingeben"]
    Eingabefehler --> Eingabe

    Vollstaendig -->|Ja| Identitaet["Benutzername und Passwort überprüfen"]
    Identitaet --> Gueltig{"Sind die Anmeldedaten gültig?"}

    Gueltig -->|Nein| Fehler["Fehlermeldung anzeigen: Benutzername oder Passwort ist falsch"]
    Fehler --> Eingabe

    Gueltig -->|Ja| Sitzung["Sitzung erstellen und Benutzerrolle ermitteln"]
    Sitzung --> Ansicht["Startseite mit den erlaubten Funktionen anzeigen"]
    Ansicht --> Ende((Ende))
```

## Funktionale und technische Systemübersicht

```mermaid
flowchart TB
    LV["Lagerverwalter"]
    LA["Lagerassistent"]

    subgraph SYSTEM["Lagerverwaltungssystem"]
        direction TB

        subgraph FRONTEND["Frontend · Angular / TypeScript · Container"]
            LOGIN(["Anmelden / Abmelden"])
            PRODUKTE(["Produkte suchen und Lagerbestand anzeigen"])
            VERWALTUNG(["Produkte anlegen, bearbeiten und löschen"])
            EINGANG(["Wareneingang erfassen"])
            AUSGANG(["Warenausgang erfassen"])
            KURVE(["Monatliche Warenausgänge des ausgewählten Produkts anzeigen"])
            HISTORIE(["Warenbewegungen eines Produkts einsehen"])
        end

        subgraph BACKEND_A["Backend A · Node.js / TypeScript · Container"]
            AUTH["Authentifizierung und Berechtigungen"]
            PRODUKTLOGIK["Produktverwaltung"]
            STOCK["Menge und Lagerbestand prüfen"]
            MOVEMENT["Lagerbewegung speichern"]
            EVENT["Ereignis zur gespeicherten Bewegung bereitstellen"]
        end

        SQL[("Relationale Datenbank · Container<br/>Benutzer · Produkt · Lagerbewegung")]

        TRANSPORT["Kommunikation zwischen A und B<br/>Alternative 1: Ereignis über HTTP API<br/>Alternative 2: Ereignis über RabbitMQ"]

        subgraph BACKEND_B["Backend B · Node.js / TypeScript · Container"]
            RECEIVE["Ereignis empfangen und prüfen"]
            JOURNAL["Bewegungshistorie speichern"]
            READ["Berechtigung prüfen und Historie bereitstellen"]
        end

        NOSQL[("NoSQL Datenbank · Container<br/>Bewegungsjournal")]
    end

    LV --- LOGIN
    LV --- PRODUKTE
    LV --- VERWALTUNG
    LV --- EINGANG
    LV --- AUSGANG
    LV --- KURVE
    LV --- HISTORIE

    LA --- LOGIN
    LA --- PRODUKTE
    LA --- EINGANG
    LA --- AUSGANG

    LOGIN -->|"HTTP API"| AUTH
    PRODUKTE -->|"HTTP API"| PRODUKTLOGIK
    VERWALTUNG -->|"HTTP API"| PRODUKTLOGIK
    EINGANG -->|"HTTP API"| STOCK
    AUSGANG -->|"HTTP API"| STOCK

    AUTH --> SQL
    PRODUKTLOGIK --> SQL
    STOCK -->|"Bei erfolgreicher Prüfung"| MOVEMENT
    MOVEMENT --> SQL
    MOVEMENT -->|"Nach erfolgreicher Speicherung"| EVENT

    EVENT --> TRANSPORT
    TRANSPORT --> RECEIVE
    RECEIVE --> JOURNAL
    JOURNAL --> NOSQL

    HISTORIE -->|"HTTP API"| READ
    KURVE -->|"HTTP API · monatliche Ausgänge"| READ
    READ --> NOSQL
```