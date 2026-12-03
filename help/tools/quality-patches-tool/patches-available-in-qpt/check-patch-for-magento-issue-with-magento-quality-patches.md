---
title: Patch auf Adobe Commerce-Probleme mit dem Quality Patches Tool überprüfen
description: Dieser Artikel bietet einen Überblick über das Quality Patches Tool (QPT) und Links zu Ressourcen, die seine Verwendung erklären.
feature: Tools and External Services
role: Admin
exl-id: 4d651c3c-95ad-4b53-bf77-92758acb795d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a3013213045d429e3534415b035c1967d5f57d72
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---
# Patch auf Adobe Commerce-Probleme mit dem Quality Patches Tool überprüfen

Dieser Artikel bietet einen Überblick über das Quality Patches Tool (QPT) und Links zu Ressourcen, die seine Verwendung erklären.

## Betroffene Produkte und Versionen

* Adobe Commerce On-Premise, alle [unterstützten Versionen](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)
* Adobe Commerce auf Cloud-Infrastruktur, alle [unterstützten Versionen](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)

## Was ist das Quality Patches Tool?

Das [Quality Patches Tool](https://github.com/magento/quality-patches) (QPT) sind einzelne Patches, die von Adobe und der Magento Open Source-Community entwickelt wurden.

Damit können Sie:

* Anwenden von Qualitäts-Patches, die im Paket enthalten sind
* Zuvor angewendete Patches wiederherstellen
* Sehen Sie sich die allgemeinen Informationen über Qualitäts-Patches an, die für die installierte Version von Adobe Commerce verfügbar sind.

Im Folgenden finden Sie ein Beispiel für die Statustabelle, die Sie erhalten können, um die verfügbaren Patches anzuzeigen:

![Tabelle mit dem Status des Quality Patches Tool mit den verfügbaren Patches und ihrem Installationsstatus](/help/assets/tools/status_table.png)

Das Tool soll Ihnen die Möglichkeit geben, selbst Patches für Probleme zu erstellen, die möglicherweise bei Adobe Commerce auftreten, oder einfach Patches anzuwenden, die vom Adobe Commerce-Support vorgeschlagen werden.

>[!NOTE]
>
>QPT ist nur für qualitativ hochwertige Patches. Sicherheits-Patches sind im [Magento Security Center](/help/release/release-notes/overview.md) verfügbar.

## Im Quality Patches Tool verfügbare Patches

Eine Liste der verfügbaren Patches finden Sie im [Quality Patches Tool](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) in unserer Entwicklerdokumentation.

## Installieren und Verwenden des Quality Patches Tools

Die Installations- und Verwendungsbefehle für Adobe Commerce On-Premise und Adobe Commerce On Cloud Infrastructure unterscheiden sich, da das QPT-Cloud-Paket im Paket ece-tools enthalten ist.

### Installieren und Verwenden von QPT für Adobe Commerce On-Premise

Weitere Informationen zur Installation und Verwendung von QPT zum Anwenden und Zurücksetzen von Patches finden Sie im [Handbuch für Software-Updates > Patchen](/help/tools/quality-patches-tool/usage.md) in unserer Entwicklerdokumentation.

### Installieren und Verwenden von QPT für Adobe Commerce in der Cloud-Infrastruktur

Siehe [Cloud für Adobe Commerce > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) in unserer Entwicklerdokumentation für Details zur Installation und Verwendung von QPT zum Anwenden und Zurücksetzen von Patches auf Adobe Commerce in der Cloud-Infrastruktur.

## Verwandtes Lesen

* Versionshinweise zum Quality Patches Tool {#quality-patches-tool-release-notes}
  * [Quality Patches Tool v1.0.3-1.0.26 - Versionshinweise](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-0-x.md)
  * [Quality Patches Tool v1.1.0-1.1.x - Versionshinweise](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-1-x.md)
* [Anwenden von Composer-Patches, die von Adobe bereitgestellt werden](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/how-to-apply-a-composer-patch-provided-by-magento), im _Handbuch für Support und Tools zu Adobe_.
