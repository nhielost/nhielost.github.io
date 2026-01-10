---
title: Studio Mode
layout: default
parent: All Actions
nav_order: 6
---

## Input Mode

### Studio Mode Status

This input Action changes the Studio Mode status of OBS Studio. The *Studio Mode* button as well as the user interface in OBS Studio will be updated accordingly.

The **Status** output Field controls what the Studio Mode status will be set to. The Studio Mode status will not be updated if it is already set to the **Status** output Field value (e.g. Studio Mode will not be enabled if the **Status** output Field is set to OFF).

### Change Studio Mode Preview Scene

This input Action changes the Preview scene when Studio Mode is enabled.

The **Scene** output Field controls what scene the Preview will be set to.

This input Action will *ONLY* switch scenes when in Studio Mode. Use the [Switch Scene](./scenes) input Action to switch scenes normally.
{: .notice }

<br>

## Output Mode

### Studio Mode Status Changed

This output Action occurs when the Studio Mode status of OBS Studio changes.

The **Status** input Field controls what Studio Mode status the output Action will listen for. For example, if the **Status** input Field is set to OFF, the output Action will only listen to *Studio Mode Off* events.

### Studio Mode Preview Scene Changed

This output Action occurs when the Preview Scene is changed in Studio Mode.

The **Scene** output Field controls what Preview scene the output Action will listen for.

This output Action will *NOT* listen for scene switching outside of Studio Mode. Use the [Scene Switched](./scenes) output Action for this.
{: .notice }