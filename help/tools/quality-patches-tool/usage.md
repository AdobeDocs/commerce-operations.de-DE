---
title: Installation und Verwendung
description: Erfahren Sie, wie Sie mit dem Quality Patches Tool Qualitäts-Patches für Adobe Commerce überprüfen, anwenden, zurücksetzen und verwalten können.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# Installation und Verwendung

Das [[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) bietet eine kuratierte Sammlung von Qualitätskorrekturen, die von Adobe und der Magento Open Source-Community entwickelt wurden. Verwenden Sie QPT, um Patches für Ihre Adobe Commerce- oder Magento Open Source-Installation zu überprüfen, anzuwenden, wiederherzustellen und zu verwalten.

QPT ergänzt den regulären Adobe Commerce-Veröffentlichungszyklus durch die Verteilung eines fokussierten Satzes von Fehlerbehebungen, die für eine weit reichende Wirkung außerhalb geplanter Produktversionen ausgewählt wurden, über die Händlerbasis. Einzelne Fehlerbehebungen sind möglicherweise nicht über QPT verfügbar, und die Patch-Verfügbarkeit variiert je nach Adobe Commerce-Version. Wenn ein Patch nicht verfügbar ist, bedeutet dies nicht unbedingt, dass das Problem nicht unterstützt wird.

QPT ist für die zielgerichtete Problembehebung vorgesehen, nicht für die laufende Wartung. Um eine langfristige Qualitätskorrektur zu gewährleisten, führen Sie ein Upgrade auf die neueste unterstützte Version von Adobe Commerce durch. QPT-Patches beheben Qualitätsprobleme und ersetzen nicht die erforderlichen Sicherheitsupdates. Bevor Sie einen Patch anwenden, sollten Sie Ihre Installation mit der entsprechenden Sicherheits-Patch-Version auf dem neuesten Stand halten und die [Patching-Richtlinie für Adobe Commerce-Sicherheit](/help/release/security-patching-policy.md) befolgen.

QPT ersetzt keine Adobe Commerce-Upgrades, Sicherheitsaktualisierungsverfahren oder benutzerdefinierte Entwicklung.

Sehen Sie sich das technische Video [an](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=de), um zu erfahren, wie Sie das Quality Patches Tool verwenden.

>[!INFO]
>
>Anweisungen zum Anwenden von Patches auf Ihre Adobe Commerce-Projekte finden Sie unter [Anwenden einzelner Patches](#apply-individual-patches).
>Siehe [[!DNL Quality Patches Tool]: Nach Patches suchen](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de), um veröffentlichte Patches und ihre unterstützten Adobe Commerce-Versionen anzuzeigen.

>[!WARNING]
>
>Die Anwendung einer großen Anzahl von Patches kann die Komplexität der Codebasis erhöhen und zukünftige Upgrades erschweren. Führen Sie nach Möglichkeit ein Upgrade auf eine unterstützte Adobe Commerce-Version durch, anstatt sich auf zahlreiche einzelne Patches zu verlassen.

## Installieren von

Für Adobe Commerce in Cloud-Infrastrukturen ist das Paket `magento/quality-patches` im Paket „ECE-Tools“ enthalten. Fügen Sie bei lokalen Bereitstellungen und Magento Open Source das Paket zu Ihrem Projekt hinzu.

Vor der Installation des Pakets in einer lokalen Bereitstellung oder einem Magento Open Source-Projekt müssen Sie entweder [[!DNL Git]](https://github.com/git-guides/install-git) oder [Patch](https://man7.org/linux/man-pages/man1/patch.1.html) installieren. Fügen Sie dann das `magento/quality-patches` Composer-Paket zu `composer.json` hinzu:

```shell
composer require magento/quality-patches
```

## Anzeigen einzelner Patches

So zeigen Sie die für Ihre Adobe Commerce-Version verfügbaren Patches an:

```shell
./vendor/bin/magento-patches status
```

Beispielausgabe:

| ID | Titel | Typ | Status | Details |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC wird während der Bereitstellung deaktiviert | optional | Nicht angewendet | Betroffene Komponenten:<br> - magento/module-page-cache |
| MCLOUD-5650 | Bereitstellungskonfiguration nach dem Lesen aus der Datei speichern | optional | Nicht angewendet | Betroffene Komponenten:<br> - Magento/Framework |
| MCLOUD-5684 | Paginierung funktioniert nicht - product_list_limit=all | optional | Nicht angewendet | Betroffene Komponenten: - magento/module-elasticsearch |
| MCLOUD-5837 | Problem mit dem Lastenausgleich beheben | Veraltet | Angewendet | Empfohlener Ersatz: MC-1 <br> Betroffene Komponenten: - Magento/Framework |
| BUNDLE-2554 | Fehler bei Zahlungsinformationen festlegen | optional | Nicht angewendet | Betroffene Komponenten: <br>- amzn/amazon-pay-module |
| MC-1 | Behebt Problem 1 | optional | Angewendet | Betroffene Komponenten: <br> - magento/module-cms |
| MC-2 | Behebt Problem 2 | optional | Nicht angewendet | Betroffene Komponenten: <br> - magento/module-cms |
| MC-3 | Behebt Problem 3 | optional | Nicht angewendet | Erforderliche Patches:<br> - MC-2 <br>Betroffene Komponenten: <br>- magento/module-cms |
| MC-3-V2 | Fehlerkorrektur für Problem 3 aktualisiert, ersetzt MC-3-Patch | optional | Nicht zutreffend | Betroffene Komponenten: <br>- magento/module-cms |

Adobe Commerce 2.3.5.

Verfügbare Patches werden bestimmt durch:
- Die installierte Adobe Commerce-Version.
- Die installierte QPT-Version.
- Patch-Kompatibilitätsanforderungen.

### Patch-Typen

| Typ | Beschreibung |
|--- |--- |
| optional | Alle Patches aus dem Paket [!DNL Quality Patches Tool] und [Handbuch für Commerce in Cloud-Infrastruktur > Patches anwenden](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=de) sind für Adobe Commerce-Installationen optional. |
| Veraltet | Ein Pflaster, das nicht mehr zur Verwendung empfohlen wird und in der Regel durch ein anderes Pflaster ersetzt wurde. Wenn Sie das Pflaster aufgeklebt haben, empfehlen wir, es rückgängig zu machen. Nachdem der Patch zurückgesetzt wurde, wird er aus der Statustabelle entfernt. |

### Patch-Status

| Status | Beschreibung |
|--- |--- |
| Angewendet | Der Patch wurde angewendet. |
| Nicht angewendet | Der Patch wurde nicht angewendet. |
| Nicht zutreffend | Der Patch-Status kann aufgrund von Konflikten nicht bestimmt werden. |

### Patch-Details

| Detail | Beschreibung |
|--- |--- |
| Betroffene Komponenten | Die von dem Problem betroffenen Adobe Commerce-Module. |
| Erforderliche Patches | Patches, die angewendet werden müssen, bevor das ausgewählte Patch ordnungsgemäß funktionieren kann. |
| Empfohlene Ersetzung | Ein Patch, der als Ersatz für einen veralteten Patch empfohlen wird. |

## Anwenden einzelner Patches {#apply-individual-patches}

>[!WARNING]
>
>Testen Sie Patches in einer Entwicklungs- oder Staging-Umgebung, bevor Sie sie in der Produktion bereitstellen. Erstellen Sie eine Sicherungskopie, bevor Sie Patches anwenden. Siehe [Sichern und Zurücksetzen von Dateisystem, Medien und Datenbank](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=de).

Bevor Sie einen Patch anwenden, überprüfen Sie die Patch-Beschreibung, um festzustellen, ob das Problem Ihre Umgebung betrifft.

Um einen einzelnen Patch anzuwenden, führen Sie den folgenden Befehl aus, wobei `ACP2E-XXXX` die in der Statustabelle angegebene Patch-ID ist:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

Sie können auch mehrere Patches anwenden, indem Sie Patch-IDs durch Leerzeichen trennen:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

Nachdem Sie einen Patch angewendet haben, bereinigen Sie den Cache, bevor Sie die Änderungen validieren:

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>Wenden Sie nach dem Upgrade auf eine neue Adobe Commerce-Version alle Patches erneut an, die nicht in dieser Version enthalten sind. Siehe [Patches nach einem Upgrade erneut anwenden](#re-apply-patches-after-an-upgrade). Vor einem Upgrade empfiehlt Adobe, die auf das Projekt angewendeten Patches aufzuzeichnen. Dieser Datensatz kann Ihnen dabei helfen, alle Patches zu identifizieren, die nach dem Upgrade möglicherweise erneut angewendet werden müssen.

## Einzelne Patches zurücksetzen

>[!WARNING]
>
>Testen Sie die Patch-Wiederherstellung in einer Entwicklungs- oder Staging-Umgebung, bevor Sie sie in der Produktion bereitstellen. Erstellen Sie eine Sicherungskopie, bevor Sie Patches zurücksetzen. Siehe [Sichern und Zurücksetzen von Dateisystem, Medien und Datenbank](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=de).

Um einen einzelnen Patch wiederherzustellen, führen Sie den folgenden Befehl aus, wobei `ACP2E-XXXX` die in der Statustabelle angegebene Patch-ID ist:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

So stellen Sie mehrere Patches wieder her:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

So setzen Sie alle angewendeten Patches zurück:

```shell
./vendor/bin/magento-patches revert --all
```

Nachdem Sie Patches zurückgesetzt haben, bereinigen Sie den Cache, bevor Sie die Änderungen validieren:

```shell
./bin/magento cache:clean
```

## QPT aktualisieren

Adobe veröffentlicht regelmäßig neue einzelne Patches. Um auf neu veröffentlichte Patches zuzugreifen, aktualisieren Sie [!DNL Quality Patches Tool] auf die neueste Version:

```shell
composer update magento/quality-patches
```

Um neu verfügbare Patches anzuzeigen, führen Sie Folgendes aus:

>[!TIP]
>
>Patches, die in der neuesten Version hinzugefügt wurden, werden unten in der Tabelle angezeigt.

```shell
./vendor/bin/magento-patches status
```

## Patches nach einem Upgrade erneut anwenden {#re-apply-patches-after-an-upgrade}

Wenden Sie nach dem Upgrade von Adobe Commerce alle Patches erneut an, die nicht in der aktualisierten Version enthalten sind.

1. [!DNL Quality Patches Tool] aktualisieren:

   ```shell
   composer update magento/quality-patches
   ```

1. Überprüfen Sie den Datensatz der zuvor angewendeten Patches, die Sie vor dem Upgrade gepflegt haben. Siehe die Empfehlung in [Anwenden einzelner Patches](#apply-individual-patches).

1. Wenden Sie alle noch erforderlichen Patches an:

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   Durch die individuelle Anwendung von Patches können die Validierung und Fehlerbehebung erleichtert werden.

1. Cache leeren:

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >Wenn Sie den Befehl `status` ausführen, werden die in der neuen Version enthaltenen Patches nicht mehr in der Tabelle der verfügbaren Patches angezeigt.

## Protokollierung

[!DNL Quality Patches Tool] zeichnet alle Vorgänge in der Datei `<Commerce_root>/var/log/patch.log` auf.
