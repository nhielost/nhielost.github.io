---
title: Profiles
layout: default
parent: All Actions
nav_order: 13
---

These Actions will not work while a stream/recording/etc. is active.
{: .notice }

## Input Mode

### Change Profiles

This input Action changes the Profile of OBS Studio.

The **Profile** output Field controls what the Profile will be set to.

<br>

## Output Mode

### Profile Changed

This output Action occurs when the current Profile of OBS Studio changes.

The **Profile** input Field controls what Profile this output Action will listen for.

In older versions of this plugin, there were output Actions for other aspects of Profile switching. These output Actions are no longer supported, and now generate [None](./none) output Actions.
{: .notice }