---
title: 'ACSD-65254: E-Mail-Benachrichtigung wird nach der Aktualisierung der Kunden-E-Mail über updateCustomerEmail [!DNL GraphQL]-Mutation nicht gesendet'
description: Wenden Sie den Patch ACSD-65254 an, um das Adobe Commerce-Problem zu beheben, bei dem E-Mail-Benachrichtigungen nicht an Kundinnen und Kunden gesendet wurden, nachdem sie ihre E-Mail-Adressen in ihren Konten mithilfe der Mutation updateCustomerEmail [!DNL GraphQL] erfolgreich aktualisiert haben.
feature: GraphQL, User Account
role: Admin, Developer
type: Troubleshooting
exl-id: a97daceb-98f6-4bb8-9847-692af700c0fd
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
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
source-wordcount: '313'
ht-degree: 0%
---
# ACSD-65254: E-Mail-Benachrichtigung wird nicht gesendet, nachdem die Kunden-E-Mail über `updateCustomerEmail` [!DNL GraphQL]-Mutation aktualisiert wurde

Mit dem Patch „ACSD-65254“ wird das Problem behoben, dass keine E-Mail-Benachrichtigungen an Kundinnen und Kunden gesendet wurden, nachdem ihre E-Mail-Adressen in ihren Konten mit der `updateCustomerEmail` [!DNL GraphQL]-Mutation aktualisiert wurden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 installiert ist. Die Patch-ID ist ACSD-65254. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

E-Mail-Benachrichtigungen wurden nach der Aktualisierung ihrer E-Mail-Adressen mit der `updateCustomerEmail` [!DNL GraphQL]-Mutation nicht an Kundinnen und Kunden gesendet.

<u>Schritte zur Reproduktion</u>:

1. Benutzer mithilfe der folgenden Mutation erstellen:

   ```graphql
   mutation {
       createCustomer(
           input: {
               firstname: "Test"
               lastname: "User"
               email: "test@test.com"
               password: "Admin@123"
               is_subscribed: true
           }
       ) {
           customer {
               created_at
           }
       }
   }
   ```

1. Generieren Sie ein Token für den zuvor erstellten Benutzer und verwenden Sie es als Bearer-Token:

   ```graphql
   mutation {
   generateCustomerToken(email: "test@test.com", password: "Admin@123") {
       token
   }
   }
   ```

1. Versuchen Sie, die E-Mail für den zuvor erstellten Benutzer mithilfe des zuletzt erstellten Bearer-Tokens zu aktualisieren:

   ```graphql
   mutation {
       updateCustomerEmail(email: "test+updated@test.com", password: "Admin@123") {
           customer {
               email
           }
       }
   }
   ```

<u>Erwartete Ergebnisse</u>:

Kunden sollten E-Mail-Benachrichtigungen erhalten, nachdem sie die E-Mail-Adressen in ihren Konten aktualisiert haben.

<u>Tatsächliche Ergebnisse</u>:

An die neue Adresse wird nur eine Abonnement-E-Mail gesendet. Die Bestätigungs-E-Mail für die E-Mail-Adressänderung wird nicht gesendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
