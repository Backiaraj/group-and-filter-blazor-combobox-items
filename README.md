# Blazor ComboBox Grouping and Filtering

A sample Blazor application demonstrating how to use the [Blazor ComboBox](https://www.syncfusion.com/blazor-components/blazor-combobox) component to group and filter dropdown items by category. This example shows best practices for organizing large datasets in an interactive dropdown interface.

## Overview

ComboBox dropdowns often contain large datasets that benefit from organization and quick search capabilities. This project demonstrates two essential features:

- **Grouping**: Organize items into logical categories (e.g., vegetables by type)
- **Filtering**: Enable users to quickly find items using case-sensitive search with customizable filter types

The sample uses the Blazor ComboBox component in a Blazor interactive server-rendered application, providing a modern user experience with organized data visualization.

## Features

- **Item Grouping by Category** - Automatically group ComboBox items by a specified field
- **Case-Sensitive Filtering** - Support for case-sensitive search with EndsWith filter type
- **Custom Data Model** - Demonstrates binding to a strongly-typed C# data model
- **Responsive Popup** - Configurable popup dimensions for optimal UX
- **Interactive Server Rendering** - Full Blazor interactive capabilities with real-time updates

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`GroupAndFilterItems.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `GroupAndFilterItems.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Examples**:

* https://blazor.syncfusion.com/demos/combobox/grouping-icon?theme=fluent2
* https://blazor.syncfusion.com/demos/combobox/filtering?theme=fluent2

**Documentation**:

* https://blazor.syncfusion.com/documentation/combobox/grouping
* https://blazor.syncfusion.com/documentation/combobox/filtering