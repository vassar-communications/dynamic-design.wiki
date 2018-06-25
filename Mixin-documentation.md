## background-zoom

Applied to an element, this sets a background image and hover state.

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

