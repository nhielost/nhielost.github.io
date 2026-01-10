---
title: Scenes
layout: default
parent: All Actions
nav_order: 7
---

## Input Mode

### Switch Scene

This input Action changes the current scene using the currently selected transition.

The **Scene** output Field controls which scene to switch to.

The **Use Studio Mode Preview** output Field determines whether to use the Preview scene in Studio Mode as an override to the **Scene** output Field. When enabled, this input Action will try to set the current scene as the Preview scene if possible, but will default to the **Scene** output Field.

### Take Screenshot

This input Action takes a screenshot of the current scene and saves it to a file specified by your configuration.

<br>

## Output Mode

### Scene Switched

This output Action occurs when the current scene changes.

The **Scene** input Field controls what scene this output Action will listen for. This output Action will only be fulfilled if the newly selected scene matches the **Scene** input Field.

### Screenshot Taken

This output Action occurs when OBS Studio takes a screenshot of the current scene.