---
title: Replay Buffers
layout: default
parent: All Actions
nav_order: 5
---

These Actions will only work if Replay Buffers are enabled in your configuration!
{: .notice }

## Input Mode

### Replay Buffer Status

This input Action changes the replay buffer status of OBS Studio.

The **Status** output Field controls what the replay buffer status will be set to. The replay buffer status will not be updated if it is already set to the **Status** output Field value (e.g. the replay buffer will not start if the **Status** output Field is set to OFF).

### Save Replay Buffer

This input Action saves a replay buffer if one exists, and does nothing otherwise.

<br>

## Output Mode

### Replay Buffer Status Changed

This output Action occurs when the replay buffer status of OBS Studio changes.

The **Status** input Field controls what replay buffer status the output Action will listen for. For example, if the **Status** input Field is set to OFF, the output Action will only listen to *Replay Buffer Stop* events.

In older versions of this plugin, there were output Actions for other aspects of the replay buffer status. These output Actions are no longer supported, and now generate [None](./none) output Actions.
{: .notice }

### Replay Buffer Saved

This output Action occurs when a replay buffer is saved to a file.