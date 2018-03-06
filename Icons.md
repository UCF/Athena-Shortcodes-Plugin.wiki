## [icon]
Adds a span, classes and styles intended for font icons such as Font Awesome.

Note that neither this plugin nor the Athena Framework provide an icon set; this shortcode exists purely for convenience for sites that already include a webfont library in their themes.  It also ensures that semantically-appropriate markup is generated (`<span>`) and that the `aria-hidden` attribute is applied to it.

### Attributes

| Shortcode Attribute | Name          | Description                                                               | Default Value |
|---------------------|---------------|---------------------------------------------------------------------------|---------------|
| class               | CSS Classes   | Classes to apply to the element. Separate each class with a single space. |               |
| style               | Inline Styles | Any additional styles for the element.                                    |               |

## Examples

### Font Awesome icons (version 4.x)

`[icon class="fa fa-chevron-right"]`

`[icon class="fa fa-chevron-right text-primary"]`
