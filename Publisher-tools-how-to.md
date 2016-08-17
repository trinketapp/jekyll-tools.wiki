Welcome!  This wiki page details how to incorporate Trinket publisher tools into any website.  This does not require a license if the content will be freely available.  Please [contact us](mailto:publishers@trinket.io) for a license if you plan on charging for or restricting access to this content.

## Overview

Trinket publisher tools is a lightweight service that takes code from inside an HTML comment and returns a trinket iframe containing that code, allowing publishers to create trinkets without touching our database.  We do this with a script that reads code from an HTML comment, sends all the relevant data to our servers by updating the `src` of an iframe, and then returns an iframe with everything your site visitors need to run and edit the code.

## Show Me Some Examples Already

OK, ok.  View source [here](https://trinket.io/publisher-tools) for some examples of publisher tools trinkets in action.

## How To: A Basic Python Trinket

Basically, you need to insert a version of the following script and iframe tag, followed by the code-to-be-trinketized in an HTML comment:

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('src','https://trinket.io/tools/1.0/jekyll/embed/python#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen></iframe><!--

print("your python code goes here")

-->
```

Github doesn't support displaying our embeds in-line but the code above will produce [this iframe](https://trinket.io/embed/python/4c3a0c36e8) when loaded on your page. Congrats! You've added trinket publisher tools to your website.

If you're the only one making publisher tools trinkets, you may have all that you need.  Just use the script above and insert the code you want to be interactive into the comment. Read the next section if you're supporting users or skip down for more trinket types and advanced options.

## Supporting users with Preprocessing or Templates

If you're supporting users who need to be able to create trinkets (or want some sugar for doing this yourself), you'll need to dynamically insert this script around the code. 

This can be particularly elegant if you use markdown on your site. If your website uses markdown for content, we recommend preprocessing the markdown (or extending your markdown parser to do the equivalent) when it encounters this syntax:

<pre>
```python.trinket
print("your python code goes here")
```
</pre>

To support other trinket types with this syntax, replace `python.trinket` with `html.trinket` to change trinket types (see also Other Trinket Types below).

This should be intuitive syntax for most markdown users since they just add `.trinket` to the language declaration that you probably already use to support syntax highlighting.

If your user content isn't in markdown or the solution above isn't for you, just collect the user's code then insert it in between the script and close comment tag via templates or however is most convenient in your app.

Another way to get fancy would be to adjust the iframe height based on user input or an automatic analysis of the length of the code.  Style points for sure, but you're on your own for that logic.

**Important Note:** The code inside the comment should be indented as you'd like it to display in the trinket.  If you're using a template to insert the code, make sure your `{{ include }}` tag is totally un-indented.  If you're using a pre-processor for markdown you probably won't need to do anything beyond ensuring extra indentation is not added.

## Supporting other trinket types

In addition to our basic Python trinkets, our publisher tools support HTML and Glowscript trinkets.  To utilize those, use the following versions of the script:

**HTML**

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('src','https://trinket.io/tools/1.0/jekyll/embed/html#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

<body>
  <p>This is your HTML Trinket.</p>
</body>
-->
```

**Glowscript**

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('src','https://trinket.io/tools/1.0/jekyll/embed/glowscript#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen></iframe><!--

# GlowScript 1.1 VPython

scene.caption.text("""Right button drag or Ctrl-drag to rotate "camera" to view scene.
Middle button or Alt-drag to drag up or down to zoom in or out.
  On a two-button mouse, middle is left + right.
Touch screen: pinch/extend to zoom, swipe or two-finger rotate.""")

side = 4.0
thk = 0.3
s2 = 2*side - thk
s3 = 2*side + thk

wallR = box (pos=vector( side, 0, 0), size=vector(thk, s2, s3),  color = color.red)
wallL = box (pos=vector(-side, 0, 0), size=vector(thk, s2, s3),  color = color.red)
wallB = box (pos=vector(0, -side, 0), size=vector(s3, thk, s3),  color = color.blue)
wallT = box (pos=vector(0,  side, 0), size=vector(s3, thk, s3),  color = color.blue)
wallBK = box(pos=vector(0, 0, -side), size=vector(s2, s2, thk), color = vector(0.7,0.7,0.7))

ball = sphere (color = color.green, radius = 0.4, make_trail=True, retain=200)
ball.mass = 1.0
ball.p = vector (-0.15, -0.23, +0.27)

side = side - thk*0.5 - ball.radius

dt = 0.3
while True:
  rate(200)
  ball.pos = ball.pos + (ball.p/ball.mass)*dt
  if not (side > ball.pos.x > -side):
    ball.p.x = -ball.p.x
  if not (side > ball.pos.y > -side):
    ball.p.y = -ball.p.y
  if not (side > ball.pos.z > -side):
    ball.p.z = -ball.p.z
-->
```

These versions simply utilize a slightly different API endpoint in the `src` to return the other trinket types.  The rest of the code is identical.

## Advanced: Query Strings

Trinkets are very flexible, and you can utilize query strings to further customize your visitors' experience. You can either pick one set of global settings and include this in all your publisher tools trinkets or include these dynamically with fancy logic (based, for instance, on user input in a visual editor or some custom markdown-like markup for users to tell your preprocessor/template which version of the script to use).  We use these on [trinket books](https://books.trinket.io) to allow authors to choose from console-style python trinkets and script-style python trinkets.

**All trinkets**

* `?start=result` - Automatically run the trinket when it loads

* `?outputOnly=true` - hide the code, displaying only the output. Default is to show code and output side by side.

* `?toggleCode=true` - display only the code or the output.  This is the responsive default when the iframe is narrow.

**Python trinkets only**

* `?runMode=console` - Run the trinket in console mode, providing an interactive prompt at the end, similar to running a script with `python -i`

* `?runOption=run` `?runOption=console` - limit the user's options to either normal runs or console runs only.  By default both are available via a dropdown

**Example URLs**

To try these out, replace the URL up to the `#` in the examples above with the URL (also up to but not including the `#` below. 

* `https://trinket.io/tools/1.0/jekyll/embed/python?toggleCode=true&runOption=console&runMode=console#...` A python trinket that lets users toggle between code and output, only allows Console runs, and starts in console run mode.
* `https://trinket.io/tools/1.0/jekyll/embed/html?start=result&outputOnly=true#...` A HTML trinket that only shows output, hiding the code, and runs when loaded.

## Advanced: Lazyloading

If you have many trinkets on a long page, it may be convenient to only load them as they scroll into view.  To do this, we recommend [lazysizes.js](https://cdnjs.com/libraries/lazysizes).  Lazysizes expects a `data-src` attribute on lazily loaded iframes and a special class, then loads the iframe when it scrolls into view.  

To do this, you'll need to include `lazysizes.min.js` on your page and modify the scripts above, replacing the `src` with `data-src` and add `class="lazyload"` to the iframe.  Here is an example of this setup with the Python example:

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('data-src','https://trinket.io/tools/1.0/jekyll/embed/python#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

print("your python code goes here")

-->
```

`lazysizes.js` should add `display: none` to the iframe, then remove this and set the iframe's `src` to the value of `data-src` when the user scrolls the iframe into view.  Depending on how and when you load lazysizes, you may also want to add `.lazyload { display: none }` to your CSS.  You can see an example of this in action in a chapter of our [trinket books](https://books.trinket.io/pfe/02-variables.html).

## Advanced: Multiple files

Trinket Publisher tools supports multiple files.  The syntax for this is below.

```html
<script type="text/javascript">(function(d,l,s,i,c){function n(e){e=e.nextSibling;return (!e||e.nodeType!=3)?e:n(e);};function r(f){/in/.test(d.readyState) ? setTimeout(function(){r(f);},9):f()};l=d.getElementsByTagName('script');s=l[l.length-1];r(function(){i=n(s),c=n(i);i.setAttribute('src','https://trinket.io/tools/1.0/jekyll/embed/html?start=result&toggleCode=true#code='+encodeURIComponent(c.nodeValue.replace(/^\s+|\s+$/g,'')));});})(document)</script><iframe width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" class="lazyload" allowfullscreen></iframe><!--

<body>
  <p>This is your auto-run HTML Trinket. Click the pencil icon to view the code, then press Run to view the output again.</p>
  <p>Here is a <a href="page.html">link</a> to another file in this trinket. You will see "page.html" in the source.</p>
</body>

----{page.html}----
<body>
  <p>Nice! A new file.  Click <a href="index.html">here</a> to return to index.html.</p>
</body>
-->
```

The key components of this are exactly four hyphens surrounding the filename: `----{filename.txt}----`.  This syntax is most commonly used to add css and js files to HTML trinkets, .py files to python trinkets, and text files to either type of trinket.  But it can add essentially any plaintext file type such as csv data files to a trinket.

## Thanks! Questions?

Our publisher tools technology helps make free coding education content more engaging for readers and more fun for authors.  It also helps us reach our target user base!  If you have any questions, don't hesitate to [get in touch](mailto:publishers@trinket.io).
