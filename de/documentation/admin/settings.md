---
title: Einstellungen
description:  Erklärung zu globalen/administrativen Einstellungen der Foodsoft (Menü: "Administration")
published: true
date: 2026-08-03T11:58:01.249Z
tags: 
editor: markdown
dateCreated: 2021-04-21T00:20:52.701Z
---

# BenutzerInnen, Bestell-, Arbeits- und Nachrichtengruppen

Siehe [Benutzerinnenverwaltung](/de/documentation/admin/users).

# E-Mail Probleme

Wenn Emails an Mitglieder oder Lierantinnen nicht zugestellt werden können, legt die Foodsoft hier einen Eintrag an. 

# Finanzen


## Kontotransaktionsklassen und -typen

> Hier fehlt noch ein Text.
> {.is-danger}

Siehe auch  [Konten](/de/documentation/admin/finances/accounts).


## Bankkonten und Gateways

> Hier fehlt noch ein Text.
> {.is-danger}

Siehe auch [Bankkonto](/de/documentation/admin/finances/bank-accounts).


# Links

Links im Foodsoft-Menü "Links" verwalten.

![links-menue.png](/uploads-de/admin_settings_links-menue.png)

## Beispiel
![admin_settings_links-example.png](/uploads-de/admin_settings_links-example.png)

# Einstellungen

> Hier fehlt noch eine detaillierte Beschreibung der einzelnen Einstellungen.
{.is-danger}

## Foodcoop

- Name
- Straße
- Postleitzahl
- Stadt
- Land
- E-Mail
- Telefon
- Webseite


## Finanzen

- Foodcoop Marge
- Mehrwertsteuer

- Minimaler Kontostand: minimal erforderliches verfügbares Guthaben(?), um bestellen zu können; leer = Null
- Mitglieder manuell abrechnen
- IBAN verwenden
- Finanzlinks & Foodcoop-Transaktionen verwenden
- Selbstbedienung verwenden: Mitglieder können abgeholte Mengen selbst korrigieren und Buchungen anlegen, siehe [Selbstbedienung](/de/documentation/usage/order#selbstbedienung)
- Bestellschema
- Kistenauffüllen 
- Bestellschluss
- Kistenauffüllphase


## Aufgaben

- Wiederkehrende Aufgaben
- Apfelpunkte verwenden

## Nachrichten

- E-Mails versenden
- Absenderadresse
- Antwortadresse
- Nachrichten
- Mailingliste
- Mailingliste anmelden


## Layout

- Fußzeile Webseite - hier können auch [Javascripts eingefügt werden, die Seiteninhalte anpassen](/de/documentation/admin/setting-javascripts). 
- Angepasstes CSS
- PDF-Dokumente
  - Schriftgrösse
  - Seitenformat
  - Seitenwechsel
  - Jede Bestellgruppe auf eine eigene Seite bringen
  - Jeden Artikel auf eine eigene Seite bringen
 

## Sprache

- Standardsprache
- Browsersprache ignorieren
- Zeitzone
- Währung
  - Leerzeichen hinzufügen 

## Sicherheit

- Zugriff auf: jedes Mitglied der Foodcoop hat automatisch Zugriff auf folgende Bereiche. Siehe Berechtigungen

## Sonstiges

- Umfragen aktivieren
- Wiki verwenden
- Benutzernamen verwenden
- Profildaten standardmäßig für andere sichtbar: Bei neuen Benutzerinnen sind Telefon, E-Mail und Name für andere Mitglieder von Anfang an sichtbar. Jede Benutzerin kann das in ihrem [Profil](/de/documentation/usage/profile-ordergroup#privatsphäre) ändern. Vorsicht: Das gilt auch für bestehende Benutzerinnen, die ihre Profileinstellungen noch nie gespeichert haben.
- Tolerance is costly (noch nicht ins Deutsche übersetzt): Die Toleranz wird beim Bestellen in den Gesamtpreis der Mitglieder eingerechnet.
- Verteilungs-Strategie
- Einladungen deaktivieren
- URL Dokumentation
- Code für Websiteanalysetool
- Dokumente verwenden
  - Erlaubte Endungen
- Drucker verwenden (nur wenn das Plugin *Printer* installiert ist)

## Liste

Alle Einstellungen gemeinsam in einer Liste dargestellt


## Apps

Hier werden externe Anwendungen eingetragen, die über die [API](/de/documentation/development/first-steps#api) auf die Foodsoft zugreifen dürfen.

## Einstellungen am Server

Einige Einstellungen gibt es nur in der Datei `config/app_config.yml` am Server. Sie können von der Person geändert werden, die eure Foodsoft installiert hat:

- `display_demo_warning`: zeigt neben dem Logo den Hinweis *Demo-Modus!* an
- `shared_supplier_article_sync_limit`: wie viele Artikel höchstens [synchronisiert](/de/documentation/admin/suppliers#artikel-teilen-und-synchronisieren) werden (Standard: 200)
- `attachment_retention_days`: löscht hochgeladene Dateien automatisch nach dieser Anzahl von Tagen

> `attachment_retention_days` löscht **alle** Anhänge, also auch die von Rechnungen, Benutzerinnen und Dokumenten. Setze den Wert nicht, wenn ihr Rechnungen in der Foodsoft aufbewahrt. Ohne Eintrag wird nichts gelöscht.
{.is-danger}


# Login- und Startseite

## Adaptierung der Foodsoft-Loginseite

Die Login-Seite der Foodsoft kann individuell an deine Foodsoft angepast werden, indem du eine Wiki-Seite mit dem Titel **Public\_frontpage** erstellst. Der Inhalt dieser Wiki-Seite könnte z.B. sein:


```
=== Foodcoop XY ===

Bitte melde dich mit deinen Zugangsdaten an, um Zugang 
zu unserer Foodsoft zu erhalten. 

Der Zugang ist nur für Mitglieder der Foodcoop XY möglich. 

Wenn du noch kein Mitglied bist, kannst du über 
...(Weblink)... Probemitglied werden  und damit einen Zugang bekommen.
```
## Adaptierung des Dashboards (Startseite)

Erstelle eine Wiki-Seite mit dem Titel **Dashboard**, die als erster Block am Dashboard angezeigt wird. 

Damit diese Wiki-Seite leichter aufgefunden und bearbeitet werden kann, kannst du am Ende der Seite z.B. folgenden Text einfügen (bitte Link entsprechend deiner Foodcoop anpasssen): 

```
<p style="font-size:8px">
''Text veränderbar über die Wiki-Seite 
[https://app.foodcoops.at/...(foodcoop name).../wiki/Dashboard Dashboard]''
</p>

