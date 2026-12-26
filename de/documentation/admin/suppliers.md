---
title: Lieferantinnen und Artikel
description: Verwaltung von Lieferantinnen, Artikeln, Einheiten und Kategorien (Foodsoft-Menü "Artikel")
published: true
date: 2026-04-12T00:23:13.540Z
tags: 
editor: markdown
dateCreated: 2021-04-20T21:50:56.992Z
---

In der Foodsoft werden ProduzentInnen und LieferantInnen generell als „Lieferantin“ oder „Lieferanten“ bezeichnet, und Produkte als "Artikel". Übergreifend über Lieferantinnen können Artikeln Kategorien (z.B. Gemüse, Saft, Obst, ...) zugeordnet werden.

# Lieferanten

"Lieferanten" können Produzierende, aber auch z.B. Handelnde oder Großhandelnde sein. 


## Anlegen

Artikel \> Lieferanten/Artikel \> Neue Lieferantin anlegen

Weitere Infos siehe "Bearbeiten".

> Da eine Lieferantin nur mit Schwierigkeiten wieder gelöscht werden kann (siehe unten), bitte nur Lieferantinnen anlegen, wenn das auch wirklich benötigt wird. Zum Herumprobieren am Besten eine [Foodsoft Demoversion](/de/documentation/admin/foodsoft-demo) verwenden.
{.is-warning}

![lieferantin-neu.png](/uploads-de/admin_suppliers_lieferantin-neu.png)


## Bearbeiten

Artikel \> Lieferanten/Artikel \> Name anklicken

### Name

> Empfehlung: unabhängig von der offiziellen Bezeichnung den Eigennamen an erste Stelle stellen, also z.B. "Adam Biohof" statt "Biohof Adam". Das erleichtert es später, Lieferantinnen in alphabetisch sortierten Listen schneller zu finden.
{.is-info}

### Adresse

Postadresse der Lieferantin: Straße, Hausnummer, Postleitzahl, Ort.

### Telefon, Telefon 2 und Fax

