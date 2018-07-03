Some of the more versatile mixins use [Sass maps](https://webdesign.tutsplus.com/tutorials/an-introduction-to-sass-maps-usage-and-examples--cms-22184). Maps are basically Sass's version of associative arrays. In this case, they make it possible to specify none, some, or all of the possible properties for a mixin, without having to worry about order.

Mixins where most or all of the parameters are required use standard parameters.


## background-zoom($settings)

Applied to an element, this sets a background image and hover state. Invoke this in the main element selector itself, not the hover state—this mixin requires some pre-hover setup, and will generate its own hover state.

```
.tile {
	$zoom-settings: (
		fade-initial: 0.6,
		fade-hover: 0.3,
		direction: out,
		background-image: 'image.jpg',
		zoom: 1.1,
	);
	@include background-zoom($zoom-settings);
}
```
#### Options
* `background-image`: `[image URL]`. Path to the image
* `fade-initial`: `[0–1]`. Sets the initial image opacity
* `fade-hover`:  `[0–1]`. Sets the image opacity on hover (useful if text is being revealed that the image might interfere with)
* `direction`: `[out | in]`. Specifies if the image zooms in or out.
* `zoom`: `[1+]`. The amount by which the image zooms in. Should be an integer 1 or larger.

## slide-on-hover($distance, $direction)

This shifts an element a certain distance. Preferable to just using `translate()` because it includes a [jitter-bug fix](https://codepen.io/csilverman/post/fixing-the-jitter-bug).

```
.tile {
   @include slide-on-hover(0.42em, up);
}
```

#### Options
* `distance`: `3px, 0.4em, etc`. Distance specified in any unit.
* `direction`: `up, down, left, right`.
