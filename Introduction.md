FreakyUXKit is a lightweight and customisable UX toolkit for .NET MAUI

## Installation

Add our [NuGet](https://www.nuget.org/packages/FreakyUXKit) package or

Run the following command to add our Nuget to your .Net MAUI app:

      Install-Package FreakyUXKit -Version xx.xx.xx

Add the following using statement and Initialization in your MauiProgram:

```c#
using MAUI.FreakyUXKit;
namespace Samples;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
        .UseMauiApp<App>()
        .ConfigureFonts(fonts =>
                        {
                            fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                            fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
                        });
        builder.UseFreakyUXKit();
        return builder.Build();
     }
 }

```

