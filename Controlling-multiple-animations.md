A well-animated site rarely relies on one single animation; the real power of an animated design comes from scheduling multiple animations. It's possible to do this manually with CSS's `animation-delay`, and all animation mixins include options to delay the animation. If you have a number of items you want to schedule, though—say, a grid of images that you want to show sequentially, or a specific order in which you want items to appear—trying to do this by applying an animation-delay to each item rapidly becomes un-fun. The following mixins make synchronizing multiple animated elements a little easier.

## sequence()

Sequence applies an animation sequentially to a set of items. [Codepen example](https://codepen.io/vassar/pen/ejyPLe)

#### Usage
Invoke `sequence()` in the selector for the items to be sequenced, not the element containing the items.

```
.item {
	@include the-animation-youre-using();
	@include sequence();
}
```