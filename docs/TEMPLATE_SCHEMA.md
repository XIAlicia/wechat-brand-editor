# Template Schema Definition

## Section Types
- header: Represents the header section of the template.
- body: Represents the main body content of the template.
- footer: Represents the footer section of the template.

## Component Types
- text: A text component that displays a string.
- image: An image component that allows for the display of an image.
- button: A clickable button component that can perform actions.

## Locked Elements
These elements cannot be modified by the users:
- header
- footer

## Color Binding Syntax
Color binding allows the template to customize colors dynamically. Syntax follows:

```json
{
  "color": "{binding_name}"
}
```

## Example Templates

### Example 1
```json
{
  "sections": [
    {
      "type": "header",
      "components": [
        {"type": "text", "content": "Welcome to Our Service!"}
      ]
    },
    {
      "type": "body",
      "components": [
        {"type": "image", "src": "path/to/image.jpg"},
        {"type": "button", "label": "Get Started", "action": "start"}
      ]
    },
    {
      "type": "footer",
      "components": [
        {"type": "text", "content": "© 2026 Company Name"}
      ]
    }
  ]
}
```

### Example 2
```json
{
  "sections": [
    {
      "type": "header",
      "components": [
        {"type": "text", "content": "Today's Offer!"}
      ]
    },
    {
      "type": "body",
      "components": [
        {"type": "text", "content": "Check out our latest product!"},
        {"type": "button", "label": "Shop Now", "action": "shop"}
      ]
    },
    {
      "type": "footer",
      "components": [
        {"type": "text", "content": "Terms and Conditions apply"}
      ]
    }
  ]
}
```
