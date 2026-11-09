USER STORIES
User stories:
1.  Als Benutzer möchte ich mich mit E-Mail-Adresse und Passwort anmelden, um auf die Lagerverwaltung zuzugreifen.

1.  Als angemeldeter Benutzer möchte ich mich abmelden, um meinen Zugang zur Lagerverwaltung zu beenden.
1.  Als Lagerverwalter möchte ich ein Produkt mit Name und Beschreibung anlegen, um es in den Lagerbestand aufzunehmen.
1.  Als Lagerverwalter möchte ich Name und Beschreibung eines Produkts ändern, um seine Informationen aktuell zu halten.
1.  Als Lagerverwalter möchte ich ein ungenutztes Produkt löschen, um es aus der Produktliste zu entfernen.
1.  Als Benutzer möchte ich nach einem Teil des Produktnamens suchen, um ein Produkt schnell zu finden.
1.  Als Benutzer möchte ich die aktuelle Menge jedes Produkts in der Produktliste sehen, um den verfügbaren Bestand zu kennen.
1.  Als Benutzer möchte ich für ein Produkt einen Wareneingang mit einer positiven Menge erfassen, um seinen Bestand zu erhöhen.
1.  Als Benutzer möchte ich für ein Produkt einen Warenausgang mit einer positiven Menge erfassen, um seinen Bestand zu verringern.
1.  Als Benutzer möchte ich bei unzureichendem Bestand eine Meldung erhalten, damit ich weiß, warum mein Warenausgang abgelehnt wurde.
1.  Als Benutzer möchte ich die Warenbewegungen eines ausgewählten Produkts einsehen, um Bestandsänderungen nachzuvollziehen.
1.  Als Benutzer möchte ich in der Produktliste eine Kurve der monatlichen Ausgangsmengen des ausgewählten Produkts für die letzten 12 Monate sehen, um seinen Warenabfluss zu verfolgen.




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




**Vorbedingung:** Der Benutzer ist als Lagerverwalter angemeldet.

## Aktivitätsdiagramm – Produkt anlegen


# Aktivitätsdiagramm – Produkt anlegen

## 1. Beschreibung

Dieses Aktivitätsdiagramm beschreibt den Ablauf des Anwendungsfalls
**UC-01: Produkt anlegen** im Lagerverwaltungssystem.

Es zeigt die Interaktion zwischen dem Lagerverwalter und dem
Lagerverwaltungssystem, einschließlich der Validierung der Produktdaten,
der Berechtigungsprüfung und der Speicherung in PostgreSQL.

## 2. Beteiligte

- **Lagerverwalter:** Gibt die Produktdaten ein und startet die Speicherung.
- **Lagerverwaltungssystem:** Prüft die Eingaben, kontrolliert die
  Berechtigung und speichert das Produkt in der Datenbank.

## 3. Aktivitätsdiagramm

