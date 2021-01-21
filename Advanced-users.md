Install the build tools with this one-liner. Start PowerShell as Administrator and run:

```
npm install --global windows-build-tools
```
It will take **10** - **15** minutes to install. Here is a preview of output In Windows Server 2019:

![Gif](https://user-images.githubusercontent.com/1426799/45007904-bde9f280-afb4-11e8-8a35-c77dffaffa2a.gif)

After installation, npm will automatically execute this module, which downloads and installs Visual
C++ Build Tools, provided free of charge for most users by Microsoft (as part of Visual Studio Community, please consult the license to determine whether or not you're eligible). These tools are [required to compile popular native modules](https://github.com/nodejs/node-gyp).
If not already installed, it will also install Python 3.8, configuring your machine and npm appropriately.

> :bulb: [Windows Vista / 7 only] requires [.NET Framework 4.5.1](http://www.microsoft.com/en-us/download/details.aspx?id=40773) (Currently not installed automatically by this package)

That's it! You have successfully installed Windows build tools. Now you can install node modules for Admin bot with Sqlite.
___

### Download

Latest binary build is available at:

* [Google Drive](https://drive.google.com/file/d/1dYkmA9d5-GXa68qAyFcMJYHgpWznRFJm/view?usp=sharing)