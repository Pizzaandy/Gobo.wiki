Add a `.goborc.json` file to the root of your project's directory to apply configuration settings to your entire project.

Example:

```json
{
    "width": 90,
    "tabWidth": 4,
    "useTabs": false
}
```

The following configuration options are available:

| Setting  | Default | Description |
| -------- | ------- | ----------- |
| `width`  | `90` | The line length that the formatter will wrap on. |
| `useTabs`  | `false`  | Whether to indent with tabs instead of spaces. |
| `tabWidth`  | `4`  | The number of spaces per indentation level (ignored if `useTabs = true`). |