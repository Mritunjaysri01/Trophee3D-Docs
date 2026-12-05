---
description: 'TROPHÉE Unity SDK: Verification Process'
---

# 📎 Verification

This guide outlines the steps for verifying your credentials using the TROPHÉE Unity SDK.

<figure><img src="../.gitbook/assets/trophee_studio_credentials_infographic.jpg" alt=""><figcaption></figcaption></figure>



<details>

<summary>Step 1: Open Trophée Studio (Credentials Tab)</summary>

* In Unity, navigate to the top menu bar.
* Click on the Trophée tab.
* From the dropdown menu, open Trophée Studio and select the Credentials tab.
* The header also displays the live verification status pill alongside Dashboard and Docs quick-access buttons.

</details>

<details>

<summary><strong>Step 2: Enter &#x26; Verify Credentials</strong></summary>

* Under SDK Authentication, enter your Publisher ID and Game ID from the Trophée dashboard (with Hide / Copy toggles; saved to Assets/TropheeSDK/Runtime/Resources/SecurityTokenHolder.asset).
  * **Publisher ID**: Your unique identifier provided by TROPHÉE.
  * **Game ID**: The unique ID of the game you are integrating with TROPHÉE.
* Click Verify Credentials (or Re-verify Credentials) to validate via SecurityTokenManager.ValidateCredentials().

</details>

<details>

<summary><strong>Step 3: Successful Verification</strong></summary>

* Upon successful verification, the top-right status pill changes to Verified and the confirmation banner displays "Account verified. You can create, edit, and sync placements."
* Scene placement creation, inline editing, and server sync features are now unlocked.

</details>

<details>

<summary><strong>Step 4: Open Placements</strong></summary>

* Click Open Placements → (or switch to the Placements tab in the Trophée Studio header).
* From the Placements tab, you can instantiate, inspect, and sync your 2D, 3D, and Connected View placements.

</details>

<br>
