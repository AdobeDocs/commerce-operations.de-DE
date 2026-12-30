---
title: 'ACSD-49013: E-Mail-Bestätigung nicht ins Website-Gebietsschema übersetzt'
description: Wenden Sie den ACSD-49013-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die E-Mail-Bestätigung beim Erstellen von Kunden, die die Massen-API verwenden, nicht in das Website-Gebietsschema übersetzt wird.
feature: Admin Workspace, Communications
role: Admin
exl-id: 1b0dc6aa-d5ee-4adf-882d-88f29a7eab34
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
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
source-wordcount: '382'
ht-degree: 0%
---
# ACSD-49013: E-Mail-Bestätigung nicht ins Website-Gebietsschema übersetzt

Mit dem Patch ACSD-49013 wird das Problem behoben, dass E-Mail-Bestätigungen beim Erstellen von Kunden, die die Massen-API verwenden, nicht in das Website-Gebietsschema übersetzt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 installiert ist. Die Patch-ID ist ACSD-49013. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die E-Mail-Bestätigung wird beim Erstellen von Kunden mit der Bulk-API nicht in das Website-Gebietsschema übersetzt.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie ein anderes Gebietsschema wie `de_DE`.
1. *RabbitMQ* konfigurieren.
1. Führen Sie `bin/magento setup:upgrade` aus, um die Warteschlangen in RabbitMQ zu installieren und das Sprachpaket einzurichten.
1. Erstellen Sie eine zusätzliche Website unter [!UICONTROL Admin] > **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**.
1. Definieren Sie das Gebietsschema dieser neuen Website als `de_DE` in [!UICONTROL Admin] > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Locale Options]**.
1. Führen Sie einen API-Aufruf aus, um mithilfe der Bulk-API ein Kundenkonto zu erstellen. Verwenden Sie die entsprechende `website_id`.

   `Endpoint: /rest/async/bulk/V1/customers`

   ```text
   [{
       "customer": {
       "email": "test@example.com",
       "firstname": "test",
       "lastname": "test",
       "website_id": 2
       },
       "password": "Passw0rd!"
   }]
   ```

1. `bin/magento queue:consumers:start async.operations.all --single-thread --max-messages=10` ausführen.
1. Sie können sehen, dass das Kundenkonto auf der angegebenen Website korrekt erstellt wurde.
1. Überprüfen Sie die für die Kundenregistrierung erhaltene E-Mail.

<u>Erwartete Ergebnisse</u>:

Da der Kunde auf einer bestimmten Website erstellt wird, wird die Registrierungs-E-Mail über das Gebietsschema dieser Website gesendet.

<u>Tatsächliche Ergebnisse</u>:

Der Kunde wird auf der angegebenen Website korrekt erstellt, die Registrierungs-E-Mail wird jedoch unter Verwendung des Standardgebietsschemas gesendet, wenn die Massen-API verwendet wird.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
