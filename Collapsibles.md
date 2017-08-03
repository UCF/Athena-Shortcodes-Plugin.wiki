[Athena's collapse component](https://ucf.github.io/Athena-Framework/components/collapse/) consists of two main parts: the collapsible chunk of content, and its toggle.  Additionally, accordions can be created by combining collapse shortcodes with [[cards|Cards]].

## Jump To Section:
- [\[collapse\]](#collapse)
- [\[collapse-toggle\]](#collapse-toggle)
- [\[accordion\]](#accordion)
- [Examples](#examples)

---

## [collapse]
Generates a collapsible element.

### Attributes
| Shortcode Attribute | Name             | Description                                                                                                                 | Default Value                |
|---------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------|------------------------------|
| element_type        | Element Type     | Specify the type of element to use.<br><br>Valid options:<ul><li>div</li><li>figure</li><li>aside</li><li>section</li></ul> | div                          |
| data_parent         | Parent Accordion | If this collapsible is part of an accordion, specify the ID of the parent accordion here. Include the "#", e.g. "#my-id".   |                              |
| class               | CSS Classes      | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                 | `collapse` is always applied |
| id                  | ID               | ID attribute for the element. Must be unique.                                                                               |                              |
| style               | Inline Styles    | Any additional styles for the element.                                                                                      |                              |

---

## [collapse-toggle]
Generates a toggle for a collapsible element.

### Attributes
| Shortcode Attribute | Name                   | Description                                                                                                                                         | Default Value |
|---------------------|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| element_type        | Element Type           | Specify the type of element to use.<br><br>Valid options:<ul><li>a</li><li>button</li></ul>                                                         | a             |
| class               | CSS Classes            | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                         |               |
| id                  | ID                     | ID attribute for the element. Must be unique.                                                                                                       |               |
| style               | Inline Styles          | Any additional styles for the element.                                                                                                              |               |
| target              | Target Collapse        | ID or class of the collapsible to open. Include the ID or class prefix, e.g. ".my-class" or "#my-id".                                               |               |
| is_expanded         | Is Expanded by Default | If enabled, the toggler will represent a collapsible component that is already expanded by default. In most cases, this box should remain disabled. | false         |

---

## [accordion]
Wraps a set of collapsibles within an accordion.

### Attributes
| Shortcode Attribute | Name          | Description                                                                                                                 | Default Value                 |
|---------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| element_type        | Element Type  | Specify the type of element to use.<br><br>Valid options:<ul><li>div</li><li>figure</li><li>aside</li><li>section</li></ul> | div                           |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                 | `accordion` is always applied |
| id                  | ID            | *Required*.  ID attribute for the element. Must be unique.                                                                  |                               |
| style               | Inline Styles | Any additional styles for the element.                                                                                      |                               |

---

## Examples

TODO