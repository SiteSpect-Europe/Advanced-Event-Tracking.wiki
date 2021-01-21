To configure AET for your SiteSpect domain, open the following URL to copy the latest version of the script:<br>
[https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js)

If you want all extra modules included (bubble fix, element in view, request listener, spa adapter), use this version:<br>
[https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js)

<hr>

After grabbing the script contents, create a global site variation with the following configuration:

Triggers: (any HTML content page)
* URL: ```/```
* Header Content-Type: ```text/html```

Search: 
```html
</body>
```

Replace: 
```html
<script>/* contents of aet.min.js / aet.combined.js */</script>
</body>
```