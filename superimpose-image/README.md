# superimpose-image

Apply supplied text or artwork to a specific part of an existing image. The skill
locks all original pixels by default and supports one or several regions of any
shape. It asks one question at a time in English or in Cantonese or formal
written Chinese using Traditional Chinese characters, then waits for approval
before applying the edit.

## Install and use

Copy this `superimpose-image` folder into the skills directory your agent
reads. Attach the original image and any overlay material, then ask the agent
to use `superimpose-image`. You can mark the editable areas on a copy of the
original.

Example request

> Use superimpose-image. Put the supplied title at the top of the original.
> Ask me one question at a time if you need help locating its boundaries.

The skill uses the agent's existing tools. Applying the edit requires access
to the original file, precise compositing and masking, and the ability to compare
pixels in the saved output. The default output is a separate lossless image at
the original dimensions. The skill uses no credentials or bundled scripts.
