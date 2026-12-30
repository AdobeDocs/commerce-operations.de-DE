---
title: 'MDVA-39305-V3: Anmeldeproblem mit aktiviertem [!DNL Google reCAPTCHA]'
description: Wenden Sie den MDVA-39305-V3-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem sich registrierte Kunden nicht anmelden können, wenn [!DNL Google reCAPTCHA] aktiviert ist. Dieser Patch behebt auch das Problem, dass ein Formular gesendet werden kann, bevor [!DNL Google reCAPTCHA] vollständig geladen ist. Außerdem wird der Fehler *Aufruf einer Memberfunktion isDisabled() auf null* behoben, wenn Blöcke an nicht standardmäßigen Stellen auf einer CMS-Seite verwendet werden.
feature: Console
role: Admin
exl-id: 63e880aa-9a2e-4c34-9ead-20bfc5204f2c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: c4af0798-d497-5e6b-8380-19812c26d00a
    internal-label: Console
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '434'
ht-degree: 0%
---
# MDVA-39305-V3: Anmeldeproblem mit aktiviertem [!DNL Google reCAPTCHA]

>[!NOTE]
>
>Dieser Patch ist eine Aktualisierung des Patches [MDVA-39305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-1/mdva-39305-login-issues-with-enabled-google-recaptcha.md).

Der Patch MDVA-39305-V3 behebt das Problem, dass sich registrierte Kundinnen und Kunden nicht anmelden können, wenn [!DNL Google reCAPTCHA] aktiviert ist. Dieser Patch behebt auch das Problem, dass ein Formular gesendet werden kann, bevor [!DNL Google reCAPTCHA] vollständig geladen ist. Außerdem wird der Fehler *Aufruf einer Memberfunktion isDisabled() auf null* behoben, wenn Blöcke an nicht standardmäßigen Stellen auf einer CMS-Seite verwendet werden.

Dieser Patch wurde in der Version [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) vom 1.1.48 hinzugefügt. In der Version QPT 1.1.58 wurde sie aktualisiert, um die neuen Adobe Commerce-Versionen 2.4.7 - 2.4.7-p4 einzuschließen. Die Patch-ID lautet MDVA-39305-V3. Beachten Sie, dass das Problem in den Adobe Commerce-Versionen 2.4.4, 2.4.5-p2 und 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4, 2.4.5-p2, 2.4.7

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p1 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Probleme

### Fall I

1. Registrierte Kunden können sich nicht mit dem aktivierten [!DNL Google reCAPTCHA] anmelden.
1. Ein Formular kann gesendet werden, bevor [!DNL Google reCAPTCHA] vollständig geladen ist.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Security]** > **[!DNL Google reCAPTCHA Storefront]** und aktivieren Sie ***[!DNL Google reCAPTCHA]***.
1. Zum Frontend gehen.
1. **[!UICONTROL Developer Tool Console]** im Browser öffnen.

<u>Erwartete Ergebnisse</u>:

Keine CSP-Warnungen in der Konsole.

<u>Tatsächliche Ergebnisse</u>:

CSP-Warnungen in der Konsole.

### Fall II

Der *Aufruf einer Memberfunktion isDisabled() auf null* wird ausgelöst, wenn Blöcke an nicht standardmäßigen Stellen auf einer CMS-Seite verwendet werden.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen statischen Block mit folgendem Inhalt:

   ```text
   {{block class="Magento\Newsletter\Block\Subscribe" name="home.form.subscribe"
   template="Magento_Newsletter::subscribe.phtml"}}
   ```

1. Einen statischen Block zu einer CMS-Seite hinzufügen von **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Pages]** > **[!UICONTROL Add/Edit CMS page]** > **[!UICONTROL Content]**.
1. Speichern Sie die Seite.

<u>Erwartete Ergebnisse</u>:

Die Seite wird fehlerfrei geladen.

<u>Tatsächliche Ergebnisse</u>:

Auf der Seite in der Storefront tritt ein 500-Fehler auf.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
