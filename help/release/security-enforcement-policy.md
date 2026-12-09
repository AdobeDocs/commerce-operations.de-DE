---
title: Erforderliche Maßnahmen und Fristen zur Sicherung von Commerce-Umgebungen
description: Erfahren Sie mehr über die Durchsetzung der Sicherheit für nicht unterstützte Adobe Commerce in Bezug auf Cloud-Versionen und Softwareabhängigkeiten, einschließlich Fristen, erforderlicher Maßnahmen und Risiken.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
badgePaas: label="Adobe Commerce nur auf Cloud 2.4.4 - 2.4.9" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Versionen 2.4.4 bis 2.4.9"
nudge: true
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '2185'
ht-degree: 0%
---

# Erforderliche Maßnahmen und Fristen zur Sicherung von Commerce-Umgebungen

>[!NOTE]
>
> **Gilt für:** Adobe Commerce on Cloud (PaaS)-Umgebungen, auf denen die Adobe Commerce-Versionen 2.4.4 bis 2.4.9 ausgeführt werden.

Die Cybersicherheitslandschaft verändert sich grundlegend, und die bestehenden Abwehrmechanismen müssen sich rasch weiterentwickeln. Sicherheit ist für E-Commerce-Unternehmen von entscheidender Bedeutung, da sie bei Online-Transaktionen mit sensiblen personenbezogenen und geschäftlichen Daten umgehen müssen und diese im Falle eines Verstoßes finanziellen und Identitätsrisiken ausgesetzt sind. PaaS-E-Commerce-Umgebungen verfügen über ein Modell der gemeinsamen Verantwortung, bei dem der Kunde für die Sicherheit und Wartung von Abhängigkeiten auf Anwendungsebene, Integrationen mit Software von Drittanbietern und Bereitstellungs-Pipelines verantwortlich ist.

Wir bei Adobe setzen uns weiterhin dafür ein, die sich entwickelnden Risiken zu bewältigen und sicherzustellen, dass wir unsere Adobe Commerce on Cloud-Kunden auf die höchsten Sicherheitsstandards einrichten. Dazu gehören:

1. Monatliche Sicherheits-Patch-Versionen und isolierte kritische Sicherheitskorrekturen für einen schnelleren und vorhersehbaren Schutz vor kritischen Sicherheitslücken

2. Cloud-Patches für das Commerce-Paket zur Bereitstellung von Adobe-Patches und Hotfixes, die die Integration mit Cloud-Umgebungen verbessern und eine schnelle Lösung kritischer Probleme ermöglichen

3. Lebenszyklus-Durchsetzungsrichtlinien

4. Out-of-Cycle-Hotfixes, falls erforderlich

5. Jährliche Patch-Versionen mit langfristigem Support


Adobe unternimmt zwar die erforderlichen Schritte, um die Sicherheit unserer Kunden zu gewährleisten, aber das Shared Responsibility -Modell für Adobe Commerce on Cloud erfordert, dass unsere Kunden immer eine unterstützte Version von Adobe Commerce on Cloud und Software von Drittanbietern verwenden, Anwendungs-Patches anwenden, Erweiterungen von Drittanbietern prüfen und benutzerdefinierten Code schützen. Software, die das Ende der Unterstützung durch den Anbieter überschritten hat, erhält keine Sicherheits-Patches mehr, sodass Sicherheitsprobleme in der Software nicht behoben werden. Wenn Sie Ihre E-Commerce-Storefront weiterhin mit nicht unterstützter Software ausführen, entsteht ein echtes und wachsendes Sicherheitsrisiko.

Auf dieser Seite werden die Maßnahmen beschrieben, die alle Kundinnen und Kunden in Adobe Commerce on Cloud (Version 2.4.4 bis 2.4.9) ergreifen müssen, um sicherzustellen, dass ihre E-Commerce-Umgebung sicher bleibt, sowie die Erzwingungstermine und Informationen, die zu erwarten sind, wenn die Sicherheitsanforderungen nicht erfüllt werden.

## Maßnahmen, die für die Aufrechterhaltung einer sicheren und konformen Umgebung erforderlich sind

Um Ihre E-Commerce-Umgebung sicher zu halten und Risiken zu minimieren, müssen alle Kunden in Adobe Commerce on Cloud (Version 2.4.4 bis 2.4.9) Folgendes verwenden:

1. Unterstützte Versionen aller Drittanbieter-Softwareabhängigkeiten (PHP, MariaDB, Elasticsearch, OpenSearch, Redis, RabbitMQ)

1. Eine sichere und unterstützte Version von Adobe Commerce on Cloud Service. Zu den vollständig unterstützten Versionen gehören 2.4.8, 2.4.9 oder die neueste verfügbare Version. Siehe die Dokumentation zur [Lebenszyklusrichtlinie](/help/release/lifecycle-policy.md).

Befolgen Sie die folgenden Richtlinien, um zu überprüfen, ob Sie Maßnahmen ergreifen müssen, um Ihre Adobe Commerce in der Cloud-Umgebung zu schützen. Umgebungen, die die Sicherheitsanforderungen nicht innerhalb der in Tabelle 1 unten angegebenen Fristen erfüllen, können den Admin-Zugriff aussetzen, während die Storefront online bleibt, und/oder eingehenden Traffic aussetzen, wodurch die Storefront offline geschaltet wird. Wenn Sie Bedenken haben, die Frist einzuhalten, wenden Sie sich so bald wie möglich an Ihr Account-Team oder den [Adobe-Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket).

>[!NOTE]
>
> Diese Anleitung gilt nicht für [!DNL Adobe Commerce as a Cloud Service] (SaaS)-Umgebungen oder lokale Adobe Commerce-Bereitstellungen.

**Tabelle 1: Sicherheitsanforderungen und -fristen**

| Ihre Adobe Commerce on Cloud-Version | Upgrade auf unterstützte Softwareabhängigkeiten von Drittanbietern | Aktualisieren Sie auf die neueste Adobe Commerce on Cloud-Version oder migrieren Sie zu [!DNL Adobe Commerce as a Cloud Service] |
| --- | --- | --- |
| 2.4.4 oder 2.4.5 | Erforderlich bis zum 30. Oktober 2026. | Erforderlich bis zum 1. Juni 2027 |
| 2.4.6 oder 2.4.7 | Erforderlich bis zum 30. Oktober 2026 oder 31. Mai 2027, je nach Software. | Erforderlich bis zum 1. Juni 2028 |
| 2.4.8 oder 2.4.9 | Erforderlich bis zum 30. Oktober 2026 oder 31. Mai 2027, je nach Software. | Derzeit nicht erforderlich |

## Detaillierte Schritte zum Schutz Ihrer Umgebung

Wenden Sie sich an Ihren Commerce-Administrator, um die folgenden Schritte durchzuführen.

### Aktion 1: Überprüfen und Aktualisieren von Softwareabhängigkeiten von Drittanbietern

Stellen Sie sicher, dass in Ihrer Umgebung vom Anbieter unterstützte Versionen der folgenden Drittanbieter-Softwareabhängigkeiten ausgeführt werden: PHP, MariaDB, Elasticsearch, OpenSearch, Redis, RabbitMQ. Falls nicht, aktualisieren Sie die Softwareabhängigkeit auf eine unterstützte Version.

#### Schritt 1: Überprüfen Sie die Abhängigkeitsversionen der Software von Drittanbietern