```mermaid
flowchart TB
    Start((Start))

    subgraph USER["Lagerverwalter"]
      direction TB
      U1["Produkt hinzufügen auswählen"]
      U2["Produktdaten eingeben"]
      U3["Auf Speichern klicken"]
      U4["Eingaben korrigieren"]
      U5["Ergebnis ansehen"]
    end

    subgraph SYS["Lagerverwaltungssystem"]
      direction TB
      S1["Formular anzeigen"]
      S2{"Eingaben gültig?"}
      S3["Fehlermeldung anzeigen"]
      S4{"Berechtigung vorhanden?"}
      S5{"Artikelnummer bereits vorhanden?"}
      S6["Produkt in PostgreSQL speichern"]
      S7{"Speicherung erfolgreich?"}
      S8["Erfolgsmeldung anzeigen"]
      S9["Speicherfehler anzeigen"]
      S10["Zugriff verweigern"]
    end

    End((Ende))

    Start --> U1
    U1 --> S1
    S1 --> U2
    U2 --> U3
    U3 --> S2

    S2 -->|Nein| S3
    S3 --> U4
    U4 --> U3

    S2 -->|Ja| S4
    S4 -->|Nein| S10
    S10 --> End

    S4 -->|Ja| S5
    S5 -->|Ja| S3
    S5 -->|Nein| S6

    S6 --> S7
    S7 -->|Nein| S9
    S7 -->|Ja| S8

    S8 --> U5
    U5 --> End
    S9 --> End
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




# Use-Case-Diagramm – Lagerverwaltungssystem

## Beschreibung

Das Use-Case-Diagramm beschreibt die Funktionen unseres Lagerverwaltungssystems und die Interaktionen zwischen den Benutzern und dem System.

Das System unterscheidet zwei Benutzerrollen:

- Lagerverwalter: Kann Produkte verwalten, Lagerbewegungen durchführen und Nachbestellungen auslösen.
- Lagerassistent: Kann Produkte suchen, Lagerbestände anzeigen sowie Wareneingänge und Warenausgänge erfassen.

Beide Rollen erben die gemeinsamen Funktionen des allgemeinen Benutzers.

## Use-Case-Diagramm

```mermaid
flowchart TB
    U["👤 Benutzer"]
    V["👤 Lagerverwalter"]
    A["👤 Lagerassistent"]

    V -.->|erbt von| U
    A -.->|erbt von| U

    subgraph SYS["Lagerverwaltungssystem"]
      direction TB
      L(["Anmelden"])
      P(["Produkte suchen / anzeigen"])
      B(["Lagerbestand anzeigen"])
      E(["Wareneingang erfassen"])
      X(["Warenausgang erfassen"])
      H(["Historie anzeigen"])
      C(["Produkt anlegen"])
      M(["Produkt bearbeiten"])
      D(["Produkt löschen"])
      N(["Nachbestellung auslösen"])

      R1(["Zugangsdaten prüfen"])
      R2(["Produktdaten validieren"])
      R3(["Produkt speichern"])
      R4(["Bestand prüfen"])
      R5(["Bestand aktualisieren"])
      R6(["Lagerbewegung speichern"])
      R7(["Daten aus Datenbank abrufen"])
      R8(["Berechtigung prüfen"])
    end

    U --- L
    U --- P
    U --- B
    U --- E
    U --- X
    U --- H

    V --- C
    V --- M
    V --- D
    V --- N

    L -.->|include| R1
    P -.->|include| R7
    B -.->|include| R7
    C -.->|include| R2
    C -.->|include| R3
    M -.->|include| R2
    X -.->|include| R4
    X -.->|include| R5
    X -.->|include| R6
    E -.->|include| R5
    E -.->|include| R6
    D -.->|include| R8
    N -.->|include| R8

    style SYS fill:transparent,stroke:#64748b,stroke-width:2px
```

## Aufgaben des Systems

| Anwendungsfall | Aufgabe des Systems |
|---|---|
| Anmelden | Zugangsdaten überprüfen |
| Produkt anlegen | Produktdaten validieren und speichern |
| Produkt bearbeiten | Änderungen prüfen und speichern |
| Produkt löschen | Berechtigung überprüfen und Produkt löschen |
| Produkt suchen | Passende Produkte aus der Datenbank abrufen |
| Lagerbestand anzeigen | Aktuelle Bestandsdaten bereitstellen |
| Wareneingang erfassen | Lagerbestand erhöhen und Bewegung speichern |
| Warenausgang erfassen | Bestand prüfen, reduzieren und Bewegung speichern |
| Historie anzeigen | Gespeicherte Lagerbewegungen abrufen |
| Nachbestellung auslösen | Berechtigung prüfen und Nachbestellung erfassen |


# Sequenzdiagramme – Lagerverwaltungssystem


# Sequenzdiagramme – Lagerverwaltungssystem

## Systemarchitektur

Das Lagerverwaltungssystem verwendet folgende Architektur:

- **Frontend:** Angular mit TypeScript
- **Backend:** Node.js, Express und TypeScript
- **Relationale Datenbank:** PostgreSQL
- **NoSQL-Datenbank:** MongoDB
- **API-Kommunikation:** REST über HTTP mit JSON
- **API-Dokumentation:** Swagger / OpenAPI

Alle REST-Endpunkte werden von einem gemeinsamen Backend bereitgestellt.

PostgreSQL speichert Benutzer, Produkte, Lagerbestände, Lagerbewegungen und Nachbestellungen. MongoDB ist für zusätzliche Analysen vorgesehen.

**Hinweis:** Die Diagramme beschreiben die geplante Zielimplementierung. Noch nicht implementierte Funktionen werden später ergänzt.

---

## UC-01 – Produkt anlegen

**Akteur:** Lagerverwalter

**API:** `POST /api/products`

```mermaid
sequenceDiagram
    actor V as Lagerverwalter
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    V->>F: Produktformular öffnen
    F-->>V: Formular anzeigen
    V->>F: Produktdaten und Foto eingeben
    V->>F: Speichern klicken
    F->>B: POST /api/products
    B->>B: Berechtigung und Eingaben prüfen
    B->>DB: Produkt speichern
    DB-->>B: Produkt-ID zurückgeben
    B-->>F: 201 Created + Produkt
    F-->>V: Erfolgsmeldung anzeigen
