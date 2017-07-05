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