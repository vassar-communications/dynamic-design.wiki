A well-animated site rarely relies on one single animation; the real power of an animated design comes from scheduling multiple animations. It's possible to do this manually with CSS's `animation-delay`, and all animation mixins include options to delay the animation. If you have a number of items you want to schedule, though—say, a grid of images that you want to show sequentially, or a specific order in which you want items to appear—trying to do this by applying an animation-delay to each item rapidly becomes un-fun. The following mixins make synchronizing multiple animated elements a little easier.

#### Contents
* [sequence()](#sequence)
* [order()](#order)

----

## sequence()

Sequence applies an animation sequentially to a set of items. This would be particularly useful for things like blog posts, photos in a grid, or nav items. [Codepen example](https://codepen.io/vassar/pen/ejyPLe).

#### Usage
Invoke `sequence()` in a child element with siblings, not a parent element or a child element with no siblings. `sequence()` uses `nth-child`, so it has to be invoked on an element where it can iterate across the other children.

So for a structure as follows, where you want each link to fade in sequentially, invoke `sequence()` on `li`, not `ul` or `a`.

```
<ul>
	<li>
		<a href="">Item 1</a>
	</li>
	<li>
		<a href="">Item 2</a>
	</li>
	<li>
		<a href="">Item 3</a>
	</li>
</ul>
```


```
.item {
	@include the-animation-youre-using();
	@include sequence();
}
```

#### Options

* `gap`: A duration of time specified in seconds. This is the amount of time between Item X animation's triggering and Item Y's animation triggering.
* `offset`: A duration of time specified in seconds. This delays the entire sequence.
* `max-items`: Unless you're trying to animate an unusually large number of items, you won't need to change this. sequence() can't actually know how many items there are, so it runs a loop that creates a set of `:nth-child` selectors. The default number created is twenty. If you're trying to animate 21 items, you'd need to set `max-items` to 21—otherwise you can leave it alone.

----

## order()

Order allows you to specify an exact order in which animations are triggered.

*Note:* Before you can use this, you need to add the `$DD_sequential-delay` variable to your `config` file and set it to something in seconds, say `0.4s`. `$DD_sequential-delay` determines the amount of time between the start of each animation. (The length of the actual animations don't count here—if an element's animation is longer than `$DD_sequential-delay`, the next animation will fire even if an element is still animating.)

#### Usage

```
.header {
	@include order(1);
}
.nav {
	@include order(2);
}
.content {
	@include order(3);
}
```