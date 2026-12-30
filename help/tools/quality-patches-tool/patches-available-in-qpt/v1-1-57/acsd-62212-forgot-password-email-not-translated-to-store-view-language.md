---
title: 'ACSD-62212: [!UICONTROL Forgot Password] E-Mail nicht in die Ansichtssprache des Speichers übersetzt'
description: Wenden Sie den Patch ACSD-62212 an, um das Adobe Commerce-Problem zu beheben, bei dem der Inhalt der *[!UICONTROL Forgot Password]* E-Mail nicht in die Sprache der Store-Ansicht übersetzt wird.
feature: GraphQL
role: Admin, Developer
exl-id: 29e6f2fa-574f-4ab1-82f5-88e1eb1de83e
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 0%
---
# ACSD-62212: *[!UICONTROL Forgot Password]* E-Mail nicht in die Ansichtssprache des Speichers übersetzt

Mit dem Patch „ACSD-62212“ wird das Problem behoben, dass der Inhalt der E-Mail *[!UICONTROL Forgot Password]* nicht in die Sprache der Store-Ansicht übersetzt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=de) 1.1.57 installiert ist. Die Patch-ID ist ACSD-62212. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Zurücksetzen des Kennworts über GraphQL in einer anderen Store-Ansicht als der registrierten entspricht der Link zum Zurücksetzen des Kennworts nicht der Store-Ansicht, von der aus er initiiert wurde.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine sekundäre Store-Ansicht unter dem *[!UICONTROL Main Website Store]*.
1. Wechseln Sie *[!UICONTROL Locale]* zu *[!UICONTROL French (France)]* im Bereich der sekundären Store-Ansicht.
1. Installieren Sie das französische Sprachpaket für Übersetzungen.
1. Kundenkonto erstellen.
1. Verwenden Sie die folgende GraphQL-Mutation mit der Kopfzeile *store* mit dem Code der sekundären Speicheransicht.

   ```graphql
   mutation {
       requestPasswordResetEmail(
           email: "test@gmail.com"
       )
   }
   ```

1. Überprüfen Sie die E-Mail.

<u>Erwartete Ergebnisse</u>:

* Die Sprache des Betreffs, des Links und des Inhalts der E-Mail stimmt mit dem Gebietsschema der Store-Ansicht überein.
* Die Anforderung zum Zurücksetzen des Kennworts wird von dem Store gesendet, in dem das Konto des Kunden tatsächlich registriert ist, unabhängig von der Store-Kopfzeile in der Anforderung.

<u>Tatsächliche Ergebnisse</u>:

In der E-Mail konnte Folgendes beobachtet werden:

* Der Link zum Zurücksetzen des Kennworts hat den Store-Code „default“.
* Das Thema ist auf Englisch.
* Der Inhalt ist auf Französisch.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
