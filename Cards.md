Because there are so many unique combinations of card styles and options, most of the individual supporting classes that make up [Athena's cards](https://ucf.github.io/Athena-Framework/components/card/) are translated into individual shortcodes.

## Jump To Section:
- [\[card\]](#card)
- [\[card-header\]](#card-header)
- [\[card-footer\]](#card-footer)
- [\[card-block\]](#card-block)
- [\[card-title\]](#card-title)
- [\[card-subtitle\]](#card-subtitle)
- [\[card-text\]](#card-text)
- [\[card-link\]](#card-link)
- [\[card-group\]](#card-group)
- [\[card-deck\]](#card-deck)
- [\[card-columns\]](#card-columns)
- [Examples](#examples)
- [Image caps](#image-caps)
- [Image overlays](#image-overlays)

---

## [card]
Generates an outer card wrapper element.

![](img/card-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                                              | Default Value            |
|---------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| element_type        | Element Type  | Specify the type of element to use for the card.<br><br>Valid options:<ul><li>div</li><li>figure</li><li>aside</li><li>section</li></ul> | div                      |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                              | `card` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                                                            |                          |
| style               | Inline Styles | Any additional styles for the element.                                                                                                   |                          |

---

## [card-header]
Generates a card header.

![](img/card-header-def.png)

### Attributes
| Shortcode Attribute | Name                   | Description                                                                                                                                                                       | Default Value                   |
|---------------------|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|
| element_type        | Element Type           | Specify the type of element to use for the card.<br><br>Valid options:<ul><li>div</li><li>header</li><li>h1</li><li>h2</li><li>h3</li><li>h4</li><li>h5</li><li>h6</li></ul>      | div                             |
| accordion_toggle    | Is an Accordion Toggle | If enabled, the card header will have role="tab" applied to it for accessibility purposes. Should only be enabled when the card header serves as a panel tab within an accordion. | false                           |
| class               | CSS Classes            | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                       | `card-header` is always applied |
| id                  | ID                     | ID attribute for the element. Must be unique.                                                                                                                                     |                                 |
| style               | Inline Styles          | Any additional styles for the element.                                                                                                                                            |                                 |

---

## [card-footer]
Generates a card footer.

![](img/card-footer-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                   |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|---------------------------------|
| element_type        | Element Type  | Specify the type of element to use for the card.<br><br>Valid options:<ul><li>div</li><li>footer</li></ul>  | div                             |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `card-footer` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                 |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                 |

---

## [card-block]
Generates an inner card block.

![](img/card-block-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                  |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `card-block` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                |

---

## [card-title]
Generates an inner card title.

![](img/card-title-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                                                                                      | Default Value                  |
|---------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| element_type        | Element Type  | Specify the type of element to use for the card title.<br><br>Valid options:<ul><li>div</li><li>span</li><li>h1</li><li>h2</li><li>h3</li><li>h4</li><li>h5</li><li>h6</li></ul> | div                            |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                      | `card-title` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                                                                                                    |                                |
| style               | Inline Styles | Any additional styles for the element.                                                                                                                                           |                                |

---

## [card-subtitle]
Generates an inner card subtitle.

![](img/card-subtitle-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                                 | Default Value                     |
|---------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| element_type        | Element Type  | Specify the type of element to use for the card subtitle.<br><br>Valid options:<ul><li>div</li><li>span</li><li>p</li></ul> | div                               |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                 | `card-subtitle` is always applied |
| style               | Inline Styles | Any additional styles for the element.                                                                                      |                                   |

---

## [card-text]
Generates inner card text.

![](img/card-text-def.png)

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                             | Default Value                 |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| element_type        | Element Type  | Specify the type of element to use for the card text.<br><br>Valid options:<ul><li>div</li><li>span</li><li>p</li></ul> | div                           |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.             | `card-text` is always applied |
| style               | Inline Styles | Any additional styles for the element.                                                                                  |                               |

---

## [card-link]
Generates an inner card link.

![](img/card-link-def.png)

### Attributes
| Shortcode Attribute | Name                           | Description                                                                                                                                                                                                                                                                    | Default Value                 |
|---------------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| href                | Link                           | URL for the link.                                                                                                                                                                                                                                                              |                               |
| rel                 | Link object relationship (rel) | The relationship between the link and target object. Separate each link type with a single space.                                                                                                                                                                              |                               |
| new_window          | New Window                     | Open link in a new window                                                                                                                                                                                                                                                      | false                         |
| class               | CSS Classes                    | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                                                                                                                    | `card-link` is always applied |
| id                  | ID                             | ID attribute for the element. Must be unique.                                                                                                                                                                                                                                  |                               |
| style               | Inline Styles                  | Any additional styles for the element.                                                                                                                                                                                                                                         |                               |
| data_toggle         | Data-Toggle                    | Type of toggling functionality the link should have. Use the [modal-toggle], [collapse-toggle], [popover] or [tooltip] shortcodes to create toggles for those components instead of the [card-link] shortcode.<br><br>Valid options: <ul><li>button</li><li>dropdown</li></ul> |                               |

---

## [card-group]
Wraps contents in a card group.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                  |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `card-group` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                |

---

## [card-deck]
Wraps contents in a card deck.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                 |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|-------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `card-deck` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                               |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                               |

---

## [card-columns]
Generates a wrapper element for a set of card columns.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                    |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|----------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `card-columns` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                  |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                  |

---

## Examples

![](img/card-1.png)

```
[card class="text-center w-50"]
[card-header]Featured[/card-header]
[card-block]
[card-title element_type="h3"]Special title treatment[/card-title]
[card-subtitle class="h5 mb-3"]And a fancy subtitle[/card-subtitle]
[card-text class="mb-3"]With supporting text below as a natural lead-in to additional content.[/card-text]
[card-link href="..."]Some link[/card-link]
[card-link href="..."]Another link[/card-link]
[/card-block]
[card-footer]2 days ago[/card-footer]
[/card]
```

![](img/card-2.png)

```
[card class="text-center w-50"]
[card-block]
I'm a simple card example!
[/card-block]
[/card]
```

---

## Image Caps

Currently, there are no unique shortcodes for inserting image caps within a card.  However, you can use WordPress's provided media insertion and editing tools to add an image and assign the appropriate CSS classes.

To apply the CSS classes needed for image caps:

1) After inserting the image into the page normally, click the image; a bubble should appear above it with some editing options.  Click the pencil icon ("Edit").

![](img/card-image-cap-def-1.png)

2) An "Image Details" modal should appear.  If the "Advanced Options" toggle isn't already expanded, expand it by clicking it.  In the "Image CSS Class" field, add any relevant classes (separate with a single space; don't use commas).  Refer to the [Athena Framework documentation](https://ucf.github.io/Athena-Framework/components/card/#images-1) for available CSS classes (remember that you can also add any utility classes here as well; you're not limited to just the image cap and overlay classes).  When finished, click the "Update" button.

![](img/card-image-cap-def-2.png)

Note that image caps using `<picture>` elements are not yet supported within the WYSIWYG editor.

---

## Image Overlays

Card image overlays can be accomplished using the [[\[media-background\] shortcode|Media Backgrounds]] and an extra class override on the outer `[card]` shortcode.

### Example (with image):

```
[card class="media-background-container"]
[media-background]
<img src="..." alt="...">
[/media-background]
[card-block]
Your card content here...
[/card-block]
[/card]
```

Note that image overlays using `<picture>` media backgrounds are not yet supported within the WYSIWYG editor.
