* handlebars partials to use with draft (boolean) and publishDate (iso8601 string) property
* 404 redirect path default is '/404' or configured at metadata global.notFoundPage
```html
<script>
    var now = new Date();
    var draft = {{#if draft}} true{{else}} false{{/if}};
    var is404 = false;
    
    var demoUrl = document.createElement('a');
    demoUrl.href = '{{global.demoUrl}}';

    if (draft === true && 
        location.hostname !== 'localhost' && 
        location.hostname !== '127.0.0.1' && 
        location.hostname !== demoUrl.hostname) 
    {
        is404 = true;
    }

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

> Cách trên sinh ra js script trong website, sẽ ảnh hưởng trực tiếp tới users. Chúng ta có thể tối ưu để không sinh ra script bằng HandleBarJS

```html
{{#if draft}}
<script>
    var is404 = false;
    var demoUrl = document.createElement('a');
    demoUrl.href = '{{global.demoUrl}}';

    if (draft === true && 
        location.hostname !== 'localhost' && 
        location.hostname !== '127.0.0.1' && 
        location.hostname !== demoUrl.hostname) 
    {
        is404 = true;
    }

    if (is404) {
        var redirectPath = '{{global.notFoundPage}}';
        window.location.replace(redirectPath !== '' ? redirectPath : '/404');
    }
</script>
{{/if}}

{{#if publishDate}}
<script>
    var now = new Date();
    var is404 = false;
    var publishDate = new Date('{{publishDate}}');
    var isValidDate = !isNaN(publishDate.getTime());
    if (isValidDate && publishDate >= now)
        is404 = true;

    if (is404) {
        var redirectPath = '{{global.notFoundPage}}';
        window.location.replace(redirectPath !== '' ? redirectPath : '/404');
    }
</script>
{{/if}}

```
