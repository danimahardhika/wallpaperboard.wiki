This configuration is optional, but for future updates I think I'm going to add new configurations here.

## What is dashboard configuration?
Basically it provides some options, but it must be configured programmatically. Dashboard configuration available in release [1.7.0-b1](https://github.com/danimahardhika/wallpaperboard/releases/tag/1.7.0-b1) and above.

## How to configure it?
1. Open `WallpaperBoard.java` inside `apps\java\com.yourpackagename\applications\` then you will see something like this,
```java
import android.support.annotation.NonNull;

import com.dm.wallpaper.board.applications.WallpaperBoardApplication;
import com.dm.wallpaper.board.applications.WallpaperBoardConfiguration;

public class WallpaperBoard extends WallpaperBoardApplication {

    @NonNull
    @Override
    public WallpaperBoardConfiguration onInit() {
        WallpaperBoardConfiguration configuration = new WallpaperBoardConfiguration();

        /* Add your configurations here
         */
        return configuration;
    }
}
```

2. At the moment you are using default generated configuration, you can customize it based on your needs. These are available customization,
* `setNavigationIcon(WallpaperBoardConfiguration.NavigationIcon)` &#8594; Change navigation icon (top left)
* `setNavigationViewHeaderStyle(WallpaperBoardConfiguration.NavigationViewHeaderStyle)` &#8594; Change navigation drawer header style
* `setWallpapersGridStyle(WallpaperBoardConfiguration.GridStyle)` &#8594; Change wallpapers grid style, card of flat.
* `setShadowEnabled(boolean)` &#8594; Enable or disable shadow
* `setDashboardThemingEnabled(boolean)` &#8594; Enable or disable dashboard theme, if disabled user not be able to change dashboard theme from settings.
* `setCrashReportEnabled(boolean)` &#8594; Enable or disable crash report
* `setJsonStructure(JsonStructure)` &#8594; Use different json structure for cloud wallpapers, read [here](https://github.com/danimahardhika/wallpaperboard/wiki/Wallpaper-Json-Structure) for more info.
* `setLatestWallpapersDisplayMax(int)` &#8594; Set value for wallpapers count displayed in latest section
* `setHighQualityPreviewEnabled(boolean)` &#8594; Set default value for wallpaper preview quality, it can be changed from settings, default is low quality.
* `setAppLogoColor(int)` &#8594; Set app name text color on search bar
* `setCropWallpaperEnabledByDefault(boolean)` &#8594; Set default value for crop wallpaper, it can be changed from wallpaper settings, default is false.

3. You can add the configuration like this
```java
import android.support.annotation.NonNull;

import com.dm.wallpaper.board.applications.WallpaperBoardApplication;
import com.dm.wallpaper.board.applications.WallpaperBoardConfiguration;

public class WallpaperBoard extends WallpaperBoardApplication {

    @NonNull
    @Override
    public WallpaperBoardConfiguration onInit() {
        WallpaperBoardConfiguration configuration = new WallpaperBoardConfiguration();

        /* Add your configurations here
         */
        configuration.setNavigationIcon(WallpaperBoardConfiguration.NavigationIcon.STYLE_4);
        configuration.setNavigationViewHeaderStyle(WallpaperBoardConfiguration.NavigationViewHeader.MINI);
        configuration.setWallpapersGridStyle(WallpaperBoardConfiguration.GridStyle.FLAT);
        configuration.setDashboardThemingEnabled(false);
        return configuration;
    }
}
```