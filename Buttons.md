## Shortcodes

### [button]
Generates a [button](https://ucf.github.io/Athena-Framework/components/button/).

#### Attributes

| Shortcode Attribute | Name          | Description                                                                                                                                                                                                                                       | Default Value |
|---------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| href                | Button Link   | URL for the button.  Note that all buttons generated with [button] are rendered as `<a>` tags, _not_ `<button>`s.                                                                                                                                 |               |
| new_window          | New Window    | Open link in a new window                                                                                                                                                                                                                         | false         |
| class               | CSS Classes   | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                                                                                                                                       |               |
| id                  | ID            | ID attribute for the button. Must be unique.                                                                                                                                                                                                      |               |
| style               | Inline Styles | Any additional styles for the button.                                                                                                                                                                                                             |               |
| data_toggle         | Data-Toggle   | Type of toggling functionality the button should have. Use the [modal-toggle], [collapse-toggle], [popover] or [tooltip] shortcodes to create toggles for those components instead of the [button] shortcode.  Valid options: - button - dropdown |               |
| data_dismiss        | Data-Dismiss  | Parent component that should be dismissed/closed when the button is clicked.  Valid options: - alert - modal                                                                                                                                      |               |

## Examples

TODO
