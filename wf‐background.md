# wf-background

`wf-background` provides, as the name suggests, the background image. 

## Configuration options

### `image`

A path to an image or a directory. In the first case the image will be used as a static background. In the second case `wf-background` shows all the images in the directory and its subdirectories in a loop.

### `cycle_timeout`

Timeout for a single image if there are more than one image.

### `randomize`

Randomized the order of images.

### `fill_mode`

How wf-background should fill out the background. Recognised values : `stretch`, `fill_and_crop`, `preserve_aspect`. Defaults to `stretch`.