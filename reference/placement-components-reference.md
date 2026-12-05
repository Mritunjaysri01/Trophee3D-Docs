# Placement Components Reference

This page documents the core placement component classes used to configure 2D, 3D, and fallback ad placements in Unity, as well as SDK debug logging.



### TropheeBaseCampaignManager



Base campaign component shared across Trophée placements. Configures placement identification, ad initialization behavior, and fallback ad delivery.



* TRO\_PlacementID (string): Unique placement identifier configured in the Trophée dashboard and Campaign Editor.
* fallbackAdType (FallbackAdType): Controls how fallback ads are selected when a primary campaign is unavailable. Available in both Hybrid and RewardedVideoFallback placement modes on Trophee2DCampaignManager and TropheeSpriteCampaignManager (in Hybrid mode: Game Commerce -> OpenRTB banner -> VAST/Rewarded Video fallback):
  * Automatic: Automatically selects the appropriate fallback ad channel.
  * VastVideoOnly: Uses only VAST video fallback ads.
  * RewardedVideoMediation: Uses rewarded video mediation (e.g., Google Mobile Ads) as fallback.
  * WaterfallBoth: Tries both VAST video and rewarded video mediation in waterfall order.
  * Disabled: Disables fallback ad playback.





#### Testing Helpers



SimulateUnfilledFallbackForTesting(string reason = "tester\_simulated\_unfilled"): Helper method on TropheeBaseCampaignManager that simulates an unfilled response during QA/testing so you can verify your fallbackAdType waterfall without waiting for a live unfilled ad.





### TropheeSpriteCampaignManager



Inherits from TropheeBaseCampaignManager to display 2D campaign creatives on Unity UI Image or SpriteRenderer targets.



* Binds downloaded 2D ad textures/sprites to the configured UI Image or world-space SpriteRenderer target.
* Supports interactive click/tap, CTA exploration, and gamified reward callbacks.





### Trophee3DCampaignManager



Inherits from TropheeBaseCampaignManager to load and display interactive 3D GLB/glTF campaign models in the scene.



* PlayerTag (string): Tag of the player GameObject used for proximity/trigger detection (e.g., "Player").
* UseTouch (bool): Enables touch/tap interaction on the 3D placement object.
* useURPShader (bool): Uses the Universal Render Pipeline shader (URPGLTFShader) when enabled, or the Built-in Standard GLTFShader when disabled.





### Debugging



To enable verbose SDK diagnostic logs in the Unity Console during development, set TropheeDebuggerSetting.EnableDebugLogs to true before initializing placements:



```
TropheeDebuggerSetting.EnableDebugLogs = true;
```
