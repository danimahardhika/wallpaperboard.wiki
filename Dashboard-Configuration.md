This configuration is optional, but for future updates I think I'm going to add new configurations here.

## What is dashboard configuration?
Basically it provides some options, but it must be configured programmatically. Dashboard configuration only available in release [1.3.0](https://github.com/danimahardhika/wallpaperboard/releases/tag/1.3.0) and above.

## How to configure it?
1. Open `WallpaperBoard.java` inside `apps\java\com.yourpackagename\applications\` then you will see something like this,
```java
public class WallpaperBoard extends WallpaperBoardApplication {

    @Override
    public void onCreate() {
        initApplication();
    }
}
```
2. Declare the configuration class and pass it to `initApplication()`
```java
public class WallpaperBoard extends WallpaperBoardApplication {

    @Override
    public void onCreate() {
        Configuration configuration = new Configuration();
        initApplication(configuration);
    }
}
```
3. At the moment you are using default generated configuration, you can customize it based on your needs. These are available customization,
* `setNavigationIcon(NavigationIcon)` &#8594; Change navigation icon (top left)
* `setNavigationViewHeaderStyle(NavigationViewHeaderStyle)` &#8594; Change navigation drawer header style
* `setWallpapersGridStyle(GridStyle)` &#8594; Change wallpapers grid style, card of flat.
* `setShadowEnabled(boolean)` &#8594; Enable or disable shadow
* `setDashboardThemingEnabled(boolean)` &#8594; Enable or disable dashboard theme, if disabled user not be able to change dashboard theme from settings.
* `setWallpaperGridPreviewQUality(int)` &#8594; Set wallpaper grid thumbnail preview quality
* `setCrashReportEnabled(boolean)` &#8594; Enable or disable crash report
* `setJsonStructure(JsonStructure)` &#8594; Use different json structure for cloud wallpapers, read [here](https://github.com/danimahardhika/wallpaperboard/wiki/Wallpaper-Json-Structure) for more info.

## What is default configuration?
By calling
```java
Configuration configuration = new Configuration();
```
It's the same as
```java
Configuration configuration = new Configuration();

configuration.setNavigationIcon(NavigationIcon.DEFAULT);
configuration.setNavigationViewHeaderStyle(NavigationViewHeader.NORMAL);
configuration.setWallpapersGridStyle(GridStyle.FLAT);
configuration.setShadowEnabled(true);
configuration.setDashboardThemingEnabled(true);
configuration.setWallpaperGridPreviewQuality(4);
configuration.setCrashReportEnabled(true);
```
So if you are not going to change the default configuration, you don't need to add it.

## Still confused?
Here a sample configuration
```java
public class WallpaperBoard extends WallpaperBoardApplication {

    @Override
    public void onCreate() {
        Configuration configuration = new Configuration();
        
        configuration.setNavigationIcon(NavigationIcon.STYLE_4);
        configuration.setNavigationViewHeaderStyle(NavigationViewHeader.MINI);
        configuration.setDashboardThemingEnabled(false);
        configuration.setWallpapersGridStyle(GridStyle.CARD);

        initApplication(configuration);
    }
}
```
