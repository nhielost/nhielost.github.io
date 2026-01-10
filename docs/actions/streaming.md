---
title: Streaming
layout: default
parent: All Actions
nav_order: 2
---

## Input Mode

### Streaming Status

This input Action changes the streaming status of OBS Studio. The *Streaming* button in OBS Studio will be updated accordingly.

The **Status** output Field controls what the streaming status will be set to. The streaming status will not be updated if it is already set to the **Status** output Field value (e.g. the stream will remain OFF if the **Status** output Field is set to OFF).

This function behaves exactly like if you had pressed the *Streaming* button within OBS Studio. This means if your stream configuration has errors, it will still have errors when using this plugin.
{: .note }

<br>

## Output Mode

### Streaming Status Changed

This output Action occurs when the streaming status of OBS Studio changes.

The **Status** input Field controls what streaming status the output Action will listen for. For example, if the **Status** input Field is set to OFF, the output Action will only listen to *Stream Stop* events.

In older versions of this plugin, there were output Actions for other aspects of the streaming status. These output Actions are no longer supported, and now generate [None](./none) output Actions.
{: .notice }