Telefonnummer(n) der Lieferantin und - falls vorhanden -  [Fax](https://de.wikipedia.org/wiki/Fax)-Nummer

### Website

Url (Link) zur Homepage der Lieferantin, beginnend mit `http://` oder  `https://`. Nur sichtbar mit entsprechender Berechtigung, daher nicht geeignet als allgemeine Info für Bestellerinnen.


### Kategorie (supplier category)

- **Konsum**: Lieferantinnen, deren Rechnungen von den Bestellguthaben der Mitglieder bezahlt werden, also z.B. Gemüsebäurin, Käserei, ...
- **Betriebskosten**: Lieferantin, deren Rechnungen vom Verein bzw. den Mitgliedsbeiträgen bezahlt werden, wie z.B. Lagerraummiete, Strom, …
- **Sonstiges**: Anschaffungen des Vereins wie Putzmittel, Ausstattung Lagerraum, …

Die Auswahl der Kategorie wirkt sich nur in der buchhalterischen Darstellung der Bilanz aus (Finanzen \> Übersicht \> Bericht erstellen).

### IBAN

Die Eingabe der IBAN des Bankkontos der Produzentin ist dann erforderlich, wenn das Foodcoop Bankkonto mit der Foodsoft verknüpft wird, und Rechnungen automatisch als bezahlt markiert werden sollen (siehe unten).

- Einmaliges Aktivieren des Feldes IBAN unter Administration \> Einstellungen \> Finanzen \> IBAN verwenden
- Lieferantin: Eingabe des IBAN ohne Leerzeichen erforderlich
- Eine Prüfung der IBAN erfolgt nicht, das heißt es ist möglich, eine ungültige IBAN einzugeben. Empfehlung daher: IBAN prüfen z.B. über [*https://www.iban-bic-rechner.at/iban-validator.php*](https://www.iban-bic-rechner.at/iban-validator.php) (copy-paste)


### Mindestbestellmenge

Dieses Feld kann auf zwei Arten benutzt werden:
- als Text, der beim Bestellen angezeigt wird
- als Zahl für einen Geldbetrag, der einen Mindestbestellwert darstellt.  Bei Bestellung wird dann dieser Wert und der aktuelle Bestellwert von allen Bestellgruppen angezeigt. Bei Anlegen der Bestellung kann die Option “... nur wenn Mindestbestellwert erreicht ist” ausgewählt werden.

> Bei der Angabe einer Zahl kann zusätzlich hinter der Zahl eine Währung bzw. ein Währungssymbol  angegeben werden, z.B. `40 €`. Für einen Kommazahl muss ein Punkt verwendet werden: `39.90`. Wird ein Beistrich als Dezimaltrenner verwendet, wird alles ab dem Beistrich ignoriert, also `39,90` => 39.
{.is-success}


> Eine Mindestmenge für einen einzelnen Artikel kannst du direkt [beim Artikel](#mindestbestellmenge-des-artikels) eingeben.
{.is-info}

### Synchronisierungsquelle und Synchronisierungsmethode

Damit übernimmst du die Artikel aus einer anderen Quelle, statt sie selbst einzugeben, siehe [Artikel teilen und synchronisieren](#artikel-teilen-und-synchronisieren).

### Bestellmethode und Bestell-URL

Legt fest, wie die Foodsoft Bestellungen an die Lieferantin schickt. Standard ist **E-Mail**. 

Ist das Plugin *B85* installiert, gibt es zusätzlich **FTP (BNN/B85)** für Großhändler, die dieses Bestellformat annehmen. Dann erscheint auch das Feld *Bestell-URL*, in das du die FTP-Adresse mit Zugangsdaten einträgst, z.B. `ftp://benutzer:passwort@example.org`.

> Für FTP (BNN/B85) braucht jeder bestellte Artikel eine Bestellnummer mit höchstens 13 Zeichen und eine Gebindegröße unter *Inhalt*. Gebindegröße und Bestellmenge müssen unter 10.000 liegen. Die Bestellmethode lässt sich nur ändern, solange bei der Lieferantin keine Bestellung läuft.
{.is-warning}



## Lieferantin löschen

> Die Funktion „Löschen“ sollte mit besonderer Vorsicht verwendet werden! Besser Lieferantinnen umbenennen, statt neue zu erstellen und alte zu löschen.
{.is-warning}

Da mit einer Lieferantin Bestellungen und Rechnungen verknüpft sein können, wird eine Lieferantin nicht wirklich gelöscht. Sie bleibt in der Datenbank erhalten und verschwindet lediglich aus den Lieferanten Listen, mit Ausnahme der Liste unter Finanzen \> Rechnung erstellen, wo die Lieferantin mit einem † markiert sichtbar bleibt. Die Lieferantin kann nicht mehr bearbeitet werden, es ist auch nicht möglich, eine neue Lieferantin mit dem selben Namen oder der selben IBAN zu erstellen. 

> Ihr könnt Lieferantinnen, bei denen ihr momentan nicht (mehr) bestellt, z.B. mit "ZZ" am Anfang umbenennen, sodass sie in den Auswahllisten ganz am Ende stehen und es klar ist, dass sie ruhend gestellt sind. So stören sie in der Liste nicht so, und bleiben trotzdem bearbeitbar/reaktivierbar.
{.is-info}

> [*https://github.com/foodcoops/foodsoft/issues/832*](https://github.com/foodcoops/foodsoft/issues/832)
{.is-danger}



# Artikel

## Artikelfelder (Stammdaten)

Jeder Artikel in der Foodsoft, hat folgende Variablen/Felder, notwendige sind mit * vermerkt:

* ***Artikel ist verfügbar?** (Ja/Nein)
* ***Name** (Text, frei wählbar)
* ***Bestellbar von Lieferantin in** (Einheit aus der Liste oder eigener Text)
* **Inhalt** (Zahl und Einheit, auch mehrstufig)
* **Mindestbestellmenge** (Zahl)
* ***Wird abgerechnet nach** (Einheit)
* ***Für Mitglieder bestellbar in** (Zahl und Einheit)
* ***Nettopreis** (Zahl) pro Preiseinheit und **MwSt** (Prozent) 
* ***Pfand** (Zahl) pro Liefereinheit
* **Endpreis** (wird berechnet)
* **Notiz** (Text, frei wählbar)
* ***Kategorie** (Name erstellter Kategorie)
* **Herkunft** (Text)
* **Produzent** (Text)
* **Bestellnummer** (Text)

Details zu den Feldern, Hinweise zur Verwendung und derzeitige technische Einschränkungen, werden in den folgenden Kapiteln erläutert.

### Artikel ist verfügbar?

Falls Artikel nicht verfügbar ist, z.B. weil außerhalb der Saison, Häckchen entfernen. Artikel erscheint dann grau in der Artikelliste und wird in Bestellungen nicht aufgenommen.


### Name

Der Name des Artikels muss aus 4 bis 60 Zeichen bestehen.

> Es dürfen bei einer Lieferantin **nicht zwei Artikel mit dem selben Namen** vorkommen. Wenn es z.B. den selben Artikel in unterschiedlichen Größen gibt, muss der Name indivuell verschieden sein, beispielsweise „Roggen klein“ für 1 kg, Roggen groß“ für 5 kg. Ausnahme: Werden alle Artikel der Lieferantin [synchronisiert](#artikel-teilen-und-synchronisieren), sind gleiche Namen bei unterschiedlichen Einheiten erlaubt.
{.is-warning}


### Einheiten: Überblick

Bei jedem Artikel legst du getrennt fest, 
- in welcher Einheit die Foodcoop **bei der Lieferantin** bestellt, 
- was darin **enthalten** ist, 
- in welchen Schritten die **Mitglieder** bestellen, 
- und nach welcher Einheit **abgerechnet** wird. 

Die Foodsoft rechnet zwischen diesen Einheiten um. Felder, bei denen es nichts auszuwählen gibt, blendet sie aus.

| Beispiel | Bestellbar von Lieferantin in | Inhalt | Wird abgerechnet nach | Für Mitglieder bestellbar in | Nettopreis pro |
|---|---|---|---|---|---|
| Äpfel, lose | Kilogramm | -- | Kilogramm | 0,5 × Kilogramm | Kilogramm |
| Nudeln, 500-g-Packung | Packung | 500 Gramm | Packung | 1 × Packung | Packung |
| Joghurt, Kiste mit 6 Gläsern | Kiste | 6 Glas | Glas | 1 × Glas | Glas |
| Saft, Karton mit 6 Flaschen zu 1 Liter | Karton | 6 Flasche, je 1 Liter | Flasche | 1 × Flasche | Flasche |
| Krautkopf, ca. 2 kg, Preis nach Gewicht | Stück | 2 Kilogramm | Kilogramm | 1 × Stück | Kilogramm |

> Nicht alle Einheiten sind von Anfang an auswählbar. *Karton* zum Beispiel musst du zuerst unter [Artikeleinheiten](#artikeleinheiten) hinzufügen.
{.is-info}

> Die Bildschirmfotos der Artikelfelder in Foodsoft 5 müssen hier noch ergänzt werden.
{.is-danger}

### Bestellbar von Lieferantin in (Liefereinheit)

Die Einheit, in der die Foodcoop bei der Lieferantin bestellt, z.B. Kiste, Karton, Stück oder Kilogramm. Welche Einheiten zur Auswahl stehen, legst du unter [Artikel > Artikeleinheiten](#artikeleinheiten) fest.

Mit *Benutzerdefiniert* kannst du stattdessen einen eigenen Text mit 1 bis 15 Zeichen eingeben. 

> Verwende wenn möglich eine Einheit aus der Liste. Nur damit kann die Foodsoft umrechnen, z.B. von Gramm in Kilogramm. Erkennt sie in deinem Text eine bekannte Einheit oder eine Zahl, zeigt sie ein Warnsymbol an.
{.is-info}

### Inhalt (Gebindegröße)

Mit *Inhalt hinzufügen* gibst du an, was in einer Liefereinheit enthalten ist, z.B. `6` `Glas` bei einer Kiste. Das entspricht der bisherigen Gebindegröße.

Du kannst mehrere Zeilen anlegen. Jede bezieht sich auf die Einheit der Zeile darüber: ein Karton enthält 6 Flaschen, eine Flasche enthält 1 Liter.

Kann alles einzeln bestellt werden, brauchst du keinen Inhalt anzugeben. Bei Packungen ist er trotzdem nützlich, weil die Mitglieder dann beim Bestellen die Menge sehen, z.B. „Packung (500 g)“.

Was passiert, wenn die Bestellungen der Mitglieder kein volles Gebinde ergeben, ist unter [Gebindegrößen und Toleranz](/de/documentation/usage/order#gebindegrößen-und-toleranz) beschrieben.

> Ist die Liefereinheit eine Gewichts- oder Volumeneinheit wie Kilogramm oder Liter, gibt es kein Gebinde: Die Foodsoft bestellt genau die Summe, die die Mitglieder bestellt haben, z.B. 7,5 kg. 
{.is-info}

### Mindestbestellmenge des Artikels

Optional. Wird diese Menge von allen Bestellgruppen gemeinsam (inklusive Toleranz) nicht erreicht, wird der Artikel nicht bestellt. Bei Stückeinheiten sind nur ganze Zahlen möglich.

> Laut Eingabemaske bezieht sich die Zahl auf die Liefereinheit. Beim Bestellen wird sie in Foodsoft 5.0.0-rc1 aber mit der Menge in der *Einheit für Mitglieder* verglichen. Sind die beiden Einheiten verschieden (z.B. Kiste und Glas), prüfe das Ergebnis mit einer Testbestellung.
{.is-warning}

### Wird abgerechnet nach

Die Einheit, in der ihr die Lieferung kontrolliert und abrechnet. Sie wird beim [In-Empfang-Nehmen](/de/documentation/admin/orders#bestellungen-in-empfang-nehmen) und beim Abrechnen verwendet. Das Feld erscheint nur, wenn mehrere Einheiten möglich sind.

Das ist vor allem für Artikel mit schwankendem Gewicht praktisch: Krautköpfe werden pro Stück bestellt, aber nach Kilogramm abgerechnet.

### Für Mitglieder bestellbar in

Menge und Einheit, in der Mitglieder bestellen können. Die Menge ist die Schrittweite: `0,5` × `Kilogramm` bedeutet, dass 0,5 kg, 1 kg, 1,5 kg usw. bestellt werden können.

### Notiz

Wird beim Bestellen in den Artikeldetails angezeigt, die am unteren Bildschirmrand erscheinen (maximal 255 Zeichen).

### Kategorie

Hier kannst du eine der angelegten Artikel-Kategorien (siehe eigener Abschnitt unten) auswählen. Falls keine geeignete Kategore verfügbar ist, wähle irgendeine aus, speichere den Artikel, erstelle die Kategorie, bearbeite den Artikel und wähle die neu erstellte Kategorie aus.

### Nettopreis und Mehrwertsteuer

Neben dem Nettopreis wählst du aus, **worauf er sich bezieht**, z.B. pro Glas, pro Kiste oder pro Kilogramm. So kannst du den Preis genau so übernehmen, wie er in der Preisliste steht. Die Foodsoft rechnet ihn auf die anderen Einheiten um.

Grundsätzlich gibt es zwei Möglichkeiten, Preise einzugeben:
1. als Bruttopreis: Nettopreis = Preis inkl. Mehrwertsteuer in Kombination mit 0 % Mehrwertsteuer 
2. als Nettopreis: Nettopreis = Preis exkl. Mehrwertsteuer in Kombination mit Mehrwertsteuersatz > 0 

Welche der beiden Varianten du auswählst, bleibt dir überlassen. Am einfachsten ist es, wenn du dich an der Preisliste der Lieferantin orientierst: 
- sind dort Nettopreise angegeben, übernimmst du diese und gibst den Mehrwersteuer Prozentsatz ein; die Foodsoft berechnet automatisch den Bruttopreis und zeigt das Ergebnis auch gleich unter "Endpreis" an. 
- sind dort Bruttopreise angegeben, übernimmst du diese und gibst für  Mehrwersteuer 0 ein. Der "Endpreis" ist gleich der Nettopreis. 

> Siehe auch grundlegende Infos zur [Mehrwertsteuer](/de/documentation/admin/finances/value-added-tax).
{.is-info}

> Für die FoodCoop Mitglieder wird beim Bestellen in der Foodsoft der Bruttpreis angezeigt. Auf den Bestelllisten für die Lieferantinnen scheinen hingegeen die Nettopreise auf. 
{.is-warning}

> Der Mehrwertsteuersatz kann auch dazu "missbraucht" werden, einen prozentuellen Aufschlag oder Rabatt auf den Nettopreis zu erreichen, also zum Beispiel bewirkt `-50` % Mehrwertsteuer bei einem Nettopreis von 3,00 € einen Bruttopreis von 1,50 €. Auf den Bestelllisten für die Lieferantinnen scheint hingegen der Nettopreis von 3,00 € auf!
{.is-info}


> Der Standardwert für den Mehrwertsteuersatz, der beim Anlegen von neuen Artikeln im Feld erscheint, kann in den Einstellungen verändert werden.
{.is-info}



### Pfand

> Das Pfand gilt immer **pro Liefereinheit**, auch wenn sich der Nettopreis auf eine andere Einheit bezieht. Bei einer Kiste mit 6 Flaschen zu je 0,50 € Pfand gibst du also `3.00` ein.
{.is-warning}

[Pfand](/de/documentation/admin/finances/deposits) wird im Bestellpreis inkludiert, und ist für Bestellerinnen nicht separat einsehbar. Daher ist es empfehlenswert, es bei der Artikelbezeichnung dazuzuschreiben, z.B.: **Joghurt im Glas (inkl. 50 ct Pfand)**. 

> Mehr dazu, wie Pfand ein einer Foodcoop gehandhabt werde kann unter [Pfand](/de/documentation/admin/finances/deposits).
{.is-info}


> Bei den Bestelllisten, die von der Foodsoft erstellt werden, um sie an die ProduzentInnen zu senden, ist das Pfand in den angegebenen Preisen nicht inkludiert. Manche ProduzentInnen stellen keine eigenen Rechnungen, sondern verwenden diese Bestelllisten als Rechnung. Wenn die ProduzentInnen das Pfand des zurückgegegeben Leerguts gut schrieben, muss das Pfand in den Bestelllisten inkludiert werden, indem das Pfand im Nettopreis der Artikel einberechnet und das Pfand auf 0 gesetzt wird. 
{.is-warning}

> Ein Entwurf, wie die Anzeige des Pfands auch in der Bestellansicht realisiert werden könnte, ist hier zu finden: https://github.com/foodcoops/foodsoft/pull/1076
{.is-danger}





### Endpreis

Der Endpreis wird aus den anderen Feldern berechnet und **pro Liefereinheit** angezeigt, z.B. pro Kiste. Beim Bestellen sehen die Mitglieder den Preis umgerechnet auf ihre Einheit, z.B. pro Glas. Dieser Preis wird beim Abrechnen den Foodsoft-Konten abgebucht.

**Endpreis = (Nettopreis pro Liefereinheit + Pfand) \* (100% + MwSt) \* (100% + Foodcoop Marge)** 

Die *Foodcoop Marge* wird in den [Einstellungen](/de/documentation/admin/settings#finanzen-1) festgelegt und ist nur relevant, wenn ihr dort einen Wert eingetragen habt.

> Wenn ein Nettopreis und eine Mwst \> 0 eingegeben wird, muss also auch das Pfand als Nettopreis eingegeben werden, weil es auch mit der Mwst beaufschlagt wird. Falls nur der Bruttopfandwert bekannt ist, kann der Nettowert berechnet werden über 
> 
> Nettopfand = Bruttopfand / (100% + Mwst)
> {.is-warning}



### Herkunft

Herkunft des Artikels, je regionaler die Angabe, desto mehr Information über die Regionalität des Artikels. 

### Produzent

Falls Lieferantin Produkte unterschiedlicher Produzentinnen anbietet, sonst leer lassen.

### Bestellnummer

Kann von Lieferantin übernommen, selbst gewählt oder auch leer gelassen werden. Es ist ein Textfeld, sodass nicht nur Ziffern, sondern auch Groß- und Kleinbuchstaben und andere Zeichen wie zum Beispiel `-` oder ` ` (Leerzeichen) verwendet werden können.

> Tipp: wenn Bestellnummern selbst gewählt werden, ist es gut, mit der Nummerierung nicht bei 1, sondern z.B. bei 1000 anzufangen, um  in den Bestelllisten, die an die Lieferantin gehen, Verwechslungen mit der Stückzahl zu reduzieren. Alternativ kann auch eine eindeutige Abkürzung gewählt werden wie zum Beispiel `Zg` für Zwiebel gelb und `Zr` für Zwiebel rot.
{.is-info}

> Bestellnummern sind wichtig, damit die Foodsoft beim [Importieren](#artikel-importieren) und [Synchronisieren](#artikel-teilen-und-synchronisieren) bestehende Artikel wiedererkennt. Beim Synchronisieren werden Artikel ohne Bestellnummer ignoriert.
{.is-warning}



## Artikel anlegen

1. Lieferantin auswählen unter "Artikel > Lieferanten/Artikel"
1. auf Name der Lieferantin und dann auf Artikel oder 
1. in der entsprechenden Zeile direkt auf "Artikel" 
1. "Neuer Artikel" anklicken
1. Weitere Infos siehe "Artikel bearbeiten"

> Bildschirmfoto für Foodsoft 5 fehlt noch.
{.is-danger}

Eventuell musst du nach unten scrollen, um die unteren Eingabefelder sichtbar zu machen.

> Wenn du ins Dunkle außerhalb des Eingabefeldes klickst, bewirkt es das gleiche wie wenn du auf "Schließen" drückst, und alle Änderungen sind verloren.
{.is-warning}

> Falls dein Display bzw. dein Browserfenster nicht recht hoch ist, kann es sein dass du die Schaltflächen "Schließen" und "Artikel erstellen" nicht sehen kannst. Abhilfe: das Browser Fenster so groß wie möglich machen (Doppelklick auf Titelleiste), falls das nicht reicht, Browser auf Vollbildansicht stellen mit F11. 
{.is-info}



## Artikel bearbeiten

1. Lieferantin auswählen unter "Artikel > Lieferanten/Artikel"
1. auf Name der Lieferantin und dann auf Artikel oder 
1. in der entsprechenden Zeile direkt auf "Artikel" 
1. In der Zeile des Artikels "Bearbeiten" anklicken

Mit **Alle bearbeiten** oberhalb der Artikelliste kannst du alle Artikel der Lieferantin in einer Tabelle bearbeiten. Mit **Kopieren** legst du einen ähnlichen Artikel an.

> Bildschirmfoto für Foodsoft 5 fehlt noch.
{.is-danger}


## Artikel aktualisieren

Artikeldetails wie Preis, Bezeichnung, Menge können sich im Lauf der Zeit ändern. Hier wird beschrieben, wie diese Anpassungen durchgeführt werden können, und wie sich diese Änderungen auf bereits abgeschlossene oder laufende, noch offene Bestellungen auswirken.

Die Foodsoft speichert von jedem Artikel **Versionen**. Bearbeitest du einen Artikel, gilt für *alle* Felder (Name, Einheiten, Preis, Notiz usw.):

| Bestellung | Auswirkung der Änderung |
|---|---|
| beendet, in Empfang genommen oder abgerechnet | keine, die Bestellung behält die bisherigen Daten |
| laufend (offen) | wird sofort übernommen |
| zukünftig | wird übernommen |

> Bis Foodsoft 4 wurde nur der Preis getrennt gespeichert. Änderungen an Name oder Einheit haben damals auch alte Bestellungen verändert. Das ist mit Foodsoft 5 behoben.
{.is-success}

> Vorsicht beim Ändern von Einheiten, solange eine Bestellung läuft: Die bereits bestellten Zahlen bleiben gleich, beziehen sich dann aber auf die neue Einheit.
{.is-warning}

- **Manuelle Aktualisierung durch Bearbeiten** einzelner oder aller Artikel wie oben beschrieben. Soll sich ein Preis nur für eine bereits beendete Bestellung ändern, geht das [beim Abrechnen](/de/documentation/admin/orders#artikeleigenschaften-anpassen).

- **Bestehenden Artikel aus laufender Bestellung herausnehmen (nicht mehr verfügbar)**: *entweder*
     1. zuerst unter *Bestellungen > Bestellverwaltung > Bestellung ... bearbeiten* die laufende Bestellung bearbeiten, beim Artikel dort das Häkchen weg klicken und dann *Bestellung aktualisieren*. Falls der Artikel bereits bestellt wurde, erscheint ein Warnhinweis, *Warnung ignorieren* anwählen und erneut auf *Bestellung aktualisieren*; die Bestellungen der Bestellgruppen für diesen Artikel werden damit gelöscht! Dann erst unter *Artikel > Lieferanten/Artikel > Lieferantin > Artikel* den Artikel bearbeiten und als nicht nicht verfügbar markieren. Bei umgekehrter Reihenfolge der Schritte scheint der Artikel beim Bearbeiten der laufenden Bestellung nicht mehr auf und kann dadurch nicht entfernt werden, obwohl er in der Bestellansicht noch vorhanden ist. *Oder:*
     2. zuerst unter *Bestellungen > Bestellverwaltung > Bestellung ... Ansehen* die laufende Bestellung anschauen, ob und von wem der Artikel bereits bestellt wurde, falls die betroffenen Bestellgruppen informiert werden sollen. Dann unter *Artikel > Lieferanten/Artikel > Lieferantin > Artikel* den Artikel bearbeiten und als nicht nicht verfügbar markieren. Unter *Bestellungen > Bestellverwaltung > Bestellung ... bearbeiten* die laufende Bestellung bearbeiten und dann *Bestellung aktualisieren*. Falls der Artikel bereits bestellt wurde, erscheint ein Warnhinweis, *Warnung ignorieren* anwählen und erneut auf *Bestellung aktualisieren*; die Bestellungen der Bestellgruppen für diesen Artikel werden damit gelöscht!

- **Neuen Artikel in laufende Bestellung aufnehmen:** Unter *Artikel > Lieferanten/Artikel > Lieferantin > Artikel* den Artikel neu anlegen, dann unter *Bestellungen > Bestellverwaltung > Bestellung ... bearbeiten* die laufende Bestellung bearbeiten, beim neu hinzugefügten Artikel das Häkchen anklicken und schließlich *Bestellung aktualisieren*.


- Wenn sich ein Artikel für zukünftige Bestellungen ändern soll, eine **laufende Bestellung aber unverändert bleiben** muss, warte mit der Änderung bis zum Ende der Bestellung, oder lege eine **Kopie des Artikels** an. Original und Kopie müssen unterschiedliche Bezeichnungen haben, z.B. `Äpfel` und `Äpfel ab JJJJ-MM-DD`.

- Alternativ können Artikel auch durch **Hochladen einer aktualisierten Import-Liste** aktualisiert werden, siehe [Artikel importieren](#artikel-importieren), oder durch [Synchronisieren](#artikel-teilen-und-synchronisieren).

## Artikel importieren

*Artikel \> Lieferanten/Artikel \> Artikel \> Artikel hochladen*

> Der Spaltenaufbau hat sich mit Foodsoft 5 geändert. **Listen aus Foodsoft 4 können nicht mehr unverändert importiert werden.** Auch die Bedeutung der ersten Spalte ist neu, siehe unten.
{.is-warning}

Am einfachsten ist es, die vorhandenen Artikel mit *Artikel herunterladen* zu [exportieren](#artikel-exportieren), die Datei zu bearbeiten und wieder hochzuladen. Hat die Lieferantin noch keine Artikel, kopierst du die Kopfzeile aus der Mustertabelle auf der Seite *Artikel hochladen*.

### Dateiformat

- Excel (`.xls`, `.xlsx`), OpenOffice/LibreOffice (`.ods`) oder CSV (Trennzeichen `;`, Kodierung UTF-8)
- Nur das erste Tabellenblatt wird gelesen.
- Die erste Zeile ist die Kopfzeile und wird nicht importiert. Zeilen ohne Name werden übersprungen.
- Die Spalten müssen genau diese Reihenfolge haben:

| Nr. | Spalte | Inhalt |
|---|---|---|
| 1 | verf. | `Ja` = verfügbar. Alles andere, auch ein leeres Feld, bedeutet **nicht verfügbar** |
| 2 | Bestellnummer | siehe [Zuordnung](#zuordnung-zu-bestehenden-artikeln) |
| 3 | Name | |
| 4 | von Lieferantin bestellbar in (Einheit) | z.B. `Kiste` |
| 5 | Benutzerdefinierte Einheit | nur wenn Spalte 4 leer ist |
| 6 | Inhalt | z.B. `6 Flasche, 1 Liter` |
| 7 | Mindestbestellmenge | darf leer sein |
| 8 | abgerechnet nach (Einheit) | |
| 9 | für Mitglieder bestellbar in (Menge) | z.B. `1` oder `0.5` |
| 10 | für Mitglieder bestellbar in (Einheit) | |
| 11 | Nettopreis | bezogen auf Spalte 12 |
| 12 | pro (Preiseinheit) | |
| 13 | MwSt | leer = Standardwert aus den Einstellungen |
| 14 | Pfand | pro Liefereinheit (Spalte 4) |
| 15 | Notiz | |
| 16 | Kategorie | siehe [Beschreibung der Kategorie](#beschreibung) |
| 17 | Herkunft | |
| 18 | Produzent | |
| 19 | (Adresse der Foodsoft) | nur in exportierten Dateien, enthält die Foodsoft-ID |

- **Einheiten** müssen genau so geschrieben sein, wie sie in der Foodsoft heißen, also `Kilogramm` statt `kg` und `Flasche` statt `Flaschen`. Bei einer unbekannten Einheit bricht der Import mit einer Fehlermeldung ab.
- Es gelten die Namen in der **Sprache deines Profils**, auch für das `Ja` in der ersten Spalte.
- Beim **Inhalt** werden mehrere Stufen mit Beistrich und Leerzeichen getrennt. Dezimalzahlen brauchen hier einen Punkt: `1.5 Liter`.

> In CSV-Dateien muss der Preis mit **Dezimalpunkt** geschrieben sein (`4.35`). Bei `4,35` wird alles ab dem Beistrich abgeschnitten, der Preis ist dann 4,00 €. Stellt dein Tabellenprogramm auf Beistrich um, speichere als `.ods` oder `.xlsx`.
{.is-warning}

### Ablauf

1. Datei wie oben beschrieben vorbereiten 
2. *Artikel hochladen*, Datei auswählen und bei Bedarf Optionen anhaken:
   - **Nicht verfügbare Artikel löschen**: Artikel, bei denen in Spalte 1 nicht `Ja` steht, werden aus der Artikelliste gelöscht. Ohne diese Option werden sie als nicht verfügbar übernommen.
   - **Artikel löschen, die nicht in der hochgeladenen Datei sind**
   - **Einheitenmigration erneut freischalten**: nur nach dem [Umstieg von Foodsoft 4](/de/documentation/admin/foodsoft-5) relevant
3. *Datei hochladen*
4. Die Foodsoft zeigt, welche Artikel gelöscht, geändert oder neu angelegt werden. Bei geänderten Artikeln stehen die alten Werte in Grau darüber, Abweichungen sind gelb markiert. Hier kannst du noch korrigieren. Über das Zahnrad neben der Einheit erreichst du Inhalt, Abrechnungseinheit und Einheit für Mitglieder.
5. Mit der Schaltfläche am Ende der Seite übernehmen

> Der Text auf der Seite *Artikel hochladen* sagt in 5.0.0-rc1 noch, dass ein `x` in der ersten Spalte Artikel entfernt. Das stimmt nicht mehr.
{.is-info}

### Zuordnung zu bestehenden Artikeln

- Eine Datei, die aus **derselben Foodsoft** exportiert wurde, enthält in der letzten Spalte die Foodsoft-ID. Die Artikel werden damit eindeutig erkannt, auch ohne Bestellnummer und auch wenn sich die Bestellnummer ändert. Lass diese Spalte samt Überschrift unverändert.
- In allen anderen Dateien erfolgt die Zuordnung über die **Bestellnummer**. Ohne Bestellnummer können vorhandene Artikel ohne Nummer nicht richtig zugeordnet werden.

Vergibt die Lieferantin keine Artikelnummern, kannst du fortlaufende Nummern verwenden, am besten beginnend mit 1001, um in den Bestelllisten Verwechslungen mit der Stückzahl zu vermeiden.

## Artikel exportieren

Mit *Artikel herunterladen* werden alle Artikel der Lieferantin in eine [Textdatei im CSV Format](/de/documentation/admin/lists) gespeichert. Sie hat denselben Spaltenaufbau wie beim [Import](#dateiformat) und kann bearbeitet und wieder hochgeladen werden, auch bei einer anderen Lieferantin oder in der Foodsoft einer anderen Foodcoop.

## Artikel teilen und synchronisieren

Foodcoops können Artikellisten direkt miteinander teilen. Eine Foodcoop pflegt die Artikel einer Lieferantin, die anderen übernehmen sie. Das ersetzt die frühere externe Datenbank *sharedlists*.

### Artikel mit anderen teilen

1. *Artikel > Lieferanten/Artikel > Name der Lieferantin* 
2. **Teilen** anklicken. Es erscheint ein Link, den du durch Anklicken in die Zwischenablage kopierst.
3. Link an die anderen Foodcoops weitergeben

> Wer den Link kennt, kann alle Artikel dieser Lieferantin mit Preisen ohne Anmeldung abrufen. Mit *Nicht mehr teilen* wird der Link ungültig. Beim nächsten Teilen entsteht ein neuer Link, den du wieder verschicken musst.
{.is-warning}

> Achte darauf, dass alle geteilten Artikel eine Bestellnummer haben. Ohne Bestellnummer werden sie von den anderen Foodcoops nicht übernommen.
{.is-info}

### Artikel von anderen übernehmen

Lieferantin bearbeiten und folgende Felder ausfüllen:

- **Synchronisierungsquelle**: der erhaltene Link. Möglich sind auch `ftp://`-Adressen, unter denen Dateien im passenden JSON-Format liegen.
- **Synchronisierungsmethode**:
  - *Alle Artikel (neue sind verfügbar)*
  - *Alle Artikel (neue sind nicht verfügbar)*: du schaltest neue Artikel selbst frei
  - *Artikel zum Import auswählen*: du suchst einzelne Artikel aus, sinnvoll bei großen Sortimenten
- **Synchronisation automatisch ausführen (täglich)**: gleicht jede Nacht um 3 Uhr (Serverzeit) ab

Danach gibt es in der Artikelliste die Schaltfläche **Synchronisieren**. Die Foodsoft zeigt alle Änderungen vor dem Übernehmen an, wie beim [Import](#ablauf). Bei der Methode *Artikel zum Import auswählen* findest du über **Suchen/Importieren** neue Artikel. *Synchronisieren* aktualisiert dann nur jene, die du schon übernommen hast.

> - Bei der automatischen Synchronisation werden Änderungen **ohne Rückfrage** übernommen, auch in laufende Bestellungen.
> - In 5.0.0-rc1 legt die automatische Synchronisation auch bei der Methode *Artikel zum Import auswählen* alle Artikel der Quelle an (als nicht verfügbar). Verwende sie daher nur mit den Methoden *Alle Artikel*.
> - Artikel, die es in der Quelle nicht mehr gibt, werden bei euch nicht gelöscht.
> - Mit den Methoden *Alle Artikel* können manuell höchstens 200 Artikel synchronisiert werden. Die Grenze kann in der Konfiguration am Server geändert werden.
{.is-warning}

## Artikel löschen

> Saisonal bzw. vorübergehend nicht verfügbare Artikel sollten besser als nicht verfügbar gekennzeichnet statt gelöscht werden. Sie können dann jederzeit wieder verfügbar gemacht werden.
{.is-info}


> Artikel können nicht gelöscht werden, solange sie Teil einer offenen Bestellung sind.
{.is-warning}


Bei abgeschlossenen oder abgerechneten Bestellungen bleiben die Artikeldaten erhalten, auch wenn der entsprechende Artikel gelöscht wird.

### Alle Artikel einer Lieferantin löschen
Die Anzahl der angezeigten Artikel erhöhen, sodass alle angezeigt werden, am Ende der Liste „alle auswählen“, rechts daneben "Artikel löschen". 
> Es werden nur jene Artikel ausgewählt und gelöscht, die in der aktuellen Ansicht sichtbar sind.
{.is-warning}

# Artikeleinheiten

*Artikel > Artikeleinheiten* (Berechtigung *Artikeldatenbank* erforderlich)

Hier legst du fest, welche Einheiten beim Bearbeiten von Artikeln zur Auswahl stehen. Die gebräuchlichsten sind bereits vorhanden, z.B. Kilogramm, Gramm, Liter, Stück, Packung, Flasche, Glas, Kiste und Bund.

- **Einheit hinzufügen**: Namen oder Einheitenzeichen im Suchfeld eingeben und bei der gewünschten Einheit *Hinzufügen* anklicken. Ohne Suchbegriff werden nur die bereits hinzugefügten Einheiten angezeigt.
- **Nur empfohlene**: Ist das Häkchen gesetzt, werden nur Einheiten mit deutscher Übersetzung gefunden.
- **Einheit entfernen**: *Entfernen* anklicken. Artikel, die diese Einheit bereits verwenden, bleiben unverändert.

> Die Einheiten stammen aus einer internationalen Liste der Vereinten Nationen (UNECE). Eigene Einheiten kannst du hier nicht anlegen. Verwende dafür beim Artikel die Auswahl *Benutzerdefiniert*.
{.is-info}

# Kategorien

Kategorien ermöglichen es, Artikel zu gruppieren. In der Bestellansicht wird für jede Kategorie eine Überschrift angelegt und dann die Artikel dieser Kategorie. Kategorien sind global, das heißt jede Kategorie  ist für alle Lieferantinnen gleichermaßen gültig und auswählbar. 

In einer neu angelegten Foodsoft-Instanz gibt es zunächst nur die Kategorie "other". Sie kann z.B. in "sonstiges" umbenannt werden. Andere Kategorien müsst ihr für eure Foodcoop selbst erstellen.

## Beispiele


### Beispiel Gemüselieferantin

Kategorien
- Gemüse
- Säfte
- Öle
- Essig
- Eingemachtes
- Pflanzen
- Obst

Die Bestellliste sieht dann beispielsweise so aus (dargestellte Kategorien Eingemachtes, Essig und Gemüse):

![bestellung-kategorien.png](/uploads-de/admin_suppliers_bestellung-kategorien.png)

### Beispiel Weinlieferantin
- Rotwein
- Weißwein
- Sekt und Prosecco

Da aus den Namen der Weine oft nicht hervorgeht, ob es sich um einen Weiß- oder Rotwein handelt, ist es über die Kategorie klar zugeordnet: 

- **Rotwein**
   - Zweigelt
   - St. Laurent
- **Weißwein**
   - Gemischter Satz
   - Muskateller
- **Sekt und Prosecco**
   - Riesling
   - Zweigelt rosé

## Kategorien anzeigen

Artikel > Kategorien

## Neue Kategorie anlegen

Artikel > Kategorien > Neue Kategorie anlegen

### Name
Eine möglichst selbsterklärende und prägnante Bezeichnung für die Kategorie.

> Beim Bestellen werden die Artikel nach Kategorien gruppiert und darin alphabetisch sortiert angezeigt.
> 
> Die Kategorien werden ebenfalls alphabetisch sortiert angezeigt.
{.is-info}

> Tipp: Damit die Kategorien beim Bestellen nach einer bestimmten Reihenfolge angezeigt werden, z.B. sodass Frischwaren zuoberst stehen, vor den Kategorienamen einen Prefix setzen.
> 
> Beispiel:
> 
> (a) Fruchtgemüse
> 
> (a) Wurzelgemüse
> 
> (c) Eier
> 
> (m) Getreideprodukte
> 
> usw.
{.is-info}

### Beschreibung

Dieses optionale Feld kann entweder zur Beschreibung der Kategorie (wird nur in der Kategorien-Liste angezeigt, nicht beim Bestellen) oder als kommagetrennte Liste an Schlagwörtern für den [Import per CSV/Excelliste](/de/documentation/admin/suppliers#artikel-importieren) verwendet werden, um neue Artikel automatisiert bestimmten Kategorien zuzuordnen.

> Die Inhalte der Spalte "Kategorie" in der CSV werden sowohl mit den Kategorienamen als auch mit den Schlagwörtern aus der Kategoriebeschreibung verglichen. Ist die Kategorie in der CSV in einem Kategorienamen enthalten oder stimmt exakt mit einem Schlagwort überein (Groß-/Kleinschreibung egal), wird die Kategorie mit der engsten Übereinstimmung vorausgewählt.
> 
> Die Kategorie des Artikels kann im darauffolgenden Menü noch manuell angepasst werden, bzw. muss ausgewählt werden, falls keine Übereinstimmung gefunden wurde.
{.is-info}

> Beispiel:
> 
> Kategorie "(a) Fruchtgemüse"
> 
> Beschreibung "Zucchini, Tomaten, Paradeiser, Paprika"
> 
> -> CSV mit Artikel mit Kategorie "Paprika" oder "Frucht" wird der Kategorie "(a) Fruchtgemüse" zugeordnet, Artikel mit Kategorie "Paprika grün" oder "Diverses Fruchtgemüse" jedoch nicht.
> 
> Beschreibung "Zucchini, Tomaten, Paradeiser, Paprika grün"
> 
> -> CSV mit Artikel mit Kategorie "Paprika grün" wird der Kategorie "(a) Fruchtgemüse" zugeordnet, Artikel mit Kategorie "Paprika" jedoch nicht.
{.is-info}

> Die Kategoriebeschreibung kann aus maximal 255 Zeichen bestehen.
{.is-warning}

## Kategorie bearbeiten

Hier kannst du Name und Beschreibung einer Kategorie anpassen. Die interne Zuordnung von Artikeln und Kategorien erfolgt über eine ID (eine eindeutige Zahl, die die Foodsoft automatisch für jede neue erstellte Kategorie vergibt), sodass Zuordnungen erhalten bleiben, auch wenn du den Namen der Kategorie änderst.

## Kategorie löschen

> Eine Kategorie kann nicht gelöscht werden, solange Artikel ihr zugeordnet sind. Es erscheint dann eine Fehlermeldung.
> 
> Die betreffenden Artikel müssen erst herausgesucht und entweder gelöscht oder anderen Kategorien zugewiesen werden, danach lässt sich die Kategorie löschen.
{.is-warning}

