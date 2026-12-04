# New HUP Java Mikulás

A modern, JavaScript and HTML5 Canvas-based replacement
for the traditional HUP Christmas Java applet known as
the Java Mikulás.

Live demo: https://hup.hu/ (December 6–31 only)

## Background

The original `alcsnow.class` Java applet has been part of
HUP's Christmas tradition since the 2000s, displaying animated
snowfall over various Christmas-themed images.

With the removal of Java applet support from modern
web browsers, the original implementation became obsolete.

In December 2026, a new implementation was created by trey
with the assistance of ChatGPT, using JavaScript and HTML5 Canvas,
preserving the spirit of the original Java Mikulás while
introducing several new features.

## Features

- Animated snowfall using HTML5 Canvas.
- 60 snowflakes with varying sizes and falling speeds.
- Wind direction controlled by the horizontal mouse position.
- Random image selection on every page load.
- Three different Christmas images until December 24.
- Seven different Christmas images from December 25.
- Automatic Christmas countdown.
- Red "Boldog Karácsonyt!" (Merry Christmas!) greeting
  from December 25.
- Automatic year rollover.
- Entirely client-side implementation.
- No external JavaScript dependencies.
- No Java runtime required.
- No additional Drupal modules required.
- Independent of server-side and CDN caching.

## Comparison with the original Java applet

| Feature | Original Java Mikulás (`alcsnow.class`) | New HUP Java Mikulás |
| --- | --- | --- |
| Technology | Java Applet, AWT | JavaScript, HTML5 Canvas |
| Snowflake count | 100 by default | 60 |
| Snowflake size | 1 × 1 pixel | 0.8–3.2 pixels in diameter |
| Snowflake shape | Square | Circle |
| Frame rate | 12.5 FPS by default | Display refresh rate |
| Wind direction | Random | Mouse-controlled |
| Mouse interaction | No | Yes |
| Automatic image rotation | No | Yes |
| Automatic Christmas countdown | No | Yes |
| Modern browser support | No | Yes |
| External runtime | Java and browser plugin | None |

## Drupal installation

1. Create a custom Drupal block.
2. Select the "Full HTML" text format.
3. Switch to HTML source editing mode.
4. Paste the entire contents of `drupal-block.html`.
5. Save the block and place it in the desired region.

The text format must preserve inline JavaScript and
the HTML5 Canvas element. The Content Security Policy
(CSP) must also permit the script to execute.

The implementation is not Drupal-specific and can
be embedded into other websites as well.

## Customization

The following parameters can be modified directly
in the source code:

- Snowflake count.
- Snowflake size.
- Falling speed.
- Wind strength.
- Image dimensions.
- Image selection.
- Countdown and greeting text.
- Text colors.

The current implementation uses a 130 × 195 pixel
Canvas to render the snowfall animation.

## Performance

The animation runs entirely in the browser using
`requestAnimationFrame()`.

The small Canvas area and simple drawing operations
keep resource consumption low on modern hardware.

The snowfall animation itself generates no additional
network traffic and requires no server-side processing.

## Images

The Christmas images are currently hosted on HUP:

https://hup.hu/images/xmas/

The image files are not included in this repository.

When using this implementation on another website,
replace the image URLs with your own images for which
you have the appropriate usage rights.

## Design principles

- KISS (Keep It Simple, Stupid).
- Low resource consumption.
- No external dependencies.
- Easy deployment and maintenance.
- Reusable year after year.
- No unnecessary complexity.

## Author

trey (7r3y)

- HUP: https://hup.hu/
- Blog: https://r00t.hu/
- GitHub: https://github.com/7r3y

## AI disclosure

The JavaScript implementation and documentation were
created with the assistance of OpenAI ChatGPT.

Functional requirements, testing, fine-tuning and
production deployment were carried out by trey.

## License

Released under the [MIT License](LICENSE).

## License

Released under the [MIT License](LICENSE).
