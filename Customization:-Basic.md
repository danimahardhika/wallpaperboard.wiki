Files that you need to see:
<br>1. [`dashboard_configurations.xml`](https://github.com/danimahardhika/wallpaperboard/wiki/Customization:-Basic#1-dashboard-configurations)
<br>2. [`License.java`](https://github.com/danimahardhika/wallpaperboard/wiki/Customization:-Basic#2-license-checker-and-donation)

## 1. Dashboard Configurations
Open `dashboard_configurations.xml` inside values folder, there will be a lot of options to configure the dashboard.
#### Application Name
* `app_name` &#8594; Your application name

#### Theme
* `use_dark_theme` &#8594; `(true)` Use dark theme as default theme. `(false)` Use light theme as default theme.

#### Muzei Live Wallpaper
* `muzei_art_source_name` &#8594; Muzei Live Wallpaper art source name.
* `muzei_art_source_desc` &#8594; Muzei Live Wallpaper art source description.
* `muzei_color` &#8594; Muzei Live Wallpaper art source color.
* `ic_muzei_logo.png` &#8594; Muzei art source icon located in drawable-xxxhdpi folder. Replace it with your own icon.

#### Splash Screen
* `splash_screen_duration` &#8594; Duration of splash screen in milliseconds.
* `ic_splash_screen.png` &#8594; Splash screen icon located in `drawable-nodpi` folder. Replace it with your own icon.

#### Toolbar
* `toolbar_title` &#8594; Toolbar title inside wallpapers section.

#### Crash Report
* `dev_email` &#8594; Your email.
**NOTE:** If you want to use custom crash report (send to email), fill `dev_email` with your email. If you want to use default crash report (send to developer console), leave it to empty `<string name="dev_email"></string>`.

#### Wallpapers
* `wallpaper_json` &#8594; Wallpaper json link. You can see json example [here](https://raw.githubusercontent.com/danimahardhika/wallpaperboard/master/json%20example/wallpaper_sample.json).

**NOTE:** Your wallpaper format **SHOULD** be `*.jpeg` or `*.jpg`.

* `enable_wallpaper_download` &#8594; `(true)` User able to download wallpaper. `(false)` User not able to download wallpaper, but user still able to apply wallpaper from dashboard.
* `card_wallpaper_auto_generated_color` &#8594; `(true)` Wallpaper card background color will be generated automatically based on wallpaper vibrant color. `(false)` Wallpaper card background will remain white or dark grey depends on theme used, light or dark.
* `wallpaper_grid_preview_quality` &#8594; Set wallpapers grid preview image quality. Higher value means higher quality.

#### Navigation Drawer
* `navigation_view_header` &#8594; Navigation drawer header image, you can use color hex, drawable or image url. 
 * If you don't want to show image just set to empty `<string name="navigation_view_header"></string>`.
 * If you want to use solid color, you can put color hex `<string name="navigation_view_header">#F44336</string>`
* `navigation_view_header_height` &#8594; Navigation drawer header image height.
* `navigation_view_header_title` &#8594; Text on navigation drawer header. If you don't want to show text just set to empty `<string name="navigation_view_header_title"></string>`.
* `navigation_view_width` &#8594; Navigation drawer width, default is `300dp`.

#### About
* `about_image` &#8594; About header image, you can use color hex, drawable or image url.
 * If you don't want to show image just set to empty `<string name="about_image"></string>`.
 * If you want to use solid color, you can put color hex `<string name="about_image">#F44336</string>`.
* `about_image_height` &#8594; About image height, default is `120dp`.
* `about_profile_image` &#8594; Profile image on about header, you can use drawable or image url for profile image.
* `about_title` &#8594; Text below `about_profile_image`.
* `about_desc` &#8594; Text below `about_title`, support html formatting.
* `about_email_title` &#8594; Email text.
* `about_email` &#8594; Email address that will be used to contact developer from about. If you don't want to show email just set `about_email` to empty `<string name="about_email"></string>`.
* `about_link_1_title` &#8594; Link 1 text. Link 1 must be included.
* `about_link_1_url` &#8594; Link 1 url, you can set url freely, just put the url here.
* `about_link_2_title` &#8594; Link 2 text. Link 2 is optional.
* `about_link_2_url` &#8594; Link 2 url, you can set url freely, just put the url here. If you don't want to show link 2, just set `about_link_2_url` to empty `<string name="about_link_2_url"></string>`.
* `show_contributors_dialog` &#8594; Show contributors dialog, take a look inside `values/xml/contributors.xml` to add contributor.

#### Donation
* `enable_donation` &#8594; `(true)` Enable and show donation in navigation drawer. `(false)` Disable and hide donation in navigation drawer.

## 2. License Checker and Donation
**NOTE: IF YOU DISABLE LICENSE CHECKER AND DONATION JUST IGNORE THIS.** 
<br>But if you enable one of them, License Checker, Donation or both of them, you need to open `License.java` inside `licenses` package. 

* `private static final boolean ENABLE_LICENSE_CHECKER` &#8594; `(true)` Enable license checker. `(false)` Disable license checker.
* `private static final byte[] SALT` &#8594; Random bytes. For easy way you can go to this site <a href="https://www.random.org/strings/">www.random.org</a>. 
<br>1. Set generate **20** random strings. 
<br>2. Each string should be **2** character long. 
<br>3. Check **numeric digit (0-9)**. 
<br>4. Choose **each string should be unique**
<br>5. Get string
<p>_Here an example_</p>
```java
private static final byte[] SALT = new byte[] {
    66, 57, 94, 14, 05, 33, 22, 55, 10, 48, 90, 45, 40, 02, 36, 88, 76, 71, 86, 51
};
````
* `private static final String LICENSE_KEY` &#8594; You can get your license key from Google Developer Console. Open your app, choose **Services & APIs**, you will see your license key there.
<p>_Here an example_</p>
```java
private static final String LICENSE_KEY = "abvd$dsfb1235sdfb125...";
```
**NOTE:** You need to setup `SALT` and `LICENSE_KEY` if you enable **License Checker**. You need to setup only `LICENSE_KEY` if you disable **License Checker** and enable **Donation** or **Premium Request**.

* `private static final InAppBilling[] DONATION_PRODUCT` &#8594; Donation InApp Product Id.

**<p>More info about InApp-Purchase can be found [here](https://github.com/danimahardhika/candybar-library/wiki/InApp-Purchase).<p>**