1. Melden Sie sich bei der [Cloud-Konsole](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/start/cloud-console) an, wo Sie alle Ihre Cloud-Projekte sehen können.
2. Öffnen Sie das entsprechende Projekt und wählen Sie dann die Umgebung aus, die Sie überprüfen möchten.
3. Öffnen Sie die Registerkarte „Container“, auf der eine Liste aller Services angezeigt wird, die derzeit in der ausgewählten Umgebung verwendet werden.
4. Klicken Sie auf jeden Service-Link, um die genaue Version zu überprüfen, die derzeit in der Umgebung ausgeführt wird.
Weitere Informationen finden Sie in den Anweisungen unter [Konfigurieren von Diensten](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

Alle nicht unterstützten Softwareabhängigkeiten müssen auf die Versionen aktualisiert werden, die durch die in Tabelle 2 unten angegebenen Zeitpläne beschrieben werden.

**Tabelle 2: Erforderliche Abhängigkeits-Upgrades**

| Abhängigkeit | Version | Muss aktualisiert werden auf | Deadline |
| --- | --- | --- | --- |
| PHP | 8.1 und darunter | 8.2 oder höher | &#x200B;31. Mai 2027 |
| MariaDB/Galera | 10.5 und darunter | 10.6 oder höher | &#x200B;30. Oktober 2026 |
| MariaDB/Galera | Größer als 10,5, aber kleiner als 10,11 | 10.11 oder höher | &#x200B;31. Mai 2027 |
| Elasticsearch | Beliebige Version | OpenSearch: Version 2.19 für Kunden von 2.4.4 und 2.4.5. Version 3 für Kunden ab Version 2.4.6. | &#x200B;30. Oktober 2026 |
| OpenSearch | 1.x | Version 2.19 für Kunden von 2.4.4 und 2.4.5. Version 3 für Kunden ab Version 2.4.6. | &#x200B;31. Mai 2027 |
| Redis | 5 und darunter | Valkey Version 8 oder höher | &#x200B;31. Mai 2027 |
| RabbitMQ | 3.9 und darunter | Version 3.13 oder höher | &#x200B;30. Oktober 2026 |
| RabbitMQ | Größer als 3,9, aber kleiner als 3,13 | 4.3 oder höher | &#x200B;31. Mai 2027 |

#### Schritt 2: Vorbereiten eines Software-Abhängigkeits-Upgrades von Drittanbietern

Adobe unterstützt Sie beim direkten Upgrade dieser Softwareabhängigkeiten.

* **Erste Schritte:** Öffnen Sie ein [Support-Ticket](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case), in dem die Umgebungen, die Sie aktualisieren müssen, und die damit verbundenen Abhängigkeiten aufgelistet sind. Öffnen Sie Ihr Ticket mindestens 30 Tage vor dem Erzwingungsdatum, damit Adobe die Arbeit planen kann.

* **Ausfallzeit:** Adobe bestätigt bei der Planung das erwartete Fenster mit Ihnen.

* **Testen:** Führen Sie vor der Produktion ein Upgrade durch und validieren Sie eine produktionsfremde Umgebung. Überprüfen Sie mindestens Checkout, Suche, Warenkorb und alle benutzerdefinierten Integrationen. Die Anforderungen gelten für alle Ihre Umgebungen. Planen Sie daher ein Upgrade für jede Umgebung und nicht nur für die Produktion.

* **Kompatibilität:** Bei den meisten dieser Änderungen handelt es sich um Versions-Upgrades innerhalb derselben Software, die mit geringem Risiko verbunden sind. Die folgenden Änderungen verdienen mehr Aufmerksamkeit:

  * **Elasticsearch zu OpenSearch** und **Redis zu Valkey** sind Migrationen zu anderer Software und keine Versionsaktualisierungen. Benutzerdefinierter Code, Erweiterungen oder Konfigurationen, die auf den ursprünglichen Dienst verweisen, müssen möglicherweise aktualisiert werden.
  * Ein Upgrade von **PHP 8.1 auf 8.2** kann zu veralteten Versionen von benutzerdefiniertem Code und Erweiterungen von Drittanbietern führen.

Wenn Sie Erweiterungen von Drittanbietern verwenden, sollten Sie sich bei Ihren Anbietern vergewissern, dass ihre aktuellen Versionen Ihre Zielversionen unterstützen. Wenn Sie mit einem Lösungsintegrator zusammenarbeiten, beziehen Sie ihn in die Planung und Validierung ein.

### Aktion 2: Überprüfen Sie Ihre Adobe Commerce on Cloud-Version und aktualisieren Sie auf eine unterstützte Version.

#### Schritt 1: Überprüfen Sie Ihre Adobe Commerce on Cloud-Version und die erforderlichen Maßnahmen.

1. Melden Sie sich bei Ihrem Adobe Commerce Admin Panel an.

   Die aktuelle Version wird in der rechten unteren Ecke einer beliebigen Admin-Seite angezeigt.

1. Wenn die Version im Admin-Bedienfeld ausgeblendet ist, verwenden Sie das Adobe Commerce [Befehlszeilen-Tool](../configuration/cli/config-cli.md), um die Version anzuzeigen, indem Sie den folgenden Befehl ausführen:

   ```shell
   bin/magento --version
   ```

Überprüfen Sie die erforderlichen Aktionen für Ihre Adobe Commerce-Version in der folgenden Tabelle.

**Tabelle 3: Anforderungen an die Aktualisierung der Adobe Commerce auf Cloud-Versionen**

| Aktuelle Version von Adobe Commerce in Cloud Manager | Erforderliche Aktion | Deadline |
| --- |--- |--- |
| Version 2.4.4 oder 2.4.5 | Führen Sie ein Upgrade auf Adobe Commerce auf Cloud-Version 2.4.9 durch (oder auf die neueste Version) oder migrieren Sie zu [!DNL Adobe Commerce as a Cloud Service].<br>Grund: Die Versionen 2.4.4 und 2.4.5 erhalten bis zum 31. Mai 2027 nur eingeschränkte isolierte Sicherheits-Patches für das Kernprogramm. Dies umfasst keine Qualitätskorrekturen, Kompatibilitätsunterstützung für Anwendungsabhängigkeiten (z. B. PHP) oder Plattformabhängigkeits-Updates. Siehe [Lebenszyklusrichtlinie von Adobe](/help/release/lifecycle-policy.md). | &#x200B;1. Juni 2027 |
| Version 2.4.6 oder 2.4.7 | Führen Sie ein Upgrade auf Adobe Commerce auf Cloud-Version 2.4.9 durch (oder auf die neueste Version) oder migrieren Sie zu [!DNL Adobe Commerce as a Cloud Service].<br>Grund: Version 2.4.6 erhält bis zum 31. August 2027 erweiterte Unterstützung und erhält bis zum 31. Mai 2028 Nur-Sicherheits-p-Patches für die Kernanwendung. Version 2.4.7 wird bis zum 31. Mai 2027 standardmäßige und bis zum 31. Mai 2028 erweiterte Unterstützung erhalten. Siehe [Lebenszyklusrichtlinie von Adobe](/help/release/lifecycle-policy.md). | &#x200B;1. Juni 2028 |
| Version 2.4.8 oder 2.4.9 | Es ist keine Aktion zum Aktualisieren der Adobe Commerce auf der Cloud-Version erforderlich. Die Fristen für die Abhängigkeit von Software von Drittanbietern in Aktion 1 gelten weiterhin.<br>Grund: Es wurde keine Frist festgelegt. | Nicht zutreffend |

#### Schritt 2: Bestimmen des Upgrade- oder Migrationspfads

Wenn Sie Ihre Adobe Commerce on Cloud-Version aktualisieren müssen, haben Sie zwei Möglichkeiten:

1. Aktualisieren auf eine unterstützte Adobe Commerce on Cloud-Version
1. Migrieren nach [!DNL Adobe Commerce as a Cloud Service] (SaaS)

Die folgende Tabelle hilft Ihnen, Ihre Optionen zu vergleichen und den besten Pfad für Sie zu ermitteln.

**Tabelle 4: Adobe Commerce in Cloud im Vergleich zu[!DNL Adobe Commerce as a Cloud Service]**

| | Adobe Commerce auf Cloud-Version 2.4.9 | [!DNL Adobe Commerce as a Cloud Service] |
|---|---|---|
| **Was es ist** | Die neueste Adobe Commerce-Version mit vollständiger Sicherheitsabdeckung, Qualitätskorrekturen und Plattformabhängigkeits-Updates. | Adobes vollständig verwaltete Commerce-Plattform, die für kontinuierliche Innovation ohne den Upgrade-Overhead entwickelt wurde. [Weitere Informationen](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/overview). |
| **Am besten für Sie, wenn** | Sie möchten weiterhin Ihre eigene Infrastruktur, Upgrades und Patches verwalten. | Sie möchten die Upgrade-Zyklen endgültig hinter sich lassen, Ihre Gesamtbetriebskosten senken und die neuesten Funktionen von Adobe ohne zusätzlichen Aufwand automatisch nutzen. |
| **Wichtiger Vorteil** | Erfüllt die Sicherheitsanforderungen und behält gleichzeitig Ihr bestehendes Setup bei. | Eine blitzschnelle Storefront mit Edge-Bereitstellung, ein hochgradig skalierbarer Katalog, native Digital-Asset-Verwaltung und integrierte generative KI - alles auf einer von Adobe verwalteten Infrastruktur. |

## Was passiert, wenn bis zum Ablauf der Frist keine Maßnahmen ergriffen werden?

Adobe unterstützt Sie weiterhin bei der Durchführung der erforderlichen Schritte, um eine unterstützte Version von Software von Drittanbietern einzuführen, auf die neueste Version von Adobe Commerce on Cloud zu aktualisieren oder zu Adobe Commerce as a Cloud Service zu migrieren.  Wenn Sie Bedenken hinsichtlich der Fristverlängerung haben und eine kurze Verlängerung benötigen, wenden Sie sich so bald wie möglich an Ihr Account-Team oder den [Adobe-Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket).

Wenn eine Umgebung die Sicherheitsanforderungen bis zu den oben genannten Erzwingungsdaten nicht erfüllt hat, ist Adobe gezwungen, geeignete Maßnahmen zu ergreifen, um die Sicherheit der Adobe Commerce-Plattform und ihrer Kunden zu gewährleisten. Dazu kann gehören, dass allen Benutzenden in der betroffenen Umgebung der Zugriff auf den Adobe Commerce-Admin verweigert wird, während die Storefront online bleibt, und/oder dass der Traffic auf die betroffene Infrastruktur unterbrochen wird, was dazu führt, dass Ihre Commerce Storefront offline geht.

Wenn eine Umgebung nach der Traffic-Aussetzung weiterhin nicht konform ist, kann Adobe die Cloud-Services beenden und den Stilllegungsprozess starten. Als Ergebnis der Stilllegung werden alle Daten und Assets in der gehosteten Commerce-Umgebung, einschließlich aller Instanzen, Umgebungen und Zweige, dauerhaft gelöscht und können nicht wiederhergestellt werden.

## Ressourcen, die Sie bei Upgrades oder Migration unterstützen

**Wenn Sie sich für ein Upgrade auf Adobe Commerce in Cloud Version 2.4.9 entscheiden:**

* **Upgrade-Kompatibilitätsbericht:** Adobe bietet einen detaillierten Bericht, der genau aufzeigt, was für das Upgrade auf Adobe Commerce Version 2.4.9 erforderlich ist, einschließlich der Ermittlung der Module und Dateien, die aktualisiert werden müssen, der Anzahl der kritischen Probleme usw. Weitere Informationen zum Generieren Ihres Berichts zur Upgrade-Kompatibilität finden Sie in der Dokumentation zum [Site-Wide Analysis Tool](/help/tools/site-wide-analysis-tool/access.md).

* **Software-Abhängigkeits-Upgrade:** Da Sie die Software-Abhängigkeiten nicht direkt aktualisieren können, öffnen Sie ein [Support-Ticket](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) für Adobe, um das Upgrade für Sie durchzuführen. Weitere Informationen finden Sie unter [Konfigurieren von Diensten](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

**Wenn Sie sich für die Migration zu [!DNL Adobe Commerce as a Cloud Service]:** entscheiden

Adobe bietet Tools, die die Kosten und den Zeitaufwand für die Migration auf [!DNL Adobe Commerce as a Cloud Service] reduzieren. Sie stehen Ihnen kostenlos zur Verfügung. Diese Tools gelten nur für die Migration. Sie werden nicht für Adobe Commerce on Cloud-Versions-Upgrades verwendet. Vollständige Migrationshandbücher, einschließlich Migrationspfade und -phasen, finden Sie in der [Migrationsübersicht](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/migration/overview).

* **Bewertung der Migration:** bewertet die Komplexität der Migration Ihrer Anpassungen. Siehe Übersicht über das [Migrationsbewertungs-Tool](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/migration/migration-tools/assessment).

* **Datenmigration:** Das Tool für die Massenmigration und inkrementelle Datenmigration [verschiebt Ihre Daten in Ihre neue [!DNL Adobe Commerce as a Cloud Service]-Umgebung. &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/migration/migration-tools/bulk-data/migration-tool)Wenden Sie sich für den Zugriff an den [Adobe-Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket).

* **KI-unterstützte Migrations- und Entwicklungs-Tools:** Adobe Developer App Builder und Commerce Storefront powered by Edge Delivery Services beschleunigen die Modernisierung von Storefronts und die Neuplattform von Erweiterungen.

Bei Fragen wenden Sie sich bitte an Ihr Account-Team oder kontaktieren Sie [die Support-Services](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket).

>[!MORELIKETHIS]
>
>* [Lebenszyklusrichtlinie](lifecycle-policy.md)
>* [Sicherheits- und Betriebsmodell mit gemeinsamer Verantwortung](../security-and-compliance/shared-responsibility.md)
