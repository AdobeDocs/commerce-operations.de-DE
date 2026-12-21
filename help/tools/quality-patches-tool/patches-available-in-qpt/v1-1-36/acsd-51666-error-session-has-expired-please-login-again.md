---
title: 'ACSD-51666: Fehler „Die Sitzung ist abgelaufen, bitte melden Sie sich erneut an.“ Nach der Anmeldung'
description: Wenden Sie den Patch ACSD-51666 an, um das Adobe Commerce-Problem zu beheben, bei dem der Fehler „Die Sitzung ist abgelaufen, bitte melden Sie sich erneut an.“ nach dem Anmeldeversuch auftritt.
feature: Customers
role: Admin, Developer
exl-id: 8968b314-6625-45fa-9733-20560cca7089
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 0%
---
# ACSD-51666: Fehler *Die Sitzung ist abgelaufen. Bitte erneut anmelden.* Nach der Anmeldung

Der Patch „ACSD-51666“ behebt das Problem, dass der Fehler *Die Sitzung abgelaufen ist. Melden Sie sich erneut an.* Tritt nach dem Anmeldeversuch auf. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.36 installiert ist. Die Patch-ID ist ACSD-51666. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Sie erhalten die Fehlermeldung *Die Sitzung ist abgelaufen. Melden Sie sich erneut an.* Beim Versuch, sich mit dem neuen Kennwort von einem Gerät aus anzumelden, nachdem das Kennwort auf einem anderen Gerät zurückgesetzt wurde. Dies geschieht nur, wenn auf der von einem benutzerdefinierten Modul hinzugefügten Seite eine zusätzliche Ajax-Anfrage vorhanden ist.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie ein benutzerdefiniertes Modul, das eine Ajax-Anfrage auf jeder Seite der Storefront hinzufügt.
1. Erstellen Sie ein neues Konto.
1. Melden Sie sich ab und gehen Sie zurück zur Anmeldeseite.
1. Öffnen Sie den Link *Kennwort vergessen* in einem anderen Browser und senden Sie die E-Mail *Kennwort zurücksetzen*.
1. Öffnen Sie die E-Mail zum Zurücksetzen des Kennworts im ersten Browser und legen Sie das neue Kennwort fest.
1. Versuchen Sie, sich im zweiten Browser anzumelden.

<u>Erwartete Ergebnisse</u>:

Sie können sich beim ersten Versuch erfolgreich anmelden.

<u>Tatsächliche Ergebnisse</u>:

* *Die Sitzung ist abgelaufen. Melden Sie sich erneut an.* Fehler.
* Sie sind nicht eingeloggt und werden nicht auf die Homepage weitergeleitet.
* Ihr zweiter Anmeldeversuch ist erfolgreich.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
