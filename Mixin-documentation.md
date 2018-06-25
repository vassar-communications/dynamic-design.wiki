## background-zoom

Applied to an element, this sets a background image and hover state.

```
  .tile {
    $zoom-settings: (
      fade-initial: 0.6,
      fade-hover: 0.3,
      direction: out,
      background-image: 'https://images.unsplash.com/photo-1529895868029-474dbfed6864?ixlib=rb-0.3.5&ixid=eyJhcHBfaWQiOjEyMDd9&s=731fcd8071b19af9c0237629108d1767&auto=format&fit=crop&w=800&q=60',
      zoom: 1.1,
    );
    @include background-zoom($zoom-settings);
  }
```
