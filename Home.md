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

## 1. Benutzer anmelden

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Auth Backend
    participant DB as PostgreSQL

    U->>F: Zugangsdaten eingeben
    F->>B: POST /api/login
    B->>DB: Benutzer suchen
    DB-->>B: Benutzerdaten
    B->>B: Passwort prüfen

    alt Anmeldung erfolgreich
        B-->>F: 200 OK
        F-->>U: Dashboard anzeigen
    else Anmeldung fehlgeschlagen
        B-->>F: 401 Unauthorized
        F-->>U: Fehlermeldung
    end
```

## 2. Benutzer abmelden

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Auth Backend

    U->>F: Abmelden klicken
    F->>B: POST /api/logout
    B->>B: Sitzung beenden
    B-->>F: 204 No Content
    F-->>U: Loginseite anzeigen
```

## 3. Produkt anlegen

```mermaid
sequenceDiagram
    autonumber
    actor V as Lagerverwalter
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    V->>F: Produktdaten eingeben
    F->>B: POST /api/products
    B->>B: Berechtigung und Daten prüfen

    alt Eingaben ungültig
        B-->>F: 400 Bad Request
        F-->>V: Fehler anzeigen
    else Keine Berechtigung
        B-->>F: 403 Forbidden
        F-->>V: Zugriff verweigert
    else Eingaben gültig
        B->>DB: Produkt speichern
        alt Artikelnummer existiert
            DB-->>B: Konflikt
            B-->>F: 409 Conflict
            F-->>V: Artikelnummer vergeben
        else Speicherung erfolgreich
            DB-->>B: Neues Produkt
            B-->>F: 201 Created
            F-->>V: Erfolgsmeldung
        end
    end
```

## 4. Produkt bearbeiten

```mermaid
sequenceDiagram
    autonumber
    actor V as Lagerverwalter
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    V->>F: Produkt auswählen
    F->>B: GET /api/products/:id
    B->>DB: Produkt abrufen
    DB-->>B: Produktdaten
    B-->>F: 200 OK
    F-->>V: Formular anzeigen

    V->>F: Daten bearbeiten
    F->>B: PUT /api/products/:id
    B->>B: Berechtigung und Daten prüfen

    alt Prüfung fehlgeschlagen
        B-->>F: Fehlerstatus
        F-->>V: Fehlermeldung
    else Prüfung erfolgreich
        B->>DB: Produkt aktualisieren
        DB-->>B: Ergebnis
        B-->>F: 200 OK
        F-->>V: Änderungen anzeigen
    end
```

## 5. Produkt löschen

```mermaid
sequenceDiagram
    autonumber
    actor V as Lagerverwalter
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    V->>F: Produkt löschen
    F-->>V: Bestätigung anfordern
    V->>F: Löschen bestätigen
    F->>B: DELETE /api/products/:id
    B->>B: Berechtigung prüfen
    B->>DB: Löschbarkeit prüfen

    alt Löschen nicht erlaubt
        B-->>F: 403 oder 409
        F-->>V: Fehlermeldung
    else Löschen erlaubt
        B->>DB: Produkt löschen
        DB-->>B: Bestätigung
        B-->>F: 204 No Content
        F-->>V: Produkt entfernt
    end
```

## 6. Produkte suchen

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    U->>F: Suchbegriff eingeben
    F->>B: GET /api/products?search=...
    B->>DB: Produkte suchen
    DB-->>B: Suchergebnisse
    B-->>F: 200 OK

    alt Produkte gefunden
        F-->>U: Treffer anzeigen
    else Keine Treffer
        F-->>U: Keine Produkte gefunden
    end
```

## 7. Lagerbestand anzeigen

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    U->>F: Lagerbestand öffnen
    F->>B: GET /api/stock
    B->>DB: Lagerbestände abrufen
    DB-->>B: Bestandsdaten
    B-->>F: 200 OK + JSON

    loop Für jedes Produkt
        F->>F: Mindestbestand vergleichen
        alt Bestand niedrig
            F->>F: Rot markieren
        end
    end

    F-->>U: Lagerübersicht anzeigen
```

## 8. Wareneingang erfassen

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL
    participant Q as Event Broker
    participant A as Analytics Backend
    participant M as MongoDB

    U->>F: Produkt und Menge eingeben
    F->>B: POST /api/stock/in
    B->>B: Berechtigung und Menge prüfen

    alt Eingabe ungültig
        B-->>F: 400 Bad Request
        F-->>U: Fehler anzeigen
    else Eingabe gültig
        B->>DB: Transaktion starten
        B->>DB: Bestand erhöhen
        B->>DB: Bewegung speichern
        B->>DB: Transaktion abschließen
        DB-->>B: Erfolg
        B-->>F: 200 OK
        F-->>U: Erfolgsmeldung

        B->>Q: STOCK_IN Event
        Q->>A: Event zustellen
        A->>M: Ereignis speichern
    end
```

## 9. Warenausgang erfassen

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL
    participant Q as Event Broker
    participant A as Analytics Backend
    participant M as MongoDB

    U->>F: Produkt und Menge eingeben
    F->>B: POST /api/stock/out
    B->>B: Berechtigung und Menge prüfen

    alt Menge ungültig
        B-->>F: 400 Bad Request
        F-->>U: Fehler anzeigen
    else Menge gültig
        B->>DB: Bestand atomar prüfen und reduzieren

        alt Bestand nicht ausreichend
            DB-->>B: Vorgang abgelehnt
            B-->>F: 409 Conflict
            F-->>U: Nicht genügend Bestand
        else Bestand ausreichend
            B->>DB: Lagerbewegung speichern
            DB-->>B: Transaktion erfolgreich
            B-->>F: 200 OK
            F-->>U: Erfolgsmeldung

            B->>Q: STOCK_OUT Event
            Q->>A: Event zustellen
            A->>M: Ereignis speichern
        end
    end
```

## 10. Lagerhistorie anzeigen

```mermaid
sequenceDiagram
    autonumber
    actor U as Benutzer
    participant F as Angular
    participant B as Analytics Backend
    participant M as MongoDB

    U->>F: Historie öffnen
    F->>B: GET /api/movements
    B->>B: Berechtigung prüfen
    B->>M: Ereignisse abrufen
    M-->>B: Bewegungsdaten
    B-->>F: 200 OK + JSON

    alt Daten vorhanden
        F-->>U: Historie anzeigen
    else Keine Daten
        F-->>U: Keine Bewegungen vorhanden
    end
```

## 11. Nachbestellung auslösen

```mermaid
sequenceDiagram
    autonumber
    actor V as Lagerverwalter
    participant F as Angular
    participant B as Inventory Backend
    participant DB as PostgreSQL

    V->>F: Nachbestellen klicken
    F->>B: POST /api/reorders
    B->>B: Berechtigung prüfen

    alt Keine Berechtigung
        B-->>F: 403 Forbidden
        F-->>V: Zugriff verweigert
    else Berechtigt
        B->>DB: Produkt prüfen

        alt Produkt nicht gefunden
            DB-->>B: Kein Produkt
            B-->>F: 404 Not Found
            F-->>V: Fehler anzeigen
        else Produkt vorhanden
            B->>DB: Nachbestellung speichern
            DB-->>B: Bestellnummer
            B-->>F: 201 Created
            F-->>V: Bestellung bestätigt
        end
    end
```

