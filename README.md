# Getting Started with the Syncfusion .NET MAUI Document Editor

This sample demonstrates how to configure and display the Syncfusion .NET MAUI Document Editor (`SfDocumentEditor`) control in a .NET MAUI application.

## Prerequisites

- .NET 11 SDK with the .NET MAUI workload installed.
- NuGet packages:
  - `Syncfusion.Maui.Core`
  - `Syncfusion.Maui.DocumentEditor`

## Register the Syncfusion Handler

In `MauiProgram.cs`, import `Syncfusion.Maui.Core.Hosting` and call `ConfigureSyncfusionCore()` on the `MauiAppBuilder`:

```csharp
using Syncfusion.Maui.Core.Hosting;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureSyncfusionCore()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

        return builder.Build();
    }
}
```

## Import the Namespace and Add the Control

In `MainPage.xaml`, add the `Syncfusion.Maui.DocumentEditor` XML namespace and add `SfDocumentEditor`:

```xml
<ContentPage x:Class="GettingStartedDocumentEditor.MainPage"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:editor="clr-namespace:Syncfusion.Maui.DocumentEditor;assembly=Syncfusion.Maui.DocumentEditor">

    <editor:SfDocumentEditor x:Name="documentEditor" />

</ContentPage>
```

## Run the Sample

Open `GettingStartedDocumentEditor/GettingStartedDocumentEditor.slnx` or run:

```sh
dotnet build GettingStartedDocumentEditor/GettingStartedDocumentEditor.csproj -f net11.0-windows10.0.19041.0
```

