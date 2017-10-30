## This Json Structure is Deprecated
## If you are using release 1.7.0-b1 and above check [here](https://github.com/danimahardhika/wallpaperboard/wiki/Wallpaper-Json-Structure) instead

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
                                        .name("name")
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
### 1. You have json with structure like this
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
                                .name("name")
                                .author("author")
                                .url("url")
                                .thumbUrl(null)
                                .category("category"))
                .build());
```
### 2. Another json structure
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
                "category": "lollipop"
                --> no name
                --> no thumbUrl
	     },
             {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2013/11/nexusae0_wallpaper_50.jpg",
                "category": "kitkat"
                --> no name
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
                            /* If name set to null, wallpaper name will be generated automatically
                             * Like: Wallpaper 1, Wallpaper 2, Wallpaper 3, ... */
                                .name(null)
                                .author("author")
                                .url("url")
                                .thumbUrl(null)
                                .category("category"))
                .build());
```
### 3. Weird json structure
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
		"creator": "Taken from androidpolice", --> different author name
		"image": "http://www.androidpolice.com/wp-content/uploads/2014/10/nexus2cee_lollipop-wallpaper-01.jpg", --> different url name
                "tag": "lollipop" --> different category name
                --> no name
                --> no thumbUrl
	     },
             {
		"creator": "Taken from androidpolice", --> different author name
		"image": "http://www.androidpolice.com/wp-content/uploads/2013/11/nexusae0_wallpaper_50.jpg", --> different url name
                "tag": "kitkat" --> different category name
                --> no name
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
                            /* If name set to null, wallpaper name will be generated automatically
                             * Like: Wallpaper 1, Wallpaper 2, Wallpaper 3, ... */
                                .name(null)
                                .author("creator")
                                .url("image")
                                .thumbUrl(null)
                                .category("tag"))
                .build());
```
### 4. Another weird json structure
```gradle
{
    --> no categories array

    "wallpapers": --> different array name
        [
            {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2014/10/nexus2cee_lollipop-wallpaper-01.jpg",
                "category": "lollipop"
                --> no name
                --> no thumbUrl
	     },
             {
		"author": "Taken from androidpolice",
		"url": "http://www.androidpolice.com/wp-content/uploads/2013/11/nexusae0_wallpaper_50.jpg",
                "category": "kitkat"
                --> no name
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
                        new JsonStructure.CategoryStructure("wallpapers")
                            /* If you use configuration like this, 1 wallpaper must belong to 1 category
                             * If 1 wallpaper belongs to more than 1 category, then you can't use this configuration */
                                .name("category"))
                .wallpaperStructure(
                        new JsonStructure.WallpaperStructure("wallpapers")
                            /* If name set to null, wallpaper name will be generated automatically
                             * Like: Wallpaper 1, Wallpaper 2, Wallpaper 3, ... */
                                .name(null)
                                .author("author")
                                .url("url")
                                .thumbUrl(null)
                                .category("category"))
                .build());
```