# 👉 Getting set up

<details>

<summary>Step1: Setting Up Scene with Trophee Campaign</summary>

* **Add Trophée SDK to the Scene**:
  * Drag and drop the Trophée SDK package into your Unity scene.
  * Ensure all assets and resources are properly imported into the project.
* **Create a Campaign**:
  * From the Trophée interface, create a new ad campaign by selecting a placement option such as 2D or 3D.
  * Configure campaign-specific settings like animate , sound and the player tag.
* **Position Campaign Object**

</details>

<details>

<summary>Step 2: <strong>Attach the Trophee Manager to the GameObject</strong></summary>

Attach the TropheeManager component to a persistent GameObject in your scene, or open Window > Trophée Studio to verify credentials, instantiate placements, and sync your scene.

</details>

<details>

<summary>Step 3: Setting up Campaign initialization when allow scripting is enabled</summary>



When Allow Script Execution (Game Logic Mode) is enabled on a placement, initialize it from C# using TropheeManager.instance.InitializeTropheePlacement(placementId, text, animate, sound, rewardAmount).

</details>

<figure><img src="../.gitbook/assets/trophee_sdk_unity_quickstart.jpg" alt=""><figcaption></figcaption></figure>
