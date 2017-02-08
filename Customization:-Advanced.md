## 1. Dashboard Colors
Open `colors.xml` inside values folder.

## 2. Dashboard Font
Default font used is Roboto. If you want to change it, create folder inside `assets` folder named `fonts`. You will need 4 types of font for regular, medium, bold, and logo inside wallpapers section.
* `Font-Bold.ttf` &#8594; Bold font
* `Font-Medium.ttf` &#8594; Medium font
* `Font-Regular.ttf` &#8594; Default font
* `Font-Logo.ttf` &#8594; Font used for application name inside wallpapers section

Rename your font exactly same as font name provided above. Copy to `fonts` folder inside `assets` folder.
## 3. Splash Screen Text
Copy and paste this 
```xml 
<string name="splash_screen_title">Wallpaper Board</string>
``` 
to `dashboard_configurations.xml`. Replace "Wallpaper Board" with your own text. 
_<p>Here an example</p>_
```xml
<string name="splash_screen_title">My Own Text</string>
```

If you don't want to show it, just set to empty. 
```xml
<string name="splash_screen_title"></string>
```
