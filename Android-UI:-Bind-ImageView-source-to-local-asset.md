There are many ways you can set the ImageView source image nativelly in Android, but with MvvmCross you ussually wants to bind the image source to a property of your ViewModel. To bind the image source first put your local image in the Assets folder in your Android project and make sure it is marked as Android Asset in the image properties window. Then, expose its path throught a ViewModel property, and bind the _AssetImagePath_ property in the axml file.

_MyViewModel.cs_
```
public string ImagePath => "WeatherImages/WeatherSun.png"; // Here the path is relative to the Assets/ directory
```

_MyView.axml_
```
<ImageView
  android:layout_width="64dp"
  android:layout_height="64dp"
  android:layout_gravity="center"
  android:scaleType="centerInside"
  local:MvxBind="AssetImagePath ImagePath"/>
```

Sometimes, when the image that will show depends on a ViewModel's value rather than on a explicit path, you will want to use a converter like the [CloudsToWeatherImageConverter](https://github.com/garolard/xWeather/blob/develop/XWeather/XWeather.Droid/Converters/Bucket.cs) and use it in your axml layout:

_MyViewModel.cs_
```
public double Clouds => 100.0; // Here you return a real value picked from a repository or somewhere like that
```

_MyView.axml_
```
<ImageView
  android:layout_width="64dp"
  android:layout_height="64dp"
  android:layout_gravity="center"
  android:scaleType="centerInside"
  local:MvxBind="AssetImagePath Clouds, Converter=CloudsToWeatherImage"/>
```

For more information about Databinding in MvvmCross visit its [official wiki thread](https://github.com/MvvmCross/MvvmCross/wiki/databinding).