To configure AET for your SiteSpect domain, open the following URL to copy the latest version of the script:
https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/tracking.min.js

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
<script>[Advanced-Event-Tracking-Script-Contents]</script>
</body>
```