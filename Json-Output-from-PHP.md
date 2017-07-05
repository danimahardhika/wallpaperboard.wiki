With release [1.3.0](https://github.com/danimahardhika/wallpaperboard/releases/tag/1.3.0) and above, Wallpaper Board supports json output from php.

## How to configure it?
1. Make sure to learn about [dashboard configuration](https://github.com/danimahardhika/wallpaperboard/wiki/Dashboard-Configuration). Open `WallpaperBoard.java` inside `apps\java\com.yourpackagename\applications\`.
2. Use `setJsonStructure()` from `Configuration`.

_Here an example_

```java
import com.dm.wallpaper.board.utils.JsonStructure;

public class WallpaperBoard extends WallpaperBoardApplication {

    @Override
    public void onCreate() {
        Configuration configuration = new Configuration();
        
        configuration.setJsonStructure(
                new JsonStructure.Builder()
                        .jsonOutputUrl("https://www.mywebsite.com/wallpapers.php")
                    /* If you need to post some values, it's possible too */
                        .jsonOutputPost("tag", "value")
                        .jsonOutputPost("anotherTag", "anotherValue")
                        ...
                        .build());
        
        initApplication(configuration);
    }
}
```