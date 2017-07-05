This is a sample for default json structure. With [dashboard configuration](https://github.com/danimahardhika/wallpaperboard/wiki/Dashboard-Configuration) which available in release [1.3.0](https://github.com/danimahardhika/wallpaperboard/releases/tag/1.3.0) and above, you can define your own json structure.
```gradle
{
    "Categories": 
        [
            {
                "name": "KitKat"
            },
            {
                "name": "Lollipop"
            }
        ],

    "Wallpapers":
        [
            {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2014/10/nexus2cee_lollipop-wallpaper-01.jpg",
		"thumbUrl": "https://drive.google.com/uc?id=0B0f4ypHfNKm5M0NoYUlTU3lFY1U",
		"name": "L Wallpaper 1",
                "category": "lollipop"
	     },
             {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2013/11/nexusae0_wallpaper_50.jpg",
		"thumbUrl": "https://drive.google.com/uc?id=0B0f4ypHfNKm5Wk16eXdqQlR5eE0",
		"name": "Kitkat Wallpaper 1",
                "category": "kitkat"
	    }
        ]
}
```

## How to change wallpaper json structure?
1. Open `WallpaperBoard.java` inside `apps\java\com.yourpackagename\applications\`.
2. Use `setJsonStructure()` from `Configuration` to define your own json structure. Be careful, array name, name, author, url, thumbUrl, and category are **case sensitive**.

_Here an example_

```java
import com.dm.wallpaper.board.utils.JsonStructure;

public class WallpaperBoard extends WallpaperBoardApplication {

    @Override
    public void onCreate() {
        Configuration configuration = new Configuration();
        
        /* This is default json structure */
        configuration.setJsonStructure(
                new JsonStructure.Builder()
                        .jsonOutputUrl(null)
                        .categoryStructure(
                                new JsonStructure.CategoryStructure("Categories")
                                        .name("name"))
                        .wallpaperStructure(
                                new JsonStructure.WallpaperStructure("Wallpapers")
                                        .name("name)
                                        .author("author")
                                        .url("url")
                                        .thumbUrl("thumbUrl")
                                        .category("category"))
                        .build());
        
        initApplication(configuration);
    }
}
```

**NOTE:** If you are following default json structure, you don't need to add this.

## Still confused?
Here more example
### You have json with structure like this
```gradle
{
    "categories": --> different array name
        [
            {
                "name": "KitKat"
            },
            {
                "name": "Lollipop"
            }
        ],

    "wallpapers": --> different array name
        [
            {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2014/10/nexus2cee_lollipop-wallpaper-01.jpg",
		"name": "L Wallpaper 1",
                "category": "lollipop"
                --> no thumbUrl
	     },
             {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2013/11/nexusae0_wallpaper_50.jpg",
		"name": "Kitkat Wallpaper 1",
                "category": "kitkat"
                --> no thumbUrl
	    }
        ]
}
```
The configuration
```java
 configuration.setJsonStructure(
        new JsonStructure.Builder()
                .jsonOutputUrl(null)
                .categoryStructure(
                        new JsonStructure.CategoryStructure("categories")
                                .name("name"))
                .wallpaperStructure(
                        new JsonStructure.WallpaperStructure("wallpapers")
                                .name("name)
                                .author("author")
                                .url("url")
                                .thumbUrl(null)
                                .category("category"))
                .build());
```