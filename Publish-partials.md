* handlebars partials to use with draft (boolean) and publishDate (iso8601 string) property
* 404 redirect path default is '/404' or configured at metadata global.notFoundPage
```html
<script>
    var now = new Date();
    var draft = {{#if draft}} true{{else}} false{{/if}};
    var is404 = false;
    if (draft === true && location.hostname !== 'localhost' && location.hostname !== '127.0.0.1')
        is404 = true;

    var publishDate = new Date('{{publishDate}}');
    var isValidDate = !isNaN(publishDate.getTime());
    if (isValidDate && publishDate >= now)
        is404 = true;

    if (is404) {
        var redirectPath = '{{global.notFoundPage}}';
        window.location.replace(redirectPath !== '' ? redirectPath : '/404');
    }
</script>

```