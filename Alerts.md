## Jump To Section:
- [\[alert\]](#nav)
- [\[alert-heading\]](#alert-heading)
- [\[alert-link\]](#alert-link)
- [examples](#examples)

---

## [alert]
Generates an [alert](https://ucf.github.io/Athena-Framework/components/alerts/).

### Attributes

| Shortcode Attribute | Name                           | Description                                                                                                                             | Default Value                                                                        |
|---------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| class               | CSS Classes                    | Separate each class with a single space. Refer to the Athena Framework documentation for available classes.                             | `alert` is always applied. |
| id                  | ID                             | ID attribute for the alert. Must be unique.                                                                                             |                                                                                      |
| style               | Inline Styles                  | Any additional styles for the alert.                                                                                                    |                                                                                      |
| role_alert               | Role="alert"                  | Set to false by default for using Alerts decoratively. Setting this to true will add the semantic `role="alert"` attribute to the alert wrapper element.  | false                                                                                   |

---

## [alert-heading]
Wraps content in an Athena [alert heading](https://ucf.github.io/Athena-Framework/components/alerts/#additional-content) inside of a `[alert]`. This shortcode is optional.

### Attributes

| Shortcode Attribute | Name                           | Description                                                                                                                             | Default Value                                                                        |
|---------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| element_type               | Element Type                    | Specify the type of element to use for the alert heading. <br><br>Valid options:<ul><li>div</li><li>span</li><li>h1</li><li>h2</li><li>h3</li><li>h4</li><li>h5</li><li>h6</li></ul> | div |
| class               | CSS Classes                    | Separate each class with a single space.                    | `alert-heading` is always applied. |
| id                  | ID                             | ID attribute for the alert heading. Must be unique.                                                                                             |                                                                                      |
| style               | Inline Styles                  | Any additional styles for the alert heading.                                                                                                    |                                                                                      |

---

## [alert-link]
Generates a new link styled as an Athena [alert link](https://ucf.github.io/Athena-Framework/components/alerts/#additional-content) inside of a `[alert]`. This shortcode is optional.

### Attributes

| Shortcode Attribute | Name                           | Description                                                                                                                             | Default Value                                                                        |
|---------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| href                  | Link                             | URL for the link.                                                                                             |                                                                                      |
| rel                 | Link object relationship (rel) | The relationship between the link and target object. Separate each link type with a single space.                                                                                                                                                                              |                               |
| new_window          | New Window                     | Open link in a new window                                                                                                                                                                                                                                                      | false                         |
| class               | CSS Classes                    | Separate each class with a single space.                    | `alert-heading` is always applied. |
| id                  | ID                             | ID attribute for the alert heading. Must be unique.                                                                                             |                                                                                      |
| style               | Inline Styles                  | Any additional styles for the alert heading.                                                                                                    |                                                                                      |

---

## Examples

![](img/alert-success.png)

`[alert class="alert-success"]<strong>Well done!</strong> You successfully read this important alert message.[/alert]`

![](img/alert-info.png)

```
[alert class="alert-info"]
[alert-heading element_type="h4"]Heads up![/alert-heading]
This alert needs your attention, but it's not super important.
[/alert]
```

![](img/alert-warning.png)

```
[alert class="alert-warning"]
<strong>Warning!</strong>
Better check yourself, you're not looking too good. [alert-link href="https://www.ucf.edu/" new_window="true"]Try Again[/alert-link]
[/alert]
```

![](img/alert-danger.png)

```
[alert class="alert-danger" role_alert="true"]
[alert-heading element_type="h2"]Oh snap![/alert-heading]
Change a few things up and try submitting again.
[/alert]
```