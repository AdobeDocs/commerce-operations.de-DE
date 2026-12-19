---
source-git-commit: 8c2adee2e55901fbdd48a972d9df42b0939c3612
workflow-type: tm+mt
source-wordcount: '1032'
ht-degree: 0%
---
# Überblick

Dieses Projekt verwendet RAKE-Aufgaben zur Automatisierung von Teilen des Dokumentations-Workflows. Die meisten Aufgaben werden über die Repositorys der ExL Commerce-Dokumente hinweg freigegeben und stammen aus dem Edelstein [`adobe-comdox-exl-rake-tasks`](https://github.com/commerce-docs/adobe-comdox-exl-rake-tasks). Einige der folgenden Aufgaben sind spezifisch für dieses Repository.

**Informationen zu häufigen Aufgaben (Rendering-Vorlagen, Verwalten von Includes, Optimieren/Überprüfen von Bildern, Generieren des neuen Digest) finden Sie in der [README zu adobe-comdox-exl-rake-tasks](https://github.com/commerce-docs/adobe-comdox-exl-rake-tasks/blob/main/README.md).**.

> Alle `bundle exec rake` unten stehenden Befehle müssen innerhalb des Verzeichnisses `_jekyll/` ausgeführt werden, da dort die Gemfile- und Rakefile-Datei vorhanden sind.

## Repo-spezifische Rake-Aufgaben

### `whatsnew_bp`

Erzeugt Daten für einen News-Digest unter Best Practices. Der Standardzeitrahmen ist seit der letzten Aktualisierung. Mit dem Argument `since` können Sie einen anderen Zeitraum angeben.

**Nutzung:**

```sh
bundle exec rake whatsnew_bp
```

**Mit `since` Argument:**

```sh
bundle exec rake whatsnew_bp since="jul 4"
```

### `whatsnew_consolidated`

Fasst veröffentlichte Neue Tabellen aus den konfigurierten Commerce-Dokumentationsprojekten in `help/_includes/automated/whatsnew/consolidated.md` zusammen.

```sh
bundle exec rake whatsnew_consolidated
```

Projekte unter `whatsnew_consolidated.projects` in [`_config.yml`](_config.yml) konfigurieren. Jeder Eintrag erfordert einen Repository-Namen, einen Projekttitel und eine absolute HTTP(S)-Website-URL:

```yaml
whatsnew_consolidated:
  projects:
    - repo: commerce-operations.en
      title: Adobe Commerce operational guides
      website: https://experienceleague.adobe.com/de/docs/commerce-operations/operational-guides/home
    - repo: commerce-webapi
      title: Adobe Commerce web APIs
      website: https://developer.adobe.com/commerce/webapi/
    - repo: commerce.en
      title: Adobe Commerce
      website: https://experienceleague.adobe.com/de/docs/commerce
```

Einträge in geänderte Abschnittsreihenfolge verschieben. Sie können Projekte von beiden Plattformen frei miteinander verzahnen. Repository-Namen, die mit `.en` enden, verwenden den ExL-Quellpfad `help/_includes/templated/whats-new.md`. Alle anderen Repositorys verwenden den DevSite-Quellpfad `src/pages/_includes/templated/whats-new.md`.

Die Aufgabe ruft öffentliche `main` Dateien aus der `AdobeDocs` GitHub-Organisation ab. Er zeigt jeden Projekttitel als Textüberschrift an und führt jede Tabelle mit einem Satz ein, der den Projekttitel mit der in `website` konfigurierten Dokumentations-Startseite als Quelle der neuen Aktualisierungen verknüpft. Es werden durchgängig `Description | Type | Date/source` Tabellenüberschriften verwendet. Nur für DevSite-Projekte werden mit Escape-Zeichen versehene `\<br/\>`-Tags zu `<br/>`. Andernfalls bleiben Textzeilen, Duplikate, Links und die Reihenfolge der Quellzeilen unverändert. Jede Quelle definiert ihren eigenen Zeitraum.

Projekte mit einer erkannten Meldung, dass keine Aktualisierungen erfolgen, werden weggelassen. Wenn jedes Projekt keine Einträge hat, enthält die Einschließende eine allgemeine Nachricht, dass keine Aktualisierungen vorgenommen werden. Fehler beim Konfigurieren, Abrufen, Analysieren oder Schreiben schlagen bei der Aufgabe fehl, ohne dass ein vorhandenes Include ersetzt wird.

Die Aufgabe plant keine Generierung oder Aktualisierung verbrauchender Seiten.

Die Suite für fokussierte Tests enthält Rake-Einstiegspunkttests, die die Rakefile `_jekyll` laden und durch den Bundler laufen. Bundler und das Bundle `_jekyll` zuerst installieren:

```sh
cd _jekyll && bundle install
```

Führen Sie dann die Tests aus dem Repository-Stamm aus:

```sh
ruby _jekyll/test/consolidated_whatsnew_test.rb
```

### `whatsnew_feedback`

Erstellt `help/_includes/automated/whatsnew/consolidated-feedback.md` durch Filtern der vorhandenen lokalen `help/_includes/automated/whatsnew/consolidated.md`.

```sh
bundle exec rake whatsnew_feedback
```

Die Aufgabe stimmt mit `Feedback` als vollständigem, kommagetrenntem Typwert überein, wobei Groß-/Kleinschreibung und umgebendes Leerzeichen ignoriert werden. Kombinierte Typen wie `Feedback, technical` sind enthalten. Erwähnungen in Beschreibungen, Quelllinks oder Namen partieller Typen sind nicht qualifiziert.

Übereinstimmende Zeilen, Duplikate, Projektüberschriften im Klartext, Quellsätze (falls vorhanden) und Projekt- und Zeilenreihenfolge bleiben unverändert. Projekte ohne übereinstimmende Einträge werden weggelassen. Wenn nichts übereinstimmt, enthält die Ausgabe insgesamt eine Nicht-Feedback-Nachricht.

Die Eingabe muss bereits vorhanden sein und UTF-8-Codierung verwenden. Die Aufgabe liest es explizit als UTF-8, unabhängig von der Standardcodierung von Ruby. `bundle exec rake whatsnew_consolidated` separat ausführen, wenn Sie sie aktualisieren möchten. Die Feedback-Aufgabe ruft keine Remote-Inhalte ab, liest die Projektkonfiguration und generiert keine Eingabe.

Fehlende oder falsch formatierte Eingaben führen dazu, dass die Aufgabe fehlschlägt, ohne ein vorhandenes gefiltertes Include zu ersetzen. Die Eingabedatei wird nie geändert, und die gefilterte Ausgabe wird automatisch veröffentlicht.

### `check_product_availability_versions`

Überprüft die Erweiterungs- und Service-Versionen in [`_data/product-availability.yml`](_data/product-availability.yml) anhand der verknüpften Versionshinweise. Verwenden Sie diese Aufgabe, um die Produktverfügbarkeitsdaten zu aktualisieren und Einträge zu identifizieren, die manuell überprüft werden müssen.

Nur die Version in der Support-Zeile jedes Produkts, die mit `(latest)` gekennzeichnet ist, wird aktualisiert. Versionen in allen anderen unterstützten Zeilen bleiben unverändert.

**Nutzung:**

```sh
bundle exec rake check_product_availability_versions
```

Die Aufgabe benötigt keine Argumente und Netzwerkzugriff auf die verknüpften Versionshinweise. Er prüft jeden Eintrag unter `extensions` und `services` mithilfe seiner `docs.Release Notes`-URL und der Support-Zeile, deren `core`-Wert `latest` enthält.

Die aktuelle Version darf nur eine zwei- oder dreiteilige Versionsnummer enthalten, z. B. `1.2` oder `1.2.3`. Die Aufgabe fordert die Versionshinweise-URL mit einem Suffix `.md` an, ohne Fragment. Nachdem die erste Überschrift übersprungen wurde, wird die erste Versionsnummer in einer Überschrift verwendet, die keine Alpha- oder Beta-Markierung enthält.

> **Hinweis:** Wenn Sie eine neue Erweiterung oder einen neuen Service hinzufügen, legen Sie `docs.Release Notes` auf eine Seite fest, die die neueste Versionsnummer in einer Überschrift nach dem Seitentitel enthält. Zu den unterstützten Überschriftenbeispielen gehören `## Version 1.2.3`, `## Live Search 4.7.2` und `### 2.15.0`. Die Aufgabe erwartet die Versionsüberschriften in der Reihenfolge „Zuletzt zuerst“. Eine Versionsnummer, die nur im Textkörper oder in einer Tabelle enthalten ist, kann nicht erkannt werden. Überprüfen Sie beispielsweise die vorhandenen Erweiterungs- und Diensteinträge in [`_data/product-availability.yml`](_data/product-availability.yml) und die verknüpften Versionshinweise.

**Ausgabe:**

- Aktualisiert `version` unmittelbar nach der `(latest)`-Unterstützungszeile jedes Produkts, wenn sich die erkannte Version unterscheidet. Dies ist eine Differenzprüfung, kein Vergleich mit einer neueren Version.
- Behält andere unterstützende Zeilen, Kommentare und Formatierungen in der Datendatei bei.
- Schreibt `tmp/product-availability-report.md` und druckt den Bericht in die Konsole, einschließlich Versionsänderungen und Einträgen, die manuell überprüft werden müssen.

Fehlende Versionshinweis-URLs, unbrauchbare aktuelle Versionen, Abruffehler und Versionshinweise ohne erkennbare Version lassen den betroffenen Eintrag unverändert und werden im Bericht angezeigt. Diese Einträge schlagen bei der Aufgabe nicht fehl. Überprüfen Sie daher den Bericht, selbst wenn der Befehl erfolgreich ist.

Die Aufgabe aktualisiert nur die YAML-Daten und den Bericht. Die Produktverfügbarkeit wird nicht neu generiert.

### `get_released_versions`

Ruft die letzten 10 veröffentlichten Versionen aus dem Repository `magento/magento2` ab. [GitHub-CLI](https://cli.github.com/) muss installiert und authentifiziert sein.

**Nutzung:**

```sh
bundle exec rake get_released_versions
```

**Ausgabe:** generiert `tmp/core-release.txt` mit Namen und Daten von Release-Tags.

### `first_merge_date`

Ruft das Datum der ersten Zusammenführung mit einer angegebenen Verzweigung ab. [GitHub-CLI](https://cli.github.com/) muss installiert und authentifiziert sein.

**Nutzung:**

```sh
bundle exec rake first_merge_date base=develop
```

**Argumente:**

- `base` (erforderlich): Der Name der Zielverzweigung, auf die Zusammenführungen geprüft werden soll.

## Auflisten der verfügbaren Aufgaben

Um alle verfügbaren RAKE-Aufgaben mit ihren Beschreibungen anzuzeigen, verwenden Sie:

```sh
bundle exec rake --tasks
```

Detaillierte Informationen zu einer bestimmten Aufgabe finden Sie unter:

```sh
bundle exec rake -T [task_name]
```

## Dateiformat für Beziehungen einschließen

Die Datei `include-relationships.yml` verfolgt die Beziehungen zwischen Hauptinhaltsdateien und ihren enthaltenen Dateien. Diese Datei wird automatisch von der Aufgabe `includes:maintain_relationships` verwaltet (siehe die Informationen zur Aufgabennutzung in der README-Datei [adobe-comdox-exl-rake-tasks](https://github.com/commerce-docs/adobe-comdox-exl-rake-tasks/blob/main/README.md)). In dieser Datei werden Beziehungen ermittelt, indem vorhandene Include-Dateien gelesen und Hauptdateien gefunden werden, die darauf verweisen.

**Dateistruktur:**

```yaml
---
metadata:
  last_updated: '2025-08-22 14:04:37'
  description: 'Index of main files and their included files for automatic timestamp updates'
  total_relationships: 57
  auto_discovered: true
  discovery_date: '2025-08-22 14:04:37'
relationships:
  configuration/deployment/example-environment-variables.md:
    - "/help/_includes/config-save-config.md"
    - "/help/_includes/config-update-build-system.md"
    - "/help/_includes/config-update-prod-system.md"
  # ... more relationships
```

**Felder:**
- `metadata.last_updated`: Zeitstempel der letzten Aktualisierung
- `metadata.total_relationships`: Gesamtzahl der Hauptdateien mit Einschlüssen
- `metadata.auto_discovered`: Zeigt an, dass die Datei automatisch generiert wurde
- `metadata.discovery_date`: Datum, an dem Beziehungen zum ersten Mal erkannt wurden
- `relationships`: Zuordnung von Hauptdateien zu ihren enthaltenen Dateien

**Include-Anweisungsformat:**
Hauptinhaltsdateien verwenden die folgende Syntax, um andere Dateien einzuschließen:

```markdown
{{$include /help/_includes/filename.md}}
```

## Voraussetzungen

- Ruby und Bundler installiert.
- Erforderliche Edelsteine, die in der Gemfile angegeben sind (allgemeine Aufgaben werden von `adobe-comdox-exl-rake-tasks` bereitgestellt; für die Aufgabe `whatsnew` sind außerdem `whatsup_github` erforderlich).
- [GitHub-CLI](https://cli.github.com/) für die Aufgaben `get_released_versions` und `first_merge_date`.

## Setup

Installieren Sie die erforderlichen Gems:

```sh
bundle install
```
