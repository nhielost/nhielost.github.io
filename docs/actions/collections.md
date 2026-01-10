---
title: Scene Collections
layout: default
parent: All Actions
nav_order: 14
---

## Input Mode

### Change Scene Collections

This input Action changes the Scene Collection of OBS Studio.

The **Scene Collection** output Field controls what the Scene Collection will be set to.

When changing Scene Collections, your scenes and sources will change as well (for obvious reasons). As such, any [Scenes](./scenes), [Scene Items](./sceneitems), [Sources](./sources), [Transitions](./transitions), and [Filters](./filters) Actions that reference objects from the former Scene Collection will stop functioning until it is switched back.
{: .note }

<br>

## Output Mode

### Scene Collection Changed

This output Action occurs when the current Scene Collection of OBS Studio changes.

The **Scene Collection** input Field controls what Scene Collection this output Action will listen for.

In older versions of this plugin, there were output Actions for other aspects of Scene Collection switching. These output Actions are no longer supported, and now generate [None](./none) output Actions.
{: .notice }