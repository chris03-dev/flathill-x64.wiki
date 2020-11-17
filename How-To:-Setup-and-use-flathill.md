## Requirements
- An x86-64 computer, running Windows or Linux.
- A flathill binary format, obtainable by:
    - Download from the [releases](https://github.com/chris03-dev/flathill-x64/releases/) provided.
    - Output by [building the software from source](https://github.com/chris03-dev/flathill-x64/wiki/How-To:-Build-flathill).

## Steps
1. (Only in Windows) Create a folder called `C:/Program Files/flat`.
2. Move the binary format to:
    - Windows: `C:/Program Files/flat`.
    - Linux: `$HOME/usr/bin`.
3. Add the environmental variable necessary for the binary format to be called anywhere:
    - If running in a text-based interface:
        - Windows:
            1. Run Command Prompt/Windows PowerShell as an administrator.
            2. Type `setx /M PATH "%path%;C:\Program Files\flat`.
               
               **WARNING: THIS ACTION MAY CAUSE DAMAGE TO THE CURRENT PATH VARIABLE. MAKE SURE TO BACKUP ITS VALUE BEFORE PROCEEDING TO MODIFY IT.**
        - Linux: 
            1. Navigate to `~/` using `cd ~`.
            2. Open `~/.bashrc` using `nano .bashrc`.
            3. Insert `export PATH=$PATH:</usr/bin/flat.elf>` to `.bashrc`.

               Note: If binary is obtained through direct download in releases, use the full name of the binary instead.
            4. Save the contents of `.bashrc`, then exit nano.
    - If running in a graphical interface:
        - Windows: 
            1. Open "Edit the system environment variables" from Windows Search.
            2. Select the "Environment Variables" button.
            3. Under "System Variables", select "Path" from the list, then select the "Edit..." button.
            4. Select the "New" button.
            5. Insert `C:/Program Files/flat` to the text field.
            6. Exit the program. The changes shall be applied starting in the next run for executables using the flathill application.
        - Linux:
            1. Open `~/.bashrc` using the text editor of choice
            2. Insert `export PATH=$PATH:</usr/bin/flat.elf>` to `.bashrc`.

               **Note: If binary is obtained through direct download in releases, use the full name of the binary instead.**
            3. Save the contents of `.bashrc`, then exit.
            4. Restart your computer. The changes shall be applied starting in the next session.
