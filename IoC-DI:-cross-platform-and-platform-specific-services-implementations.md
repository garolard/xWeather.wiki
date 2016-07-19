Sometimes you can have the same implementation for an interface that you can use across your platforms projects without any special requirement. Sometimes you have different implementations for one interface, one implementation per platform.
MvvmCross allows you to register types for the integrated IoC container, and you can get benefit from this feature to register shared and platform specific implementations in a single way.

For **shared implementations**, where that implementations are completely cross platform, **register them in your App.cs class** in the PCL project.

_App.cs:_
```
public App()
{
    Mvx.RegisterSingleton<ICurrentWeatherProvider>(() => new CurrentWeatherProvider());
    Mvx.RegisterSingleton<IForecastProvider>(() => new ForecastProvider());

    Mvx.RegisterSingleton<IMvxAppStart>(new MvxAppStart<MainViewModel>());
}
```

In this sample CurrentWeatherProvider and ForecastProvider are full cross platform implementations for ICurrentWeatherProvider and IForecastProvider interfaces.

For **platform specific implementations register them in the platform's Setup class**, in the _CreateApp_ method.

_xWeather.Droid/Setup.cs:_
```
protected override IMvxApplication CreateApp()
{
    Mvx.RegisterSingleton<ILocationProvider>(() => new AndroidLocationProvider());
    return new App();
}
```

_xWeather.Uwp/Setup.cs:_
```
protected override IMvxApplication CreateApp()
{
    Mvx.RegisterSingleton<ILocationProvider>(() => new UwpLocationProvider());
    return new XWeather.App();
}
```

As you can note, _AndroidLocationProvider_ and _UwpLocationProvider_ are platform specific implementations for the ILocationProvider interface.

For more info about MvvmCross IoC and Service Location features visit its [official wiki thread](https://github.com/MvvmCross/MvvmCross/wiki/service-location-and-inversion-of-control).