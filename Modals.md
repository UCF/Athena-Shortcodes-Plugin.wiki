Because [Athena's modals](https://ucf.github.io/Athena-Framework/components/modal/) can be displayed with a variety of inner contents and display options, its inner components have been split into multiple shortcodes.  A unique [modal-toggle] shortcode is also available that is specifically for showing and hiding modals.

## Jump To Section:
- [\[modal\]](#modal)
- [\[modal-header\]](#modal-header)
- [\[modal-footer\]](#modal-footer)
- [\[modal-body\]](#modal-body)
- [\[modal-title\]](#modal-title)
- [\[modal-toggle\]](#modal-toggle)
- [Examples](#examples)

---

## [modal]
Generates wrapper markup for a modal.  Specifically, this generates the required `.modal`, `.modal-dialog`, and `.modal-content` wrapper elements for the modal.  Options for modifying CSS classes, ID, and inline styles are applied to the outer `.modal` element.

### Attributes
| Shortcode Attribute | Name               | Description                                                                                                                                                            | Default Value                  |
|---------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| labelledby          | Labelled By (ARIA) | ID of an element that provides label or title text for the modal. In most cases, this will be the ID of an inner [modal-title]. *Required for accessibility purposes*. |                                |
| size                | Modal Size         | Specify an optional size override for the modal.<br><br>Valid Options:<ul><li>modal-sm</li><li>modal-lg</li></ul>                                                      |                                |
| class               | CSS Classes        | Classes to apply to the outer modal div.  Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                  | `modal fade` is always applied |
| id                  | ID                 | *Required*.  ID attribute for the outer modal div. Must be unique.                                                                                                     |                                |
| style               | Inline Styles      | Any additional styles for the outer modal div.                                                                                                                         |                                |

---

## [modal-header]
Generates a header for a modal.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                    |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|----------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `modal-header` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                  |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                  |

---

## [modal-footer]
Generates a footer for a modal.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                    |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|----------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `modal-footer` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                  |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                  |

---

## [modal-body]
Generates inner body markup for a modal.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value                  |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `modal-body` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |                                |
| style               | Inline Styles | Any additional styles for the element.                                                                      |                                |

---

## [modal-title]
Generates a title for a modal.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                                                                                                      | Default Value                   |
|---------------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|
| element_type        | Element Type  | Specify the type of element to use for the modal title.<br><br>Valid options:<ul><li>div</li><li>span</li><li>h1</li><li>h2</li><li>h3</li><li>h4</li><li>h5</li><li>h6</li><li>strong</li></ul> | div                             |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                                      | `modal-title` is always applied |
| id                  | ID            | ID attribute for the element. Must be unique.                                                                                                                                                    |                                 |
| style               | Inline Styles | Any additional styles for the element.                                                                                                                                                           |                                 |

---

## [modal-toggle]
Generates a toggle for a modal.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                 | Default Value |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------|---------------|
| element_type        | Element Type  | Specify the type of element to use.<br><br>Valid options:<ul><li>a</li><li>button</li></ul>                 | a             |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. |               |
| id                  | ID            | ID attribute for the element. Must be unique.                                                               |               |
| style               | Inline Styles | Any additional styles for the element.                                                                      |               |
| target              | Target Modal  | ID or class of the modal to open. Include the ID or class prefix, e.g. ".my-class" or "#my-id".             |               |

---

## Examples

TODO