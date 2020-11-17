## Requirements
- An x86-64 computer, running Windows or Linux
- A C++ compiler compatible with the C++11 standard.

## Steps
1. Download the source code [directly](https://github.com/chris03-dev/flathill-x64/archive/master.zip), or in the [releases](https://github.com/chris03-dev/flathill-x64/releases/) provided (at least [v0.2.0-alpha](https://github.com/chris03-dev/flathill-x64/releases/tag/v0.2.0-alpha) is recommended for build stability).
2. Navigate to the directory where the downloaded zip or tar.gz file is located.
3. Navigate to the directory you prefer the source code to be located, then unzip the file contents. Your preferred directory for this instance, will be called `/dev/`. A folder `/dev/flat-<version>/` will appear.
4. Navigate to `/dev/flat-<version>/scr/` There, you will find the build scripts you need to run.
5. Run the build script depending on the operating system installed.
    - If running in a text-based interface:
        - Windows: Run the command:
            - Command Prompt:     `win-compile.bat`
            - Windows PowerShell: `.\win-compile.bat`
        - Linux:   Run the command `bash nix-compile.sh`.
    - If running in a graphical interface:
        - Windows: Double click the file `win-compile.bat`.
        - Linux:   Double click the file `nix-compile.sh`.

Now, you may retrieve the binary executable from `/dev/flat-<version>/bin/`.