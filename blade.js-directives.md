## blade.js directives
### Today we will talk about blade.js directives.
***
### blade-app, blade-model, blade-init
The blade-app directive defines an app and is required. \
The blade-model directive works like AngularJS ng-model but the model cannot be an expression value like:
```html
<div id="app" blade-app>
  <input blade-model="random" />
</div>
<script>
$(
  var app = new blade.app(function() {
    $scopeData = {
      "random": Math.random()
    }
  }, "app");
)
</script>
```
The blade-init directive works like this:
```html
<div blade-app>
  <div blade-init="key='random';value='random.text'">
    {{random}}
  </div>
</div>
```html
***