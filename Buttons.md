## Shortcodes

### [button]
Generates a [button](https://ucf.github.io/Athena-Framework/components/button/).

#### Attributes

| Shortcode Attribute | Name          | Description                                                                                                                                                                                                                                                                   | Default Value                                                                      |
|---------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| href                | Button Link   | URL for the button.  Note that all buttons generated with [button] are rendered as `<a>` tags, _not_ `<button>`s.                                                                                                                                                             |                                                                                    |
| new_window          | New Window    | Open link in a new window                                                                                                                                                                                                                                                     | false                                                                              |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                                                                                                                   | `.btn` is always applied; `.btn-primary` is added if no other classes are provided |
| id                  | ID            | ID attribute for the button. Must be unique.                                                                                                                                                                                                                                  |                                                                                    |
| style               | Inline Styles | Any additional styles for the button.                                                                                                                                                                                                                                         |                                                                                    |
| data_toggle         | Data-Toggle   | Type of toggling functionality the button should have. Use the [modal-toggle], [collapse-toggle], [popover] or [tooltip] shortcodes to create toggles for those components instead of the [button] shortcode.<br><br>Valid options: <ul><li>button</li><li>dropdown</li></ul> |                                                                                    |
| data_dismiss        | Data-Dismiss  | Parent component that should be dismissed/closed when the button is clicked.<br><br>Valid options: <ul><li>alert</li><li>modal</li></ul>                                                                                                                                      |                                                                                    |


## Examples

TODO