```

---

## UC-02 – Produkt bearbeiten

**Akteur:** Lagerverwalter

**APIs:** `GET /api/products/:id`, `PUT /api/products/:id`

```mermaid
sequenceDiagram
    actor V as Lagerverwalter
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    V->>F: Produkt auswählen
    F->>B: GET /api/products/:id
    B->>DB: Produkt suchen
    DB-->>B: Produktdaten
    B-->>F: 200 OK + Produktdaten
    F-->>V: Bearbeitungsformular anzeigen
    V->>F: Produktdaten ändern
    V->>F: Speichern klicken
    F->>B: PUT /api/products/:id
    B->>B: Berechtigung und Daten prüfen
    B->>DB: Produkt aktualisieren
    DB-->>B: Aktualisierung erfolgreich
    B-->>F: 200 OK
    F-->>V: Aktualisiertes Produkt anzeigen
```

---

## UC-03 – Produkt löschen

**Akteur:** Lagerverwalter

**API:** `DELETE /api/products/:id`

```mermaid
sequenceDiagram
    actor V as Lagerverwalter
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    V->>F: Produkt auswählen
    V->>F: Löschen klicken
    F-->>V: Sicherheitsabfrage anzeigen
    V->>F: Löschung bestätigen
    F->>B: DELETE /api/products/:id
    B->>B: Berechtigung prüfen
    B->>DB: Produkt prüfen und löschen

    alt Löschung erlaubt
        DB-->>B: Erfolgreich gelöscht
        B-->>F: 204 No Content
        F-->>V: Produkt aus Liste entfernen
    else Löschung nicht erlaubt
        DB-->>B: Löschung nicht möglich
        B-->>F: 409 Conflict
        F-->>V: Fehlermeldung anzeigen
    end
```

---

## UC-04 – Produkt suchen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `GET /api/products?search=...`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: Suchbegriff eingeben
    F->>B: GET /api/products?search=...
    B->>DB: Produkte nach Namen suchen
    DB-->>B: Suchergebnisse
    B-->>F: 200 OK + Produktliste

    alt Produkte gefunden
        F-->>U: Gefundene Produkte anzeigen
    else Keine Produkte gefunden
        F-->>U: Keine Treffer anzeigen
    end
```

---

## UC-05 – Lagerbestand anzeigen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `GET /api/stock`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: Lagerbestand öffnen
    F->>B: GET /api/stock
    B->>DB: Lagerbestände abrufen
    DB-->>B: Bestandsdaten
    B-->>F: 200 OK + Lagerbestände
    F->>F: Bestände mit Mindestbestand vergleichen
    F-->>U: Lagerbestand anzeigen
    Note over F,U: Niedrige Bestände rot markieren
```

---

## UC-06 – Wareneingang erfassen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `POST /api/stock/in`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: Wareneingang öffnen
    U->>F: Produkt und Menge eingeben
    U->>F: Wareneingang bestätigen
    F->>B: POST /api/stock/in
    B->>B: Eingaben und Berechtigung prüfen
    B->>DB: Transaktion starten
    B->>DB: Lagerbestand erhöhen
    B->>DB: Lagerbewegung speichern
    B->>DB: Transaktion abschließen
    DB-->>B: Buchung erfolgreich
    B-->>F: 200 OK + neuer Bestand
    F-->>U: Erfolgsmeldung anzeigen
```

---

## UC-07 – Warenausgang erfassen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `POST /api/stock/out`

