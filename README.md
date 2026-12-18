# Blazor Rich Text Editor - Image upload

This sample explains about how to use the controller action with [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) to upload and save an image in the required destination.

## Overview

This sample shows how to integrate image upload functionality into the Blazor Rich Text Editor in a Blazor Server application. It demonstrates using a server-side controller action to receive image files from the editor, save them to a destination on disk or configured storage location, and make the saved images available for insertion in editor content.

## Features

- **Image Upload Support** - Enables users to upload images directly within the Rich Text Editor.
- **Integrated Image Management** - Demonstrates how to configure image upload functionality using the Rich Text Editor's built-in tools.
- **Browse and Insert Images** - Supports selecting images from the local system through the image dialog.
- **Rich Content Authoring** - Combines text formatting and image insertion to create visually engaging content.
- **Server-Side Image Handling** - Shows how uploaded images can be processed and stored through server endpoints.
- **Image Preview Experience** - Displays uploaded images directly within the editor content for immediate feedback.
- **Custom Upload Configuration** - Demonstrates configuring upload paths, save URLs, and image handling options.
- **Rich Text Editor Integration** - Showcases the image upload capabilities of the Blazor Rich Text Editor component in a Blazor application.
- **Content Management Scenario** - Provides a foundation for building blogs, knowledge bases, documentation portals, and content authoring applications.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`RichTextEditor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `RichTextEditor.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Open the Rich Text Editor page in the running app, use the image insert/upload feature, and follow prompts to select an image. The editor will post the file to the server controller action, which saves it to the configured destination and returns a URL usable by the editor to display the image in content.

## References

* **Documentation**: https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/tools/insert-image

* **Online example**: https://blazor.syncfusion.com/demos/rich-text-editor/insert-media?theme=fluent2
