**NOTE:** Screenshot taken from [CandyBar](https://github.com/danimahardhika/candybar-library/) library which actually has similar step by step

## **1. Download Sample Project**
First you need to download sample project from <a href="https://github.com/danimahardhika/wallpaperboard-sample" target="_blank">here</a>.

## **2. Import Project to Android Studio**
Copy `wallpaperboard-sample-master.zip` to your Android Studio Project folder, then extract it. After that you will see `wallpaperboard-sample-master` folder, rename it to your project name. You may want to delete `wallpaperboard-sample-master.zip`.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5WVRMNEVYbzNFQm8" width="600" align="middle"></p>
Open Android Studio, choose **File - New - Import project** or **Import project (Eclipse ADT, Gradle, etc.)**. Choose your project folder, from example on image above my project name is `MyProjectName`.

## **3. Rename Project Package Name**
Take a look at Project Navigation on left side of Android Studio, expand **app** -> expand **java** -> expand `com.dm.wallpaper.board.sample`.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5T25jMVRPVFlwWkE" width="380" align="middle"></p>
On top side of Project Navigation, choose **Show Options Menu**, uncheck **Compact Empty Middle Packages**.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5TW8yQ1h2cGZjWHM" width="380" align="middle"></p>
For example I want to change package name to `com.mypackage.name`. Right click on `com` -> new -> package -> type `mypackage`. Right click on `mypackage` -> new -> package -> type `name`. Now it should looks like image below.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5NGJCcXlUUmdBMmc" width="380" align="middle"></p>
Select `activities`, `applications`, `licenses`, and `services` package (ctrl + left click). Drag to `free` package, choose **Refactor**. Now it should looks like image below.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5aHF4YVdwbDNxc0U" width="380" align="middle"></p>
Check **Compact Empty Middle Packages** and delete `com.dm.wallpaper.board.sample` package.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5LXgtT0hnRy1fbDg" width="380" align="middle"></p>
Open `AndroidManifest.xml`, change `package="com.dm.wallpaper.board.sample"` to your package name, for example `package="com.mypackage.name"`. Still inside `AndroidManifest.xml`, scroll to bottom, take a look on image below, make sure B is same to A.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5RlVwVlFyNGs1NFk" width="600" align="middle"></p>
Open module:app `build.gradle`, change `applicationId "com.dm.wallpaper.board.sample"` to your package name, for example `applicationId "com.mypackage.name"`. Open **Edit** -> **Find** -> **Replace in Path**. Text to find `import com.dm.wallpaper.board.sample.R;`. Replace with `import com.your.package.name.R;`, example `import com.mypackage.name.R;`. Click **Find** then choose **All Files**.
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5WHRMWHd3cnR1MzQ" width="380" align="middle"></p>
**Sync Project with Gradle Files**
**<p>DONE</p>**