**Geschäftsregel:** Der Lagerbestand darf nicht negativ werden.

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: Warenausgang öffnen
    U->>F: Produkt und Menge eingeben
    U->>F: Warenausgang bestätigen
    F->>B: POST /api/stock/out
    B->>B: Eingaben und Berechtigung prüfen
    B->>DB: Transaktion starten
    B->>DB: Bestand atomar prüfen und reduzieren

    alt Bestand ausreichend
        DB-->>B: Bestandsänderung erfolgreich
        B->>DB: Lagerbewegung speichern
        B->>DB: Transaktion bestätigen
        DB-->>B: Buchung erfolgreich
        B-->>F: 200 OK + neuer Bestand
        F-->>U: Warenausgang erfolgreich
    else Bestand nicht ausreichend
        DB-->>B: Bestandsänderung abgelehnt
        B->>DB: Transaktion zurückrollen
        B-->>F: 409 Conflict
        F-->>U: Nicht genügend Lagerbestand
    end
```

---

## UC-08 – Nachbestellung auslösen

**Akteur:** Lagerverwalter

**API:** `POST /api/reorders`

```mermaid
sequenceDiagram
    actor V as Lagerverwalter
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    V->>F: Produkt mit niedrigem Bestand auswählen
    V->>F: Nachbestellen klicken
    F->>B: POST /api/reorders
    B->>B: Berechtigung und Bestellmenge prüfen
    B->>DB: Nachbestellung speichern
    DB-->>B: Bestellnummer zurückgeben
    B-->>F: 201 Created
    F-->>V: Nachbestellung bestätigt
```

**Hinweis:** Zunächst wird eine interne Nachbestellung gespeichert. Eine externe Lieferantenanbindung ist nicht Bestandteil des MVP.

---

## UC-09 – Lagerhistorie anzeigen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `GET /api/movements`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: Historie öffnen
    F->>B: GET /api/movements
    B->>DB: Lagerbewegungen abfragen
    DB-->>B: Bewegungsdaten
    B-->>F: 200 OK + Historie
    F-->>U: Historientabelle anzeigen

    opt Benutzer filtert die Historie
        U->>F: Filter auswählen
        F->>B: GET /api/movements?type=IN
        B->>DB: Gefilterte Bewegungen abfragen
        DB-->>B: Gefilterte Daten
        B-->>F: 200 OK
        F-->>U: Gefilterte Historie anzeigen
    end
```

---

## UC-10 – Dashboard anzeigen

**Akteure:** Lagerverwalter und Lagerassistent

**API:** `GET /api/dashboard/summary`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant P as PostgreSQL
    participant M as MongoDB

    U->>F: Dashboard öffnen
    F->>B: GET /api/dashboard/summary
    B->>P: Aktuelle Bestandskennzahlen berechnen
    P-->>B: Produkte und Lagerbestände

    opt MongoDB-Analysen sind verfügbar
        B->>M: Zusätzliche Analysewerte abfragen
        M-->>B: Statistische Daten
    end

    B-->>F: 200 OK + Dashboard-Daten
    F-->>U: Kennzahlen und Diagramme anzeigen
```

---

## UC-11 – Benutzer anmelden und abmelden

**Akteure:** Lagerverwalter und Lagerassistent

**APIs:** `POST /api/login`, `POST /api/logout`

```mermaid
sequenceDiagram
    actor U as Benutzer
    participant F as Angular Frontend
    participant B as Express Backend
    participant DB as PostgreSQL

    U->>F: E-Mail und Passwort eingeben
    F->>B: POST /api/login
    B->>DB: Benutzer anhand der E-Mail suchen
    DB-->>B: Benutzer und Passwort-Hash
    B->>B: Passwort überprüfen

    alt Zugangsdaten korrekt
        B-->>F: 200 OK + Sitzung
        F-->>U: Dashboard anzeigen
        U->>F: Abmelden klicken
        F->>B: POST /api/logout
        B->>B: Sitzung ungültig machen
        B-->>F: 200 OK
        F-->>U: Loginseite anzeigen
    else Zugangsdaten falsch
        B-->>F: 401 Unauthorized
        F-->>U: Fehlermeldung anzeigen
    end
```

---

## Übersicht aller Sequenzdiagramme

| ID | Anwendungsfall | REST-Endpunkt | Datenbank |
|---|---|---|---|
| UC-01 | Produkt anlegen | POST /api/products | PostgreSQL |
| UC-02 | Produkt bearbeiten | PUT /api/products/:id | PostgreSQL |
| UC-03 | Produkt löschen | DELETE /api/products/:id | PostgreSQL |
| UC-04 | Produkt suchen | GET /api/products?search=... | PostgreSQL |
| UC-05 | Lagerbestand anzeigen | GET /api/stock | PostgreSQL |
| UC-06 | Wareneingang erfassen | POST /api/stock/in | PostgreSQL |
| UC-07 | Warenausgang erfassen | POST /api/stock/out | PostgreSQL |
| UC-08 | Nachbestellung auslösen | POST /api/reorders | PostgreSQL |
| UC-09 | Lagerhistorie anzeigen | GET /api/movements | PostgreSQL |
| UC-10 | Dashboard anzeigen | GET /api/dashboard/summary | PostgreSQL / MongoDB |
| UC-11 | Anmelden und abmelden | POST /api/login, POST /api/logout | PostgreSQL |



**Liste der APIs

# REST-API-Dokumentation – Lagerverwaltungssystem

## 1. Übersicht

Das Lagerverwaltungssystem verwendet REST-APIs zur Kommunikation
zwischen dem Angular-Frontend und den Node.js-/Express-Backends.

Die Anwendung besteht aus zwei Backend-Services:

- **Inventory Backend:** Benutzerverwaltung, Produkte, Lagerbestand,
  Wareneingang, Warenausgang und Nachbestellungen.
- **Analytics Backend:** Lagerhistorie, Statistiken und Auswertungen.

### Verwendete Technologien

| Komponente | Technologie |
|---|---|
| Frontend | Angular / TypeScript |
| Backend 1 | Node.js / Express / TypeScript |
| Backend 2 | Node.js / Express / TypeScript |
| Relationale Datenbank | PostgreSQL |
| NoSQL-Datenbank | MongoDB |
| API-Stil | REST |
| Datenformat | JSON |
| Protokoll | HTTP / HTTPS |

### Basis-URLs (lokale Entwicklung)

Inventory Backend:
`http://localhost:3000/api`

Analytics Backend:
`http://localhost:3001/api`

Die Ports sind vorgeschlagen und können später angepasst werden.

---

## 2. Authentifizierung

| Methode | API-Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/login` | Benutzer anmelden |
| POST | `/api/logout` | Benutzer abmelden |
| GET | `/api/me` | Informationen des angemeldeten Benutzers abrufen |

### POST /api/login

**Aufgabe:** Benutzer authentifizieren.

Request:

```json
{
  "email": "manager@example.com",
  "password": "beispielpasswort"
}
```

Response (200 OK):

```json
{
  "id": 1,
  "name": "Max",
  "role": "LAGERVERWALTER"
}
```

Bei einer Anmeldung mit serverseitiger Session wird zusätzlich
ein sicheres Session-Cookie gesetzt.

Mögliche Fehler:
- 400 Bad Request
- 401 Unauthorized

---

## 3. Produktverwaltung

| Methode | API-Endpunkt | Beschreibung | Berechtigung |
|---|---|---|---|
| GET | `/api/products` | Alle Produkte anzeigen | Beide Rollen |
| GET | `/api/products/:id` | Einzelnes Produkt anzeigen | Beide Rollen |
| GET | `/api/products?search=name` | Produkte nach Namen suchen | Beide Rollen |
| POST | `/api/products` | Neues Produkt anlegen | Lagerverwalter |
| PUT | `/api/products/:id` | Produkt bearbeiten | Lagerverwalter |
| DELETE | `/api/products/:id` | Produkt löschen | Lagerverwalter |

### GET /api/products

**Aufgabe:** Produktliste abrufen.

Response (200 OK):

```json
[
  {
    "id": 1,
    "name": "Laptop Lenovo",
    "sku": "LAP-001",
    "category": "Elektronik",
    "price": 799.99,
    "quantity": 15,
    "minQuantity": 5
  }
]
```

### POST /api/products

**Aufgabe:** Neues Produkt anlegen.

Request:

```json
{
  "name": "Laptop Lenovo",
  "sku": "LAP-001",
  "category": "Elektronik",
  "description": "Business-Laptop",
  "price": 799.99,
  "quantity": 15,
  "minQuantity": 5
}
```

Response:
- 201 Created – Produkt erfolgreich angelegt
- 400 Bad Request – Ungültige Eingaben
- 401 Unauthorized – Nicht angemeldet
- 403 Forbidden – Keine Berechtigung
- 409 Conflict – Artikelnummer bereits vorhanden

### PUT /api/products/:id

**Aufgabe:** Produktinformationen aktualisieren.

Beispiel:
`PUT /api/products/1`

Request:

```json
{
  "name": "Laptop Lenovo ThinkPad",
  "sku": "LAP-001",
  "category": "Elektronik",
  "description": "Business-Laptop",
  "price": 749.99,
  "minQuantity": 5
}
```

Response:
- 200 OK – Produkt aktualisiert
- 400 Bad Request – Ungültige Eingaben
- 403 Forbidden – Keine Berechtigung
- 404 Not Found – Produkt nicht vorhanden
- 409 Conflict – Artikelnummer bereits vergeben

Hinweis: Die Bestandsmenge wird nicht über diesen Endpunkt
geändert, sondern über Wareneingang und Warenausgang.

### DELETE /api/products/:id

**Aufgabe:** Produkt löschen.

Beispiel:
`DELETE /api/products/1`

Response:
- 204 No Content – Produkt gelöscht
- 403 Forbidden – Keine Berechtigung
- 404 Not Found – Produkt nicht vorhanden
- 409 Conflict – Löschen aufgrund vorhandener Referenzen nicht erlaubt

---

## 4. Lagerbestand

| Methode | API-Endpunkt | Beschreibung | Berechtigung |
|---|---|---|---|
| GET | `/api/stock` | Alle Lagerbestände abrufen | Beide Rollen |
| GET | `/api/stock/low` | Produkte mit niedrigem Bestand abrufen | Beide Rollen |
| POST | `/api/stock/in` | Wareneingang erfassen | Beide Rollen |
| POST | `/api/stock/out` | Warenausgang erfassen | Beide Rollen |

### GET /api/stock

**Aufgabe:** Aktuelle Lagerbestände abrufen.

Response (200 OK):

```json
[
  {
    "productId": 1,
    "productName": "Laptop Lenovo",
    "quantity": 15,
    "minQuantity": 5,
    "lowStock": false
  }
]
```

### GET /api/stock/low

**Aufgabe:** Produkte anzeigen, deren Bestand kleiner oder
gleich dem Mindestbestand ist.

Response (200 OK):

```json
[
  {
    "productId": 2,
    "productName": "Tastatur",
    "quantity": 3,
    "minQuantity": 5,
    "lowStock": true
  }
]
```

### POST /api/stock/in

**Aufgabe:** Wareneingang erfassen und Lagerbestand erhöhen.

Request:

```json
{
  "productId": 1,
  "quantity": 10,
  "note": "Neue Lieferung"
}
```

Das Backend:
1. Prüft die Berechtigung.
2. Validiert die Eingangsmenge.
3. Prüft, ob das Produkt existiert.
4. Erhöht den Lagerbestand atomar.
5. Speichert die Lagerbewegung.
6. Bestätigt den Wareneingang.

Response (200 OK):

```json
{
  "productId": 1,
  "previousQuantity": 15,
  "change": 10,
  "newQuantity": 25,
  "message": "Wareneingang erfolgreich"
}
```

### POST /api/stock/out

**Aufgabe:** Warenausgang erfassen und Lagerbestand reduzieren.

Request:

```json
{
  "productId": 1,
  "quantity": 5,
  "note": "Ausgabe an Abteilung"
}
```

Das Backend:
1. Prüft die Berechtigung.
2. Validiert die Ausgangsmenge.
3. Prüft den verfügbaren Lagerbestand.
4. Reduziert den Bestand atomar.
5. Speichert die Lagerbewegung.
6. Bestätigt den Warenausgang.

Response (200 OK):

```json
{
  "productId": 1,
  "previousQuantity": 25,
  "change": -5,
  "newQuantity": 20,
  "message": "Warenausgang erfolgreich"
}
```

Fehler:
- 400 Bad Request – Menge ungültig
- 404 Not Found – Produkt nicht gefunden
- 409 Conflict – Nicht genügend Lagerbestand

Wichtige Geschäftsregel:

**Der Lagerbestand darf niemals negativ werden.**

---

## 5. Lagerhistorie – Analytics Backend

| Methode | API-Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/movements` | Alle Lagerbewegungen anzeigen |
| GET | `/api/movements?productId=1` | Bewegungen eines Produkts anzeigen |
| GET | `/api/movements?type=IN` | Wareneingänge filtern |
| GET | `/api/movements?type=OUT` | Warenausgänge filtern |

### GET /api/movements

**Aufgabe:** Lagerbewegungen aus MongoDB abrufen.

Response (200 OK):

```json
[
  {
    "id": "movement-001",
    "productId": 1,
    "type": "IN",
    "quantity": 10,
    "createdAt": "2026-10-24T10:00:00Z"
  },
  {
    "id": "movement-002",
    "productId": 1,
    "type": "OUT",
    "quantity": 5,
    "createdAt": "2026-10-24T12:00:00Z"
  }
]
```

Die führenden Lagerbewegungen werden im Inventory Backend
transaktional gespeichert. Das Analytics Backend kann diese
Ereignisse zusätzlich in MongoDB für Auswertungen halten.

---

## 6. Nachbestellungen

| Methode | API-Endpunkt | Beschreibung | Berechtigung |
|---|---|---|---|
| POST | `/api/reorders` | Nachbestellung auslösen | Lagerverwalter |
| GET | `/api/reorders` | Nachbestellungen anzeigen | Lagerverwalter |

### POST /api/reorders

**Aufgabe:** Nachbestellung für ein Produkt erstellen.

Request:

```json
{
  "productId": 1,
  "quantity": 20
}
```

Response (201 Created):

```json
{
  "id": 101,
  "productId": 1,
  "quantity": 20,
  "status": "CREATED",
  "message": "Nachbestellung erfasst"
}
```

Im MVP wird die Nachbestellung intern gespeichert.
Eine direkte Lieferantenanbindung ist zunächst nicht vorgesehen.

---

## 7. Dashboard und Statistiken

| Methode | API-Endpunkt | Beschreibung | Backend |
|---|---|---|---|
| GET | `/api/dashboard/summary` | Lagerkennzahlen abrufen | Inventory |
| GET | `/api/analytics/movements` | Bewegungsstatistiken abrufen | Analytics |

### GET /api/dashboard/summary

Response (200 OK):

```json
{
  "totalProducts": 120,
  "lowStockProducts": 8,
  "totalStockUnits": 1450
}
```

### GET /api/analytics/movements

Response (200 OK):

```json
{
  "incomingUnits": 350,
  "outgoingUnits": 210,
  "period": "2026-10"
}
```

Die Kennzahlen sind Beispieldaten.

---

## 8. HTTP-Statuscodes

| Statuscode | Bedeutung |
|---|---|
| 200 OK | Anfrage erfolgreich |
| 201 Created | Neue Ressource erstellt |
| 204 No Content | Erfolgreich, ohne Antwortinhalt |
| 400 Bad Request | Ungültige Anfrage |
| 401 Unauthorized | Nicht authentifiziert |
| 403 Forbidden | Keine Berechtigung |
| 404 Not Found | Ressource nicht gefunden |
| 409 Conflict | Konflikt mit vorhandenen Daten |
| 500 Internal Server Error | Interner Serverfehler |

---

## 9. Benutzerrollen und Berechtigungen

| Funktion | Lagerverwalter | Lagerassistent |
|---|---|---|
| Anmelden und abmelden | Ja | Ja |
| Produkte anzeigen | Ja | Ja |
| Produkte suchen | Ja | Ja |
| Produkte anlegen | Ja | Nein |
| Produkte bearbeiten | Ja | Nein |
| Produkte löschen | Ja | Nein |
| Lagerbestand anzeigen | Ja | Ja |
| Wareneingang erfassen | Ja | Ja |
| Warenausgang erfassen | Ja | Ja |
| Lagerhistorie anzeigen | Ja | Ja |
| Nachbestellung auslösen | Ja | Nein |

Die Berechtigungen müssen serverseitig geprüft werden.

---

## 10. API-Architektur

```mermaid
flowchart TB
    U["Benutzer"]
    F["Angular Frontend"]

    subgraph Backend["Node.js / TypeScript"]
        I["Inventory Backend"]
        A["Analytics Backend"]
    end

    P[("PostgreSQL")]
    M[("MongoDB")]

    U --> F
    F -->|"REST API"| I
    F -->|"REST API"| A

    I --> P
    A --> M
    I -.->|"Events / optionale Integration"| A
```

## 11. Zusammenfassung

Die REST-API ermöglicht die Kommunikation zwischen
Frontend, Backend und Datenbanken.

Das Inventory Backend verwaltet die operativen Lagerdaten
in PostgreSQL.

Das Analytics Backend verarbeitet historische Ereignisse
und Analysedaten in MongoDB.

**Status:** Geplante API-Spezifikation.
Die Endpunkte und JSON-Formate werden während der
Implementierung konkretisiert und getestet.





