# WeChat HTML/CSS Compatibility

This document outlines the compatibility of HTML and CSS in the WeChat environment, detailing limitations, supported elements, best practices, and procedures to ensure optimal performance in the WeChat editor.

## WeChat Editor Limitations and Constraints
- Only certain HTML elements and CSS properties are supported. 
- Custom JavaScript or external scripts are not permitted.
- Complex animations and certain CSS features may not render correctly.

## Supported HTML Elements
- `<div>`
- `<span>`
- `<p>`
- `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>`
- `<img>`
- `<a>`
- `<ul>`, `<ol>`, `<li>`

## Supported CSS Properties
### Layout
- `display`
- `margin`
- `padding`
- `width` / `height`

### Colors
- `color`
- `background-color`

### Fonts
- `font-family`
- `font-size`

### Sizing
- `max-width`
- `min-height`

## Unsupported Features
- JavaScript code execution
- External scripts and stylesheets
- Certain animations (like `@keyframes`)

## Image Handling Requirements
- Images must be hosted on secure (HTTPS) servers.
- Recommended image formats include JPEG, PNG, and GIF.

## Font Recommendations
- Use standard system fonts like Arial, Helvetica, or sans-serif to ensure compatibility.

## Layout Best Practices
- Keep designs simple and avoid complex nested structures.
- Use flexible layouts that adapt to various screen sizes.

## Testing Procedures in Actual WeChat Editor
- Always test the document by creating a WeChat article and previewing it within the WeChat app.
- Look for discrepancies in rendering between the editor and the actual app.

## Workarounds for Common Issues
- If a feature is unsupported, consider using a similar alternative.
- For layout issues, employ simple flex or grid systems supported by the WeChat editor.

## Export Format Specifications
- Ensure the export format is compatible with standard HTML/CSS.
- Verify correct encoding (UTF-8) to avoid character issues.