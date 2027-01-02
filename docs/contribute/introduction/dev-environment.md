---
---

<!-- 
SPDX-License-Identifier: MPL-2.0
SPDX-FileCopyrightText: 2026 Aeshus (Thomas) 
SPDX-FileCopyrightText: 2023-2026 Space Wizards and Contributors
-->

# Development Environment

This guide will walk you through the process of setting up a local development environment, allowing you to build and work on Space Station 14 (or RobustToolbox).

A development environment is necessary to make contributions.

## 1. Installing tools

You need [Git](https://git-scm.com), [Python 3](https://python.org), and the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download).

!!! NOTE
    Some Space Wizards repositories are in the process of migrating to .NET 11 (released November 10, 2026), so you may need to install a newer version.

Your IDE may be able to install and manage your .NET installation for you, but it is recommended for you to download and manage it yourself for the most flexability and ease of assistance.

<!-- Note that Python 3 is not actually a build dependency, but rather required due to RUN_THIS.py and some other tooling scripts -->

=== "Windows"

    It is recommended to install build dependencies through [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget), which is Microsoft's official package manager for Windows.

    ```bash
    winget install Git.Git
    winget install Python.Python.3.15
    winget install Microsoft.DotNet.SDK.10
    ```

    ---

    If you are unable to use WinGet or wish to install it manually:

    1. Install the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

    2. Install the latest [Python](https://docs.python.org/3/using/windows.html).

        - Make sure that Python is added to your `%PATH%` (may be automatic or a toggle depending on installation method), which is required for command-line usage.

    3. Install [Git](https://git-scm.com/install/windows).

        - Make sure that the Git installer will update the `%PATH%`, which is required for command-line usage.
        - It is recommended to enable the "Git Bash" option in the installer, as that will give you a UNIX-like shell for running commands in.

=== "Linux"

    Depending on your distribution, follow Microsoft's directions on installing [.NET 10](https://learn.microsoft.com/en-us/dotnet/core/install/linux) for your Linux distribution.

    On most distributions, you will have something to this effect:

    ```bash
    apt install dotnet-sdk-10.0
    apt install git
    apt install python3
    ```

    ---

    On NixOS, we have a Nix Flake at the root of the project, and you can use `nix develop` to get a working development environment.

=== "macOS"

    It is recommended to manage your dependencies through a package manager, of which homebrew is the most popular on MacOS:

    ```bash
    brew install --cask dotnet-sdk
    brew install git
    brew install python@3.15
    ```

    ---

    If you use Nix, we have a Nix Flake at the root of the project, and you can use `nix develop` to get a working development environment.

    ---

    If you wish to install .NET manually, follow the [.NET 10 docs](https://learn.microsoft.com/en-us/dotnet/core/install/macos).

## 2. Cloning the Repository

!!! Warning
    Never use the "Download ZIP" option on GitHub when working with Space Wizards repositories.

    The ZIP file does not include critical metadata such as Engine versioning, as well as missing the required Git metadata to allow contributions.

Space Station 14 uses the Git version control system, hosted on the GitHub platform. To get the source code, we must clone it to our local computers so we can modify it.

```bash
git clone https://github.com/space-wizards/space-station-14.git
```

!!! NOTE
    After completing this guide, it is highly recommended to read the [Git Workflow](git-workflow.md) guide, which will go into much more detail.

## 3. Installing the Engine

Space Station 14 is built on its own custom game engine, [RobustToolbox](https://github.com/space-wizards/robusttoolbox). It is a required build- and run-time dependency.

RobustToolbox versions are managed through a [Git Submodule](https://git-scm.com/docs/gitsubmodules), which is a nested Git repository. You will likely never need to directly deal with RobustToolbox outside of pulling in the correct engine version.

Make sure you are in the `space-station-14` directory that Git created during [step 2](#2-cloning-the-repository).

```bash
cd space-station-14
```

=== "Automated Submodules (Recommended)"

    `RUN_THIS.py` is the automated submodule helper, which will automatically update your engine submodule to the version used by your `space-station-14` repository.

    ```bash
    python3 RUN_THIS.py
    ```

    If you wish to disable its functionality after you installed it, add a file named "`DISABLE_SUBMODULE_AUTOUPDATE`" to the `BuildChecker/` directory.

=== "Manual Submodules"

    If you do not wish to use the automated submodule helper, you will need to run this command on each checkout to pull in the correct engine version for your `space-station-14` repository. 

    ```bash
    git submodule update --init --recursive
    ```

    !!! WARNING
        If you forget to update the submodule when the RobustToolbox version your repository uses changes, you will have many confusing and hard-to-debug errors.

        Remember to run the manual command on each checkout, especially if you see that Git reports changes in `RobustToolbox/` that you did not do.

To verify that the engine is installed, navigate to the `RobustToolbox/` directory, and see if there is any files there. If there are, you have succeeded.

## 4. Setting up IDE (Optional)

While not strictly required, the usage of an IDE is highly recommended to contributors of all skill levels. 

JetBrains Rider is the recommended choice as it is the most featureful cross-platform IDE available. It is free for non-commercial and open-source usage.

In the case that JetBrains Rider is too resource intensive, it is recommended to then use VSCode or VSCodium with accompanying extensions.

=== "JetBrains Rider (recommended)"

    !!! NOTE
        JetBrains Rider is free for non-commercial individual use (such as for open-source development). 

        Read the license and terms under which you may use this software.

        Students are eligible for [JetBrains' Student Pack](https://www.jetbrains.com/academy/student-pack/), which grants you access to all of JetBrain's paid software (also under similar non-commercial/open-source terms).

    1. Install [JetBrains Toolshed](https://www.jetbrains.com/toolbox-app/). This is used to manage your installation of JetBrains software.

    2. Once you have logged in, you can install `Rider`.

    3. To open Space Station 14, launch `Rider`, select "Open Solution", and then select the `SpaceStation14.slnx` file.

=== "VSCodium"

    1. Install [VSCodium](https://vscodium.com/).

    2. Out of the box, VSCodium does not have support for .NET/C#, and thus you will need to install an extension.

    === "ReSharper"
        !!! NOTE
            JetBrains ReSharper is free for non-commercial individual use (such as for open-source development). 

            Read the license and terms under which you may use this software.

            Students are eligible for [JetBrains' Student Pack](https://www.jetbrains.com/academy/student-pack/), which grants you access to all of JetBrain's paid software (also under similar non-commercial/open-source terms).

        ![Screenshot of ReSharper extension in VSCodium](../../assets/images/contribute/introduction/vscode-resharper.png){ width="100%" }

        /// caption
        Screenshot of ReSharper extension in VSCodium
        ///

        Install the [ReSharper extension](https://www.jetbrains.com/resharper/download/?product=vsc).

    === "muhammad-sammy.csharp"

        Install the C# extension with the extension id [`muhammad-sammy.csharp`](https://open-vsx.org/extension/muhammad-sammy/csharp).

    3. To open Space Station 14, naviage to `File > Open Folder`, and open the Space Station 14 directory.

        - If you are asked to open a solution, select the `SpaceStation14.slnx` file.

=== "VSCode"

    1. Install [VSCode](https://code.visualstudio.com/).

    2. Out of the box, VSCode does not have support for .NET/C#, and thus you will need to install an extension.

    === "ReSharper"
        !!! NOTE
            JetBrains ReSharper is free for non-commercial individual use (such as for open-source development). 

            Read the license and terms under which you may use this software.

            Students are eligible for [JetBrains' Student Pack](https://www.jetbrains.com/academy/student-pack/), which grants you access to all of JetBrain's paid software (also under similar non-commercial/open-source terms).


        ![Screenshot of ReSharper extension in VSCode](../../assets/images/contribute/introduction/vscode-resharper.png){ width="100%" }

        /// caption
        Screenshot of ReSharper extension in VSCode
        ///

        Install the [ReSharper extension](https://www.jetbrains.com/resharper/download/?product=vsc).

    === "C# Dev Kit"

        !!! WARNING
            There have been times that the official C# extensions provided by Microsoft have been incomplete and buggy.

            It is also proprietary software, with paid features.
        
        ![Screenshot of C# Devkit extension in VSCode](../../assets/images/contribute/introduction/vscode-csharp-devkit.png){ width="100%" }

        /// caption
        Screenshot of C# Devkit extension in VSCode
        ///

        Install the C# extension with extension id [`ms-dotnettools.csharp`](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp).

    3. To open Space Station 14, naviage to `File > Open Folder`, and open the Space Station 14 directory.

        - If you are asked to open a solution, select the `SpaceStation14.slnx` file.

## 5. Running Space Station 14

Space Station 14 is a "solution" (`.slnx`) that contains many "projects" (`.csproj`).

The two main projects are `Content.Client` and `Content.Server`, which build Space Station 14's Client and Server executables respectively.

=== "JetBrains Rider"

    1. At the top left of your Rider window, you can [run the SS14 solutions](https://www.jetbrains.com/help/rider/Running_Applications.html).

        ![Screenshot of JetBrains rider showcasing the Run Solutions feature](../../assets/images/contribute/introduction/rider-run-solution.png){ width="100%" }

        /// caption
        Screenshot of JetBrains rider showcasing the Run Solutions feature
        ///

    2. You can run them one at a time, or you can create a [compound configuration](https://www.jetbrains.com/help/rider/Run_Debug_Multiple.html#compound-configs) to launch them simultaneously.

        ![Screenshot of JetBrains rider showcasing the Edit Configurations button](../../assets/images/contribute/introduction/rider-edit-solution.png){ width="100%" }

        /// caption
        Screenshot of JetBrains rider showcasing the Edit Configurations button
        ///

        ![Screenshot of JetBrains rider showcasing the creation of compound configuration](../../assets/images/contribute/introduction/rider-compound-solution.png){ width="100%" }

        /// caption
        Screenshot of JetBrains rider showcasing the creation of a compound configuration
        ///

    !!! NOTE
        If the compound configuration does not allow you to select "Run" or "Debug", it is likely in a corrupted state.

        To regain functionality:

        1. Clear the affected compound configuration.
        2. Apply the cleared version.
        3. Add the projects that were cleared.
        4. Apply the new version.
        
        After this, you should be able to run and debug once again.

=== "VSCodium"

    1. On the left bar of VSCodium, navigate to the "Run and Debug" tab.

    2. There, you can run solutions that you chose from the dropdown. Of which, there is one to run both the Client and Server simultaneously.

    ![Screenshot of VSCode showcasing how to run SS14](../../assets/images/contribute/introduction/vscode-run.png){ width="100%" }

    /// caption
    Screenshot of VSCode showcasing how to run SS14
    ///

=== "VSCode"

    1. On the left bar of VSCodium, navigate to the "Run and Debug" tab.

    2. There, you can run solutions that you chose from the dropdown. Of which, there is one to run both the Client and Server simultaneously.

    ![Screenshot of VSCode showcasing how to run SS14](../../assets/images/contribute/introduction/vscode-run.png){ width="100%" }

    /// caption
    Screenshot of VSCode showcasing how to run SS14
    ///


=== "Command Line Interface"

    These commands will run both projects.

    ```bash
    dotnet run --project Content.Server
    dotnet run --project Content.Client
    ```

    To run them in parallel, refer to your command-line shell's documentation.

## 6. What's Next

With that, you are able to build and launch Space Station 14.

It is recommended to continue through all of the other [Introduction guides](index.md).

After that, continue through the [Contribution guides](../index.md) in whatever part you feel the most interested in.
