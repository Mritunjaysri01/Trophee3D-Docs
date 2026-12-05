# 📪 Campaign Management

TROPHÉE Unity SDK: Campaign Management

Once you've completed verification, manage and set up campaigns in your game using Trophée Studio (Placements tab).

<figure><img src="../.gitbook/assets/trophee_studio_placements_infographic.jpg" alt=""><figcaption></figcaption></figure>

1\. Open Trophée Studio and switch to the Placements tab.

2\. Browse Scene Placements in the left sidebar (Sync, Refresh, search bar, All / 2D / 3D / Sprite filter pills, and 2D / 3D / VIDEO badges).

3\. Choose Placement Type (2D Placement, 3D Placement, or Connected View Placement), Orientation (Landscape Mode / Portrait Mode), and optional settings (Use Sprite Renderer, Player Tag, Animate, Sound, Gratification Text).

4\. Click + Instantiate Placement to add the placement to your active scene.

5\. Select any placement in the sidebar to edit its Trophee2DCampaignManager, Trophee3DCampaignManager, or VastUI fields in the Inline Placement Inspector (with Select, Duplicate, Delete, and Sync ID / Regenerate).

<details>

<summary><strong>Step 1: Open Trophée Studio (Placements Tab)</strong></summary>

* After successful verification, click Open Placements → in the Credentials tab or switch to the Placements tab in the Trophée Studio header.
* Use the Left Sidebar (Scene Placements) to view and filter placements in your scene:
  * Includes Sync and Refresh buttons, a search bar, All / 2D / 3D / Sprite filter pills, and placement cards displaying 2D, 3D, or VIDEO (Connected View (VAST)) badges.

</details>

<details>

<summary><strong>Step 2: Create New Placement</strong></summary>

* **Placement Type**:
  * Select 2D Placement, 3D Placement, or Connected View Placement (with optional Use Sprite Renderer for 2D placements).
* **Orientation Mode**:
  * Choose between **Landscape Mode** or **Portrait Mode** depending on your game's layout.
* **Player Tag**:
  * Specify the player tag to target specific game entities for campaign interaction.
* **Additional Features**:
  * Toggle Animate and Sound for the placement.
* **Gratification Text**:
  * Enter a custom text to be displayed as part of the campaign’s gratification message.

</details>

<details>

<summary><strong>Step 3: Instantiate &#x26; Inspect Placements</strong></summary>

After configuring your settings, click + Instantiate Placement to add the placement to your active scene.

* Select any placement in the Scene Placements sidebar to edit its Trophee2DCampaignManager, Trophee3DCampaignManager, or VastUI fields in the Inline Placement Inspector, or use Select (in Hierarchy), Duplicate, Delete, and Sync ID (Regenerate).

</details>

<details>

<summary><strong>Step 4: Refresh &#x26; Sync Placements</strong></summary>

Use Refresh and Sync in the Scene Placements sidebar (and Regenerate next to Sync ID in the Inline Placement Inspector) to keep scene placements synchronized with the server.

</details>
