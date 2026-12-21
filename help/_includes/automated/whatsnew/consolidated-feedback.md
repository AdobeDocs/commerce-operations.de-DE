---
source-git-commit: 9e3da27e032e3efa5c24fb0edf5b8ce76ef0d2fa
workflow-type: tm+mt
source-wordcount: '596'
ht-degree: 0%
---
# Feedback-gesteuerte Aktualisierungen der Dokumentation

Diese Aktualisierungen der Dokumentation wurden als Reaktion auf das Feedback vorgenommen. Jedes Projekt definiert den Zeitraum, der von seiner Quellliste abgedeckt wird.

## Adobe Commerce Services-Handbücher

Diese Aktualisierungen stammen aus dem Abschnitt *Neue Funktionen* der Startseite der [Adobe Commerce Services-Handbücher](https://experienceleague.adobe.com/de/docs/commerce/user-guides/home).

| Beschreibung | Typ | Datum/Quelle |
| --- | --- | --- |
| Die [Synchronisierungs-Feeds mit der Commerce-CLI](https://experienceleague.adobe.com/de/docs/commerce/saas-data-export/reference/data-export-cli-commands#--continue-resync) wurden aktualisiert, um klarzustellen, dass die Option `--continue-resync` nur für die anfängliche Neusynchronisierung zuverlässig ist, wenn keine Aktualisierungen der Hintergrundentität auftreten, und dass Sie in anderen Fällen eine vollständige Neusynchronisierung ausführen sollten. | Feedback | [8. Dezember 2026](https://github.com/AdobeDocs/commerce.en/commit/31e1efa762dc083fd472dc8df0112daa494f5de8) |
| Die Navigation im Live Search-Handbuch wurde verbessert:<br/>- Es wurde [Entwicklerdokumentation für Storefront-Ereignisse](https://experienceleague.adobe.com/de/docs/commerce/live-search/developer-documentation) hinzugefügt, um den Umfang der verknüpften Entwicklerressourcen zu erklären.<br/>- Die [Live Search installieren oder aktualisieren](https://experienceleague.adobe.com/de/docs/commerce/live-search/install) wurde umbenannt, um das Auffinden vorhandener Aktualisierungsanweisungen zu erleichtern. | Feedback, neues Thema | [8. Dezember 2026](https://github.com/AdobeDocs/commerce.en/commit/6e56c436c13802fc9bf9f41dc111d2780cd0aca4) |
| Es wurden [Merchandising-API-Anleitungen](https://experienceleague.adobe.com/de/docs/commerce/cloud-service/merchandising-services) mit Links zu den ersten Schritten für die REST- und GraphQL-APIs hinzugefügt. | Feedback, technisch | [25. November 2026](https://github.com/AdobeDocs/commerce.en/commit/f35140dc239c7a8682e4aa6533fd952016371b6c) |
| Informationen zur Fehlerbehebung bei [Rollen](https://experienceleague.adobe.com/de/docs/commerce/cloud-service/user-management#troubleshooting-roles) wurden hinzugefügt, um Benutzenden bei Problemen beim Zugriff auf Admin in Adobe Commerce as a Cloud Service zu helfen. | Feedback | [17. November 2026](https://github.com/AdobeDocs/commerce.en/commit/b019c35fcb86c4c2b346c368234657981ae37a1e) |
| Es wurden Informationen hinzugefügt, wie Sie [eine Erhöhung](https://experienceleague.adobe.com/de/docs/commerce/live-search/boundaries-limits) des unterstützten Facettenlimits [!DNL Live Search] von 100 auf 500 Facetten über den Adobe-Support anfordern können. | Feedback, technisch | [29. Oktober 2026](https://github.com/AdobeDocs/commerce.en/commit/bcb4f6eefcd1a2d11e01a3bef92b1a0fb878f091) |

## Adobe Commerce-Betriebshandbücher

Diese Aktualisierungen stammen aus dem Abschnitt *Neue Funktionen* der [Adobe Commerce-Betriebshandbücher](https://experienceleague.adobe.com/de/docs/commerce-operations/operational-guides/home)-Startseite.

| Beschreibung | Typ | Datum/Quelle |
| --- | --- | --- |
| Veröffentlicht am [Veröffentlichungskalender für 2027](https://experienceleague.adobe.com/de/docs/commerce-operations/release/planning/schedule) und aktualisiert die [Sicherheits-Patching-Richtlinie](https://experienceleague.adobe.com/de/docs/commerce-operations/release/planning/security-patching-policy) für Änderungen, die im Januar 2027 beginnen. Veröffentlichungszeilen in Standard- oder erweiterter Unterstützung erhalten monatliche kumulative Composer-`-pN`-Versionen sowie alle anwendbaren isolierten kritischen Sicherheitskorrekturen für Sicherheitslücken mit hohen CVSS-Werten. Während der Übergangszeiträume, in denen ausschließlich Sicherheit veröffentlicht wurde, erhalten Adobe Commerce 2.4.4 und 2.4.5 nicht kumulative isolierte Sicherheits-Patches, während Adobe Commerce 2.4.6 stattdessen nur sicherheitsrelevante `-pN` Versionen erhält. | Feedback, große Aktualisierung | [9. Dezember 2026](https://github.com/AdobeDocs/commerce-operations.en/commit/bc48db087818637d0d4eb5a28d1c82f9920d97a9) |
| Die Dokumentation zum _Commerce-Versions-Tool_ wurde aktualisiert und enthält jetzt eine Anleitung zur Fehlerbehebung beim [UNBEKANNTEN CVE-Status](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/commerce-version-tool/troubleshooting#unknown-cve-status), in der nicht schlüssige Erkennungsergebnisse und die nächsten Ermittlungsschritte erläutert werden. | Feedback, technisch | [8. Dezember 2026](https://github.com/AdobeDocs/commerce-operations.en/commit/44b4164e0f793d6631d24572e65130bbe7f88518) |
| Die [Anleitungen für das Dokumentations-Feedback](https://experienceleague.adobe.com/de/docs/commerce-operations/release/documentation-updates#provide-feedback) wurden aktualisiert, um zu erklären, wo Experience League-Feedback-Steuerelemente auf breiteren und schmalen Bildschirmen zu finden sind, wie ein Kommentar hinterlassen werden kann und wo Beitragsanweisungen für Experience League und Adobe Developer zu finden sind. | Feedback, technisch | [20. November 2026](https://github.com/AdobeDocs/commerce-operations.en/commit/def568dccb1ef329d82f8e7ea82c2611fbcc36f1) |

## Adobe Commerce-Erweiterbarkeit

Diese Aktualisierungen stammen aus dem Abschnitt *Neue Funktionen* der Startseite der [Adobe Commerce-Erweiterbarkeit](https://developer.adobe.com/commerce/extensibility/).

| Beschreibung | Typ | Datum/Quelle |
| --- | --- | --- |
| Allgemeine Verbesserungen an der SDK der [Admin-Benutzeroberfläche](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/). | Größere Aktualisierung, Feedback | [18. November 2026](https://github.com/AdobeDocs/commerce-extensibility/pull/487) |
