## Welcome to the wing.js/wing.css/blade.js tutorial! Here you will learn about blade.js, wing.js, and wing.css! 
### Both JS libraies are modern micro JS libraries/frameworks and wing.css is a CSS framework.  
***
### They can: run slideshows, hide/show elements, modify the DOM, create SPAs, initiate data, create tooltips, and much much more!

Basic Webpage:
```html
<!doctype html>
<html>
  <head>
    <!-- get wing.css stylesheet -->
    <link rel="stylesheet" href="wing.css" />
  </head>
  <body id="app">
    <!-- initiate an app, or the application will fail -->
    <div id="form" class="alert" data-blade-app>
      <form onsubmit="wing()">
        <label for="email">Email:</label>
        <input id="#email" type="email" blade-model="email" />
        <input type="image" src="submit.jpg" alt="submit" width="128px" height="128px" />
      </form>
      <!--{{data goes here}} are blade.js placeholders for data  -->
      {{email}}
      <!-- wing.css tooltip -->
      <div class="tooltip" style="display:none;">
        <div class="tooltip-text"><input blade-model="name" type="text" />
          <br />
          {{name}}
        </div>
      </div>
    </div>
    <!-- $scopeData object random example -->
    <p>Status: {{random}}</p>
    <!-- get wing.js and blade.js libraries -->
    <script src="wing.js"></script>
    <script src="blade.js"></script>
    <script>
      //define an app
      var app = new blade.app(/* define a controller function */ function() {
        if (isDefined(wing.findElements("form[onsubmit='wing()']"))) {
          wing.hide("#app");
          var 
          //create function "wing()"
          //define function wing()
          function wing() {
            var sdata = JSON.parse($scopeData);
            wing.CSS.applyStyle("[data-blade-app]", "opacity", sdata.random) 
          }
        }
        //create data to put in application with global object "$scopeData"
        $scopeData = {
          "random": Math.random()
        }
      }, /* Specify which id the data($scopeData, blade-model, blade-init) can be displayed in */ "app");
    </script>
  </body>
</html>
```