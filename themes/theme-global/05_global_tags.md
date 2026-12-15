# Tags

- :red_circle: IMPORTANT: Only the tags listed on this page are supported in templates. Others may be unavailable, or may change or be removed without notice. Using an unavailable one stops the page with an error.

## Standard Twig tags

The following standard Twig tags are available. See the [Twig documentation](https://twig.symfony.com/doc/1.x/tags/index.html) for how they work: `if`, `for`, `set`, `block`, `extends`, `include`, `import`, `from`, `macro`, `with`, `embed`, `spaceless`, `autoescape`.

Twig tests (for example `is defined`, `is empty`, `is even`, `same as`), operators (for example `in`, `~`, `??`, `starts with`) and the special functions `parent()`, `block()` and `attribute()` can also be used.

## jshrink

Using jshrink, you can minimize your JavaScript code, reducing the size of the source code and speeding up loading times.

### Usage
In the TPL file where JavaScript code is used, wrap your code between `{% jshrink %}` and `{% endjshrink %}` tags. The code between these tags will automatically be minified using jshrink.

### Example

<table>
<tr>
    <td>Code:</td>
    <td>Output:</td>
</tr>
<tr>
<td>

```twig
{% jshrink %}
    <script>
        function myFunction() {
            console.log('Hello');
            // JavaScript kód
        }
    </script>
{% endjshrink %}
```

</td>
<td>

```
<script>function myFunction(){console.log('Hello');}</script>
```

</td>
</tr>
</table>

---

## schema

The `{% schema %}` tag is a special tag used exclusively for Dynamic modules in templates.

For more information, refer to the [Dynamic modules](../theme-development-tools/02_theme_sections.md#using-schema-in-dynamic-modules) documentation.

