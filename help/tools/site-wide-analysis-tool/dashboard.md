---
title: '[!DNL Dashboard]'
description: Erfahren Sie mehr über die Registerkarte "[!DNL Dashboard]" in den [!DNL Site-Wide Analysis Tool]-Elementen, Verwendungszeitpunkt, Vorteile und Best Practices.
exl-id: 37d848ff-2cff-48b1-8391-520531300bbc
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
source-wordcount: '869'
ht-degree: 0%
---
# [!UICONTROL Dashboard]

Die Seite [!UICONTROL Dashboard] zeigt [!DNL widgets] auf einen Blick, die eine „zentrale Ansicht“ des Zustands und des aktuellen Status Ihrer Adobe Commerce-Website bieten. Jede [!DNL widget] enthält einen Zugriffs-Link zur Seite jeder Funktion, zu jedem Tool selbst oder zu Berichten (je nach [!DNL widget]).
Es gibt auch eine Liste von [!UICONTROL External Resources] Links für Adobe Commerce, einschließlich der [Adobe Commerce Help Center Support Knowledge Base (Help Center)](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/overview), der [Adobe Commerce Developer Documentation (DevDocs)](https://developer.adobe.com/commerce/docs/), [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de){target="_blank"}, [Security Center](https://helpx.adobe.com/de/security.html) und [Observation for Adobe Commerce (OAC)](https://experienceleague.adobe.com/docs/commerce-operations/tools/observation-for-adobe-commerce/intro.html?lang=de).

## Elemente

* **[!UICONTROL Recommendations]**: Zeigt Best-Practice-Empfehlungen für Ihre Site an. Empfehlungen (gefundene Probleme und zu behebende Empfehlungen) werden nach Priorität sortiert: P0 (kritisch) bis P4 (Benachrichtigung).
Zu den Empfehlungen gehören Beschreibung, Empfehlung, Site-Auswirkungen, Grundursache, Szenarien/Voraussetzungen und verwendete Tools.

* **[!UICONTROL Upgrade Compatibility Tool]**: Überprüft eine angepasste Adobe Commerce-Instanz anhand einer bestimmten Version, indem alle darin installierten Module und der Kern-Code analysiert werden. Sie gibt eine Liste mit kritischen Problemen, Fehlern und Warnungen zurück, die vor dem Upgrade auf die neueste Version von Adobe Commerce behoben werden müssen. Außerdem werden potenzielle Probleme identifiziert, die in Ihrem Code behoben werden müssen, bevor Sie versuchen, auf eine neuere Version von Adobe Commerce zu aktualisieren.
Mit [!UICONTROL Upgrade Compatibility Tool] können Sie erkennen, wann Änderungen am Kern-Code an benutzerdefinierten Funktionen vorgenommen wurden.

* **[!UICONTROL Security Center Widget]**: Zeigt Sicherheits-Insights für Ihre Site an.
Die angezeigten Sicherheitsinformationen umfassen die [technische [!DNL Stack] Versionskonformität mit [!DNL end of life (EOL)]](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/system-requirements.html?lang=de), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/docs/commerce-admin/systems/security/security-scan.html?lang=de), and [[!DNL Site-Wide Analysis Tool] Best Practice-Sicherheitsempfehlungen](https://experienceleague.adobe.com/docs/commerce-operations/tools/site-wide-analysis-tool/recommendations.html?lang=de).<br>
[[!UICONTROL Security Scan Tool]](https://experienceleague.adobe.com/docs/commerce-admin/systems/security/security-scan.html?lang=de) überwacht Adobe Commerce Sites auf Sicherheitsrisiken. Sie kann proaktiv und effizient Malware in Händlern erkennen und Händler über Sicherheitsrisiken, Malware oder Bedrohungen informieren sowie fehlende Adobe Commerce-Patches und -Updates identifizieren.

* **[!UICONTROL Extensions]**: Zeigt die Erweiterungen an, die derzeit auf Ihrer Adobe Commerce-Instanz installiert sind. Informationen zu [Adobe Commerce Marketplace](https://commercemarketplace.adobe.com//extensions.html) werden, sofern verfügbar, für die dort aufgeführten Erweiterungen bereitgestellt.

* **[!UICONTROL Alerts]**: Zeigt das neueste [!DNL New Relic Managed Alerts] für die Adobe Commerce-Instanz an. Erfahren Sie mehr über [verwaltete Warnhinweise für Adobe Commerce](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md) und wie Sie [auf New Relic-Services](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/faq/access-new-relic-services) in der Wissensdatenbank für den Adobe Commerce-Support zugreifen können.

* **[!UICONTROL Non-recommended software in use]**: Zeigt die nicht empfohlene Software an, die Ihre Adobe Commerce-Instanz derzeit verwendet, basierend auf Ihrer Adobe Commerce-Version. Die nicht empfohlene Software wird durch [!UICONTROL Name], [!UICONTROL Installed Version] und [!UICONTROL Recommended Version] aufgelistet.

* **[!UICONTROL Recommended Patches]**: Zeigt eine kurze Liste aller empfohlenen Patches an, die auf bereits installierten Patches und Ihrer Adobe Commerce-Version basieren. Die vollständige Liste der empfohlenen Patches finden Sie auf der Registerkarte „Funktion“ von **[!UICONTROL Patches]**, die sich auch in der [!DNL Site-Wide Analysis Tool] befindet. Die Patches werden bereitgestellt von [[!DNL Quality Patches Tool]: Suchen Sie nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de){target="_blank"}. Alle aufgelisteten Patches sind mit Ihrer aktuellen Adobe Commerce-Instanz kompatibel.
Wenn es keine empfohlenen Patches für Ihre Adobe Commerce-Instanz gibt, wird für diese [!DNL widget] Folgendes angezeigt: **[!UICONTROL No Recommended Patches]**.

## Verwendungszeitpunkt

Die Seite **[!UICONTROL Dashboard]** ist Ihr Befehlszentrum auf einen Blick in [!DNL Site-Wide Analysis Tool], damit Sie nicht nur einfach das „Gesamtbild“ des Zustands Ihrer Site als Ganzes anzeigen können, sondern auch über jede [!DNL widget] spezifische Tools, Empfehlungen und Berichte für Ihre Adobe Commerce-Website anzeigen und darauf zugreifen können.

## Vorteile

* Die [!DNL widgets] für [!UICONTROL Security Center], [!UICONTROL Recommendations], [!UICONTROL Extensions] und [!UICONTROL Security Scan] verwenden alle leicht lesbare farbcodierte interaktive Kreisdiagramme mit Diagrammlegenden auf der Seite und Zählersummen in der Mitte, um anzugeben, wie viele [!UICONTROL Recommendations], [!UICONTROL Extensions] und [!UICONTROL Security Scan Tool] Elemente jede Funktion hat. [!UICONTROL Recommendations] und [!UICONTROL Security Scan Tool] Diagramme sind nach Schweregrad getrennt. [!UICONTROL Extensions] sind in vier Klassifizierungen unterteilt: aktuelle Version, alte Version, deaktiviert und unbekannt.

* [!DNL New Relic Alerts] werden mit dem neuesten Warnhinweis oben aufgeführt, einschließlich einer kurzen Beschreibung und der Frage, wie lange der Warnhinweis zurückliegt.

* Die [!UICONTROL Recommendations] und [!UICONTROL Extensions] [!DNL widgets] haben durch Klicken auf **[!UICONTROL View All]** Zugriff auf die vollständige Datenseite für jede Funktion.

* [!UICONTROL Security Scan Tool] hat im Fenster [!DNL widget] einen Link **[!UICONTROL View Report]**, über den Sie zur Seite [!UICONTROL Recommendations] gelangen.

* [!DNL Upgrade Compatibility Tool] hat eine **[!UICONTROL Run Upgrade Scan]**-Schaltfläche im Fenster [!DNL widget].

## Best Practices für die Verwendung von [!UICONTROL Dashboard]

* Klicken Sie auf jede [!DNL widget], um auf die bereitgestellten detaillierten Daten zuzugreifen, um sowohl insight als auch die Sicherheit, den Zustand, die Empfehlungen und die Best Practices Ihrer Website zu verstehen und zu verbessern.

* Wechseln Sie zu [!UICONTROL Security Scan Tool] [!DNL widget] und klicken Sie auf [!UICONTROL View Report], um einen [!UICONTROL Recommendations]-Bericht für Ihre Site anzuzeigen.

* Verwenden Sie die [!DNL External Resources]-Links, um entweder weitere Informationen zu erhalten, sich über Sicherheits-Patches, Updates und Best Practices auf dem Laufenden zu halten oder die insight der [Adobe Commerce Help Center Support Knowledge Base (Hilfe-Center)](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/overview), [Adobe Commerce Developer Documentation (DevDocs)](https://developer.adobe.com/commerce/docs/), [[!DNL Quality Patches Tool] zu nutzen: Suchen Sie nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de){target="_blank"}, [Security Center](https://helpx.adobe.com/de/security.html) und [Observation for Adobe Commerce (OAC)](https://experienceleague.adobe.com/docs/commerce-operations/tools/observation-for-adobe-commerce/intro.html?lang=de).
