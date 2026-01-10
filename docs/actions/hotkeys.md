---
title: Hotkeys
layout: default
parent: All Actions
nav_order: 12
---

## Input Mode

### Activate Predefined Hotkey

This input Action activates an OBS Studio hotkey as if the hotkey combination were actually pressed. This works well for OBS Studio settings that are not integrated into the plugin natively.

Although hotkeys can produce similar results to other input Actions (such as streaming and recording hotkeys), it is recommended to use those input Actions rather than use their hotkey. Hotkeys are inherently slower and can cause issues with cross-program focus, so be careful when using them for these purposes.
{: .caution }

The **Group** output Field controls what group of hotkeys this input Action will use. Hotkey groups are defined by OBS Studio.

The **Hotkey** output Field controls what hotkey to activate. Hotkeys will come from a list provided by the hotkey group.

This input Action is still great for interacting with other OBS Studio plugins that introduce hotkeys!
{: .tip }

<br>

## Output Mode

### Hotkey Activated

This output Action occurs when an OBS Studio hotkey has been activated.

The **Group** input Field controls what group of hotkeys this output Action will use. Hotkey groups are defined by OBS Studio.

The **Hotkey** input Field controls what hotkey to listen for. Hotkeys will come from a list provided by the hotkey group.

This output Action is **EXPERIMENTAL**, and may not work 100% of the time. Additionally, this output Action may cause issues with existing hotkeys if used excessively.
{: .caution }
