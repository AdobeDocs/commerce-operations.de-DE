---
title: Überblick über [!DNL Upgrade Compatibility Tool]
description: Erfahren Sie mehr über [!DNL Upgrade Compatibility Tool] und darüber, wie es Ihnen bei Ihrem Adobe Commerce-Projekt helfen kann.
exl-id: 9493406a-1690-462b-b119-1b685b026c0b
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
source-git-commit: 81004b66138185cccf07fd502a770cd30f33e9ad
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 0%
---
# Handbuch - Übersicht

{{commerce-only}}

Dieses Handbuch richtet sich an Administratoren und Software-Ingenieure von Adobe Commerce. Sie enthält detaillierte Informationen zur Installation von [!DNL Upgrade Compatibility Tool] sowie zur Konfiguration und Verwaltung. Es setzt ein grundlegendes Verständnis der Commerce-Kernkonfiguration und -funktionen voraus.

## Überblick über [!DNL Upgrade Compatibility Tool]

[!DNL Upgrade Compatibility Tool] ist ein Tool, das eine angepasste Adobe Commerce-Instanz mit einer bestimmten Version vergleicht, indem es alle darin installierten Module und den Kern-Code analysiert. Sie gibt eine Liste kritischer Probleme, Fehler und Warnungen zurück, die vor einem Upgrade auf eine neuere Version von Adobe Commerce behoben werden müssen.

## [!DNL Upgrade Compatibility Tool] verwenden

Sie können [!DNL Upgrade Compatibility Tool] wie folgt verwenden:

- Als eigenständiges [Befehlszeilenschnittstellen-Tool](../upgrade-compatibility-tool/run.md). Eine vollständige Liste der verfügbaren Befehle finden Sie in der [`bin/uct`-Referenz](../../tools/reference/uct.md).
- Integrieren von [!DNL Upgrade Compatibility Tool] mit [[!DNL Site-Wide Analysis Tool]](../upgrade-compatibility-tool/integrate-analysis-tool.md).
- Eine Ausführungskonfiguration innerhalb des [Magento PHPStorm-Plug-ins](../upgrade-compatibility-tool/run-configuration-phpstorm-plugin.md).

Verwenden Sie für KI-gesteuerte Upgrades von Adobe Commerce auf Cloud-Infrastrukturen (PaaS) das [Commerce Upgrade Toolkit](../commerce-upgrade-toolkit/overview.md), das derzeit in der Beta-Version verfügbar ist. Das Toolkit verwendet [!DNL Upgrade Compatibility Tool] (UCT)-Ergebnisse zur Unterstützung der Bewertung von Upgrades, der Planung und von Entwicklern genehmigter Änderungen. Sie ergänzt UCT, anstatt sie zu ersetzen.

## Workflow

Das folgende Diagramm zeigt die möglichen Workflows beim Ausführen von [!DNL Upgrade Compatibility Tool]:

![[!DNL Upgrade Compatibility Tool] Diagramm](../../assets/upgrade-guide/uct-diagram-v5.png)

## [!DNL Upgrade Compatibility Tool] Demo

In diesem Video erfahren Sie mehr über die [!DNL Upgrade Compatibility Tool]:

>[!VIDEO](https://video.tv.adobe.com/v/3409509?captions=ger&quality=12)

## Hilfe bei der Verbesserung von [!DNL Upgrade Compatibility Tool]

Wenn Sie Informationen benötigen oder Fragen haben, die in diesem Handbuch nicht behandelt werden, verwenden Sie die folgenden Ressourcen:

Um sich mit dem [!DNL Upgrade Compatibility Tool]-Team zu verbinden, kontaktieren Sie uns auf dem Engineering Slack-Kanal [#upgrade-compatibility-tool](https://magentocommeng.slack.com/archives/C019Y143U9F). Wir möchten Ihr Feedback, Ihre Probleme und Vorschläge hören, um das Tool zu verbessern.

Die [!DNL Upgrade Compatibility Tool] verwendet Regeln, die in unseren [Codierungsstandards](https://developer.adobe.com/commerce/php/coding-standards/) definiert sind, um sicherzustellen, dass Ihr Projekt den Best Practices von Adobe Commerce entspricht, und um Sie bei der Verbesserung und Erweiterung der [!DNL Upgrade Compatibility Tool] zu unterstützen.

Weitere Informationen zu Beitragsstandards finden Sie unter [Beitragen](https://developer.adobe.com/commerce/php/coding-standards/contributing).

## Ressourcen

In den folgenden Ressourcen finden Sie Informationen zu Adobe Commerce-Upgrades:

- Das [Upgrade-Handbuch](../overview.md) bietet einen Überblick über die typische Adobe Commerce-Upgrade-Journey und Best Practices, die auf dieser Journey befolgt werden sollten.
- Die Seite [Künftige Versionen](/help/release/schedule.md) enthält die Daten für geplante und künftige Versionen.
- Die Seite [Community-Ressourcen](https://developer.adobe.com/commerce/contributor/community/) ist der Ort, an dem Sie mit Diskussionen beginnen oder weitere Informationen finden können.
- Auf der Seite [Verwandte Tools](../upgrade-compatibility-tool/related-tools.md) finden Sie hilfreiche Tools auf Ihrer typischen Upgrade-Journey.
