# 👉 Sync Trophée Placeholder

In Trophée Studio (Placements tab), you will find tools in the Scene Placements sidebar and Inline Placement Inspector that help you manage ad placements within your game. These tools are designed to enhance your workflow by giving you full control over placement visibility and synchronization. The Refresh button in the Scene Placements sidebar allows you to quickly discover and display all active placements from your current game scene inside the editor, while the Sync button ensures these placements are connected with the Trophee server (and Regenerate next to Sync ID in the Inline Placement Inspector lets you regenerate a placement’s Sync ID when needed).

By combining both, you can seamlessly manage placements, keep your editor updated, and allow Trophee to monitor and optimize monetization opportunities in real time.

#### **Refresh (Scene Placements)**

* **Function:** Scans your active game scene and identifies all available ad placements.
* **Purpose: Updates the Trophée Studio Scene Placements sidebar to display every placement currently active in the scene.**
* **Usage Scenario:**
  * When you add, remove, or modify placements in your game scene and want to see the latest list in the Scene Placements sidebar.
  * Ensures that you are always working with the most accurate and up-to-date set of placements.

***

#### **Sync (Scene Placements) & Sync ID (Regenerate)**

* **Function:** Syncs the placements from your game scene with the Trophee server.
* **Purpose:** Allows Trophee to monitor placement performance and optimize monetization opportunities for your game.
* **Usage Scenario:**
  * After creating or refreshing placements, click Sync in the Scene Placements sidebar so Trophee’s backend can dynamically select, deliver, and optimize campaigns (or use Regenerate next to Sync ID in the Inline Placement Inspector if you need to regenerate a placement ID).
  * Essential for enabling campaign tracking, performance insights, and real-time optimization.

***

⚡ **Workflow Recommendation:**

1. Click Refresh in the Scene Placements sidebar after making changes in your Unity scene.
2. Once the placements are confirmed in the Scene Placements sidebar, click Sync to push updates to Trophee’s server (or use Regenerate next to Sync ID in the Inline Placement Inspector if a placement ID needs to be regenerated).
