# 👉 Implementing Trophée Placeholder

### Trophée Placements:

1. **Auto Mode**: The script automatically enables itself when the scene is activated.
2. **Game Logic Mode**: Developers can manually control Trophee placement by enabling the `Allow Script Execution` option and invoking Trophee functions via the `TropheeManager` API.

#### Enabling Manual Control via Game Logic

To enable scripting control, check `Allow Script Execution` in the Trophee component settings and call the desired function programmatically:

```
void Start()
{
    TropheeManager.instance.InitializeTropheePlacement("CampaignUI", "Welcome Reward!", true, true, 0);
}
```

<figure><img src="../.gitbook/assets/trophee_sdk_auto_vs_game_logic_mode.jpg" alt=""><figcaption></figcaption></figure>
