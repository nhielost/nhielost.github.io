---
title: Virtual Camera
layout: default
parent: All Actions
nav_order: 4
---

## Input Mode

### Virtual Camera Status

This input Action changes the virtual camera status of OBS Studio. The *Virtual Camera* button in OBS Studio will be updated accordingly.

The **Status** output Field controls what the virtual camera status will be set to. The virtual camera status will not be updated if it is already set to the **Status** output Field value (e.g. the stream will remain OFF if the **Status** output Field is set to OFF).

This function behaves exactly like if you had pressed the *Virtual Camera* button within OBS Studio. This means if your virtual camera configuration has errors, it will still have errors when using this plugin.
{: .note }

<br>

## Output Mode

### Virtual Camera Status Changed

This output Action occurs when the Virtual Camera status of OBS Studio changes.

The **Status** input Field controls what virtual camera status the output Action will listen for. For example, if the **Status** input Field is set to OFF, the output Action will only listen to *Virtual Camera Stop* events.