## Installation

1. Clone the project to your local drive.
1. Add the repo as a [CodeKit Framework](https://codekitapp.com/help/codekit-frameworks/).
1. Make sure the framework is active. It should be by default. If you run into trouble, though, open the CodeKit settings (gear icon) and go to "CodeKit Frameworks", under "Frameworks". There should be an item named "dynamic-design", and the box next to it should be checked.
1. At this point, you can import Dynamic Design into your project as though it's a local file: `@import "~dynamic-design";`
1. Configure Dynamic Design. **Still working on this**

----

## Usage
#### Sass maps
Dynamic Design mixins use [Sass maps](https://webdesign.tutsplus.com/tutorials/an-introduction-to-sass-maps-usage-and-examples--cms-22184) instead of the usual parameters. This is a much more flexible approach than a series of parameters:

* Options can be specified as needed, or left out entirely. Each Dynamic Design mixin includes its own defaults, so a mixin can be invoked without specifying any additional properties.
* Options can be added in the future without changing any already written code.


In practice, here's what that looks like:

```
// You can include an animation like this...
.animate-me {
    @include some-animation();
}

// Or, if you want to customize it, like this!

.animate-me {
    $settings: (
        duration: 3s,
        distance: 1em,
        opacity: 0.4,
    );

    @include some-animation($settings);
}
```

#### Configuring mixins

For each mixin, I've specified a whole set of options. To use one or all of them:

*1. Create a new Sass map.* To avoid conflicts, give it a name specific to what it's applied to: 

```
$header-anim-settings: (
);
```

*2. Add the options, one per line.*

```
$header-anim-settings: (
    duration: 3s,
    distance: 1em,
    opacity: 0.4,
);
```
