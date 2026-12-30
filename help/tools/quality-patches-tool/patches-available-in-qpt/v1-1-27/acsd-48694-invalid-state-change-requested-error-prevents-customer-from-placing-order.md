---
title: 'ACSD-48694: Fehler wegen ungültiger Statusänderung angefordert verhindert, dass der Kunde eine Bestellung aufgibt'
description: Wenden Sie den Patch ACSD-48694 an, um das Adobe Commerce-Problem zu beheben, bei dem der Fehler „Ungültige Statusänderung angefordert“ einen Kunden daran hindert, eine Bestellung aufzugeben.
feature: Admin Workspace, Orders
role: Admin
exl-id: 6b9fa474-1d9d-411d-bbca-ce7463cfeb0d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '418'
ht-degree: 0%
---
# ACSD-48694: *Ungültige Statusänderung angefordert* Fehler verhindert, dass der Kunde eine Bestellung aufgibt

Der Patch „ACSD-48694“ behebt das Problem, dass der Fehler *Ungültige Statusänderung angefordert* einen Kunden daran hindert, eine Bestellung aufzugeben. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 installiert ist. Die Patch-ID ist ACSD-48694. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.37-p4, 2.4.1 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Fehler *Ungültige Statusänderung angefordert* hindert einen Kunden daran, eine Bestellung aufzugeben.

<u>Schritte zur Reproduktion</u>:

1. Fügen Sie während der `/estimate-shipping-methods`-Anfrage eine leichte Verzögerung hinzu, indem Sie eine `sleep()`-Funktion bei `app/code/Magento/Quote/Model/GuestCart/GuestShippingMethodManagement.php::estimateByExtendedAddress()` einbeziehen, sodass die `/estimate-shipping-methods`-Anfrage nach dem `/shipping-information` abgeschlossen ist, wenn Sie während des Checkouts vom Versandschritt zum Zahlungsschritt wechseln.
1. Konfigurieren Sie die Sitzung für die Verwendung von [!DNL Redis] mit der Einstellung *disable_locking: 1*.
1. **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** öffnen und *[!UICONTROL Persistent Shopping Cart]* aktivieren.
1. Melden Sie sich als Kunde an und fügen Sie dem Warenkorb ein Produkt hinzu.
1. Lassen Sie die Kundensitzung ablaufen. Das persistente Cookie und der Warenkorb bleiben bestehen.
1. Gehen Sie nun zur Kasse, fügen Sie die Lieferadresse hinzu und navigieren Sie zum Abschnitt Zahlung .
1. Gehen Sie zurück zur Startseite oder zu einer anderen Seite und melden Sie sich mit dem Kundenkonto an.
1. Die Sitzung soll erneut ablaufen.
1. Gehen Sie nun direkt zur Kasse und navigieren Sie zum Schritt Zahlung .
1. Versuchen Sie, die Bestellung aufzugeben.

<u>Erwartete Ergebnisse</u>:

* Es liegt kein Fehler vor.
* Die Bestellung wurde erfolgreich aufgegeben und eine *Dankeseite* wird angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Der Fehler *Ungültige Statusänderung angefordert* wird angezeigt, aber die Bestellung wird aufgegeben.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
