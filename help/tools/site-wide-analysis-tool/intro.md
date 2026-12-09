---
title: '[!DNL Site-Wide Analysis Tool]'
description: Informationen zum Werkzeug [!DNL Site-Wide Analysis], seiner Verwendung, dem Installationsprozess und dazu, wie Sie Zugriff erhalten
exl-id: 32774040-d322-43d6-9c26-c340a0ab58a9
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 2%
---
# [!DNL Site-Wide Analysis Tool]

>[!IMPORTANT]
>
>Ab dem 23. April 2024 wird [!DNL Site-Wide Analysis Tool] für alle Adobe Commerce On-Premise-Kunden eingestellt.

Dieses Handbuch bietet einen ganzheitlichen Überblick über [!DNL Site-Wide Analysis Tool]. Es beschreibt die Verwendungen, schrittweise Installationsanweisungen und den Zugriff auf das Tool.

## Was ist [!DNL Site-Wide Analysis Tool]?

[!DNL Site-Wide Analysis Tool] ist ein proaktives Self-Service-Tool und ein zentrales Repository, das detaillierte Systemeinblicke und Empfehlungen bietet, um die Sicherheit und Bedienbarkeit Ihrer Adobe Commerce-Installation sicherzustellen. Sie bietet rund um die Uhr eine Echtzeit-Leistungsüberwachung, Berichte und Beratung, um potenzielle Probleme zu identifizieren und den Site-Status, die Sicherheit und Anwendungskonfigurationen besser einsehen zu können. Dies trägt dazu bei, die Auflösungszeit zu reduzieren und die Stabilität und Leistung der Site zu verbessern.

>[!NOTE]
>
>Nachdem eine Empfehlung angewendet wurde, kann es einige Tage dauern, bis sie im Dashboard des Site-Wide Analysis Tool aktualisiert oder der Bericht generiert wird.
>
>Die [!DNL Site-Wide Analysis Tool] Berichte zu Daten auf Systemebene. Berichte zu Produkten, Vertrieb, Marketing und anderen Commerce-Anwendungsdaten von Adobe Commerce finden Sie unter [Adobe Commerce-Berichte](https://experienceleague.adobe.com/de/docs/commerce-admin/start/reporting/reports-menu).

Dashboard des ![Site-Wide Analysis Tool](../../assets/tools/swat-dashboard.png){width="700" zoomable="yes"}

Weitere Informationen erhalten Sie in diesem [Einführungsvideo](https://www.youtube.com/watch?v=KW2R8ki_RG4).

## Tool-Übersicht

- **Dashboard**
  - Zeigt den Gesamtzustand Ihres Systems mit Benachrichtigungen zu erkannten Problemen und spezifischen Empfehlungen nach Priorität.<br>
    Sie enthält auch ein Verlaufsdiagramm, in dem die Veränderungen des Zustands Ihrer Website im Laufe der Zeit dargestellt werden.
  - Zeigt **[!UICONTROL Security Center Widget]**, das Links zu den folgenden Ressourcen bereitstellt:
    - [Tech [!DNL Stack] Versionskonformität mit [!DNL end of life (EOL)]](/help/installation/system-requirements.md)
    - [Adobe-Sicherheitsbulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
    - [Empfehlungen vom  [!DNL Security Scan Tool]](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/security/security-scan)
    - [[!DNL Site-Wide Analysis Tool] Best Practice-Sicherheitsempfehlungen](/help/tools/site-wide-analysis-tool/recommendations.md)

- **Informationen** - Bietet Kontaktinformationen für Kunden und eine Zusammenfassung aktueller Tickets sowie detaillierte Informationen zu jedem installierten Adobe Commerce-Produkt.

- **Empfehlungen** - Bietet einen [SWAT-Konsistenzindex-Score](swat-health-index.md), um die Konsistenz der Site zu verfolgen, und listet Empfehlungen auf, die auf Best Practices basieren, um auf Ihrer Site erkannte Probleme zu beheben:
  - Für Änderungen, die eine Aktualisierung der Infrastruktur erfordern, senden Sie eine Support-Anfrage.
  - Nehmen Sie die Änderungen, für die ein Programm-Update erforderlich ist, selbst vor.
  - Bei Änderungen, die ein manuelles Eingreifen erfordern, wie z. B. eine [Code-Bereitstellung](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/architecture/pro-develop-deploy-workflow#deployment-workflow), bitten Sie Ihren Systemadministrator oder Ihre Entwickler um Hilfe.

- **Ausnahmen** - Listet Fehler auf, die von der Anwendung ausgelöst wurden und durch abnormale Bedingungen ohne Fehler-Handler verursacht wurden.

- **Erweiterungen** - Listet alle Erweiterungen von Drittanbietern und Bibliotheken von Drittanbietern auf.

- **Patches** - In [!DNL Quality Patches Tool] integriert, enthält es eine Liste aller verfügbaren Patches, die für Ihre Adobe Commerce-Instanz spezifisch sind.

## Integrationen mit anderen Adobe Commerce-Support-Tools

Sehen Sie sich wichtige Erkenntnisse über Ihre Website an einem Ort an. Mit [!DNL Site-Wide Analysis Tool] erhalten Sie direkten Zugriff auf und Informationen von den [!UICONTROL Security Center Widget], [!DNL Upgrade Compatibility Tool] und [!DNL Managed Alerts].

- **[!UICONTROL Security Center Widget]** - Zeigt Sicherheits-Insights für Ihre Site an.<br>
Die Sicherheitsinformationen umfassen [technische [!DNL Stack] Versionskonformität mit [!DNL end of life (EOL)]](/help/installation/system-requirements.md), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/security/security-scan), and [[!DNL Site-Wide Analysis Tool] Best Practice-Sicherheitsempfehlungen](/help/tools/site-wide-analysis-tool/recommendations.md).

  [[!DNL Security Scan Tool]](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/security/security-scan) bietet Kunden von Adobe Commerce und Magento Open-Source Echtzeiteinblicke in den Sicherheitszustand ihres Stores, indem sie proaktiv Malware erkennen und sie benachrichtigen, wenn ihr Store gefährdet ist.

- **[[!DNL Upgrade Compatibility Tool]](../../upgrade/upgrade-compatibility-tool/overview.md)** - Überprüft Ihre Adobe Commerce-Instanz anhand der Upgrade-Version und kennzeichnet vor dem Upgrade kritische Probleme, Fehler und Warnungen, die behoben werden müssen. Die Behebung dieser Probleme optimiert den Upgrade-Prozess.“

- **[[!DNL Managed Alerts]](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md)** - Überwachen Sie Schlüsselmetriken (CPU, Anwendungsleistung, Festplatte, Arbeitsspeicher und Datenbankzustand) und stellen Sie klare Schritte zur Fehlerbehebung bereit, damit Händler Problemen immer einen Schritt voraus sind und Ausfallzeiten vermeiden.

## Für wen ist dieser Leitfaden geeignet?

Händler und Partner, die mehr Einblick in ihre Adobe Commerce-Websites erhalten möchten. Sie ermöglicht es Händlern, die Kundenerfahrung zu verbessern und Best-Practice-Empfehlungen und grundlegende Probleme besser aufeinander abzustimmen.

## [!DNL Site-Wide Analysis Tool] Demo

In diesem Video erfahren Sie mehr über die [!DNL Site-Wide Analysis Tool]:

>[!VIDEO](https://video.tv.adobe.com/v/3411355?captions=ger&quality=12)
