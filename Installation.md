**Download and unpack a release from the [Releases](https://github.com/Silverfeelin/spotdl-handler/releases) page.  
The contents must be unpacked to follow the installation steps for your OS.**

## Windows

### 1 - Application

* Move the folder `SpotifyDownloader` somewhere safe.
  * When updating from an older version, don't overwrite `appsettings.user.json`.
* Run `configure.bat` in the `SpotifyDownloader` folder once to configure the application.

### 2 - Protocol

* Run `regedit-install.bat` as administrator.
* Enter the full path to your `SpotifyDownloader.dll`. It is located in the `SpotifyDownloader` folder.

### 3 - Tampermonkey

* Install [Spotify Web - Download](https://greasyfork.org/en/scripts/376669-spotify-web-download).

## mac OS

### 1 - Application

* Move the folder `SpotifyDownloader` to `/Applications/SpotifyDownloader`
  * The result should look like this: `/Applications/SpotifyDownloader/SpotifyDownloader.dll`.
* Call the application once to configure it with `dotnet /Applications/SpotifyDownloader/SpotifyDownloader.dll`.

### 2 - Protocol

* Open `applescript-spotdl.scpt` with your Script Editor.
* <kbd>Export</kbd> the script as an `Application`. The name and location of the application do not matter.

### 3 - Tampermonkey 

* Install [Spotify Web - Download](https://greasyfork.org/en/scripts/376669-spotify-web-download).
