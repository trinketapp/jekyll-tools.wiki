Welcome!  This wiki page details how to incorporate Trinket publisher tools into any website.  This does not require a license if the content will be freely available.  Please [contact us](mailto:publishers@trinket.io) for a license if you plan on charging for or restricting access to this content.

## Overview

Trinket publisher tools is a service that takes hashed code and returns a trinket iframe containing that code, allowing publishers to create trinkets without touching our database.  We do this with a script that reads code from an HTML comment, sends all the relevant data to our servers by updating the `src` of an iframe to contain the hashed code.

## How To

Basically, you need to insert a version of the following script before the code to be trinketized, followed by a closed comment:

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('data-src','https://trinket.io/tools/1.0/jekyll/embed/python#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

print("your python code goes here")

-->
```

Github doesn't support our embeds but the code above will produce [this iframe](https://trinket.io/embed/python/4c3a0c36e8) when loaded on your page. Congrats! You've added trinket to your website.

If you're creating a static site yourself, you may have all that you need.  Just use the script above and insert the code you want to be interactive into the comment. 

## Supporting users with Preprocessing or Templates

If you're supporting users who need to be able to create trinkets, you'll need to dynamically insert this script. If your website is built on a markdown proccessor, we recommend preprocessing the markdown (or extending your markdown parser to insert the trinket publisher tools script to produce the above script and comment when it encounters this markdown code:

~~~~~
```python.trinket
print("your python code goes here")
```
~~~~~

This should be intuitive for most markdown users since they just add `.trinket` to the language declaration that you probably already use to support syntax highlighting.

If your user content isn't in markdown or the solution above isn't for you, just collect the user's code then insert it in between the script and close comment tag via templates or however is most convenient in your app.

## Other trinket types

In addition to our basic Python trinkets, our publisher tools support HTML and Glowscript trinkets.  To utilize those, use the following versions of the script:

**HTML**

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('data-src','https://trinket.io/tools/1.0/jekyll/embed/html#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

<body>
  <p>This is your HTML Trinket.</p>
</body>
-->
```

**Glowscript**

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('data-src','https://trinket.io/tools/1.0/jekyll/embed/glowscript#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

<body>
  <p>This is your HTML Trinket.</p>
</body>
-->
```

## Advanced

Our urls support several query string parameters that you can add in between the language and anchor components.  You can either pick a set of global settings to include in all your publisher tools trinkets or include these dynamically with fancy logic.

All trinkets

* `?start=result` - Automatically run the trinket when it loads

* `?outputOnly=true` - hide the code, displaying only the output. Default is to show code and output side by side.

* `?toggleCode=true` - display only the code or the output.  This is the responsive default when the iframe is narrow.

Python trinkets 

* `?runMode=console` - Run the trinket in console mode, providing an interactive prompt at the end, similar to running a script with `python -i`

* `?runOption=run` `?runOption=console` - limit the user's options to either normal runs or console runs only.  By default both are available via a dropdown


**Example URLs**

* `https://trinket.io/tools/1.0/jekyll/embed/python?toggleCode=true&runOption=console&runMode=console#...` A python trinket that lets users toggle between code and output, only allows Console runs, and starts in console run mode.
* `https://trinket.io/tools/1.0/jekyll/embed/html?start=result&outputOnly=true#...` A HTML trinket that only shows output, hiding the code, and runs when loaded.

## Thanks! Questions?

Our publisher tools technology helps make free coding education content more engaging for readers and more fun for authors.  It also helps us reach our target user base!  If you have any questions

