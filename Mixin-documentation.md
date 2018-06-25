Some of the more versatile mixins use [Sass maps](https://webdesign.tutsplus.com/tutorials/an-introduction-to-sass-maps-usage-and-examples--cms-22184). Maps are basically Sass's version of associative arrays. In this case, they make it possible to specify none, some, or all of the possible properties for a mixin, without having to worry about order.


## background-zoom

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

