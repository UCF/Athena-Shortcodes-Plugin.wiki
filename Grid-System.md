Advanced positioning and layout of post content is possible using shortcodes for [the Athena Framework's grid system](https://ucf.github.io/Athena-Framework/layout/grid/#grid-system).  Keep in mind that nested grid systems are not supported due to limitations with the WordPress Shortcode API.

## Jump To Section:
- [\[container\]](#container)
- [\[row\]](#row)
- [\[col\]](#col)
- [Examples](#examples)

---

## [container]
Generates a container.

### Attributes
| Shortcode Attribute | Name           | Description                                                                                                                                                           | Default Value                                                                                      |
|---------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| type                | Container Type | Specify the type of container to use.  Standard, fixed-width containers are used by default.<br><br>Valid Options:<ul><li>container</li><li>container-fluid</li></ul> | `container` is applied if no option is specified                                                   |
| class               | CSS Classes    | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                           | `container` or `container-fluid` is always applied, depending on the value of the "type" attribute |
| style               | Inline Styles  | Any additional styles for the element.                                                                                                                                |                                                                                                    |

---

## [row]
Generates a row.

### Attributes
| Shortcode Attribute | Name            | Description                                                                                                 | Default Value           |
|---------------------|-----------------|-------------------------------------------------------------------------------------------------------------|-------------------------|
| no_gutters          | Disable gutters | When enabled, the generated row's child columns will not have left- or right-hand gutters.                  | false                   |
| class               | CSS Classes     | Separate each class with a single space. Refer to the Athena Framework documentation for available classes. | `row` is always applied |
| style               | Inline Styles   | Any additional styles for the element.                                                                      |                         |

---

## [col]
Generates a column.  Note that you _must_ provide at least one column size attribute for the column to render correctly; the shortcode does not provide a default column size.

### Attributes
| Shortcode Attribute                                                                                 | Name          | Description                                                                                                                                     | Default Value |
|-----------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| <ul><li>xs</li><li>sm</li><li>md</li><li>lg</li><li>xl</li></ul>                                    | Column Sizes  | The size of the column at the given breakpoint and up.<br><br>Valid options: <ul><li>any number between 1-12</li><li>auto</li><li>none</li></ul> |               |
| <ul><li>xs_offset</li><li>sm_offset</li><li>md_offset</li><li>lg_offset</li><li>xl_offset</li></ul> | Offsets       | The offset of the column (number of grid columns to skip) at the given breakpoint and up.                                                       |               |
| <ul><li>xs_push</li><li>sm_push</li><li>md_push</li><li>lg_push</li><li>xl_push</li></ul>           | Pushes        | Pushes the column the specified number of column widths at the given breakpoint and up.                                                         |               |
| <ul><li>xs_pull</li><li>sm_pull</li><li>md_pull</li><li>lg_pull</li><li>xl_pull</li></ul>           | Pulls         | Pulls the column the specified number of column widths at the given breakpoint and up.                                                          |               |
| class                                                                                               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                     |               |
| style                                                                                               | Inline Styles | Any additional styles for the element.                                                                                                          |               |


## Examples

TODO