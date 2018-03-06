TODO description

## Jump To Section:
- [\[nav\]](#nav)
- [\[nav-item\]](#nav-item)
- [\[nav-link\]](#nav-link)
- [\[tab-content\]](#tab-content)
- [\[tab-pane\]](#tab-pane)
- [Examples](#examples)

---

## [nav]
Generates a generic nav.

### Attributes
| Shortcode Attribute | Name               | Description                                                                                                                           | Default Value           |
|---------------------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| element_type        | Element Type       | Specify the type of element to use.<br><br>Valid options:<ul><li>ul</li><li>nav</li><li>div</li></ul>                                 | ul                      |
| class               | CSS Classes        | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                           | `nav` is always applied |
| style               | Inline Styles      | Any additional styles for the element.                                                                                                |                         |
| tablist             | Controls Tab Panes | Enable this option if the nav contains links that toggle tab panes when clicked. Applies role="tablist" to the generated nav element. | false                   |

---

## [nav-item]
Generates a nav item.  Depending on the "element_type" attribute selected for the parent [nav] and its inner items, this shortcode may be optional.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|------------------------------|
| element_type        | Element Type  | Specify the type of element to use.<br><br>Valid options:<ul><li>li</li><li>div</li></ul>                   | li                           |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `nav-item` is always applied |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                              |

---

## [nav-link]
Generates a nav link.

### Attributes
| Shortcode Attribute | Name                           | Description                                                                                                                        | Default Value                |
|---------------------|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| href                | Nav Link                       | URL for the link.                                                                                                                  |                              |
| rel                 | Link object relationship (rel) | The relationship between the link and target object. Separate each link type with a single space.                                  |                              |
| new_window          | New Window                     | Open link in a new window                                                                                                          | false                        |
| class               | CSS Classes                    | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                        | `nav-link` is always applied |
| id                  | ID                             | ID attribute for the element. Must be unique.                                                                                      |                              |
| style               | Inline Styles                  | Any additional styles for the element.                                                                                             |                              |
| data_toggle         | Data-Toggle                    | Type of toggling functionality the nav link should have.<br><br>Valid options: <ul><li>pill</li><li>tab</li><li>dropdown</li></ul> |                              |

---

## [tab-content]
TODO

### Attributes
TODO

---

## [tab-pane]
TODO

### Attributes
TODO

---

## Examples

TODO
