## Under the hood

Modules utilizes [ScrollReveal](https://scrollrevealjs.org/) for its animations.
Each module animation settings are stored in the `data-animation` attribute and in page load the theme iterates to all modules that have animation enabled. This will activate the module animation accordingly.

## Animation options

**Desktop** - enables/disables animations on desktop browsers.

**Mobile** - enables/disables animations on mobile browsers.

**Reset** - enables/disables elements returning to their initialized position when they leave the viewport. When true elements reveal each time they enter the viewport instead of once.

**Delay** - is the time before reveal animations begin. Animations triggered by reset will never use delay.

**Distance** - controls how far elements move when revealed.

**Duration** - controls how long animations take to complete.

**Opacity** - specifies the opacity they have prior to being revealed.

There is no option to control the final opacity. In other words, your reveal animations will transition from your opacity to their computed opacity—the value dictated by your CSS (and/or other JavaScript libraries) at the time reveal() was called.

If the value passed to opacity happens to be the same as the element’s computed opacity, ScrollReveal does not generate opacity styles (because there would be no visible impact).

**Origin** - specifies what direction elements come from when revealed.

**Scale** - specifies the size of elements have prior to being revealed.