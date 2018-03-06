## [block-link]
Generates a basic link.  It exists as a means of working around WordPress's built-in content filters, which will typically apply undesirable formatting to Athena's components inside of links.

### Attributes

| Shortcode Attribute | Name                           | Description                                                                                       | Default Value |
|---------------------|--------------------------------|---------------------------------------------------------------------------------------------------|---------------|
| href                | Link location                  | URL for the link.                                                                                 |               |
| rel                 | Link object relationship (rel) | The relationship between the link and target object. Separate each link type with a single space. |               |
| new_window          | New Window                     | Open link in a new window                                                                         | false         |
| class               | CSS Classes                    | Classes to apply to the link. Separate each class with a single space.                            |               |
| id                  | ID                             | ID attribute for the link. Must be unique.                                                        |               |
| style               | Inline Styles                  | Any additional styles for the link.                                                               |               |

## Examples

```
[block-link href="https://www.ucf.edu/"]
Your content here...
[/block-link]
```
