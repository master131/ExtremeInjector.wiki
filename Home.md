# Visual C++/DirectX Dependency Helper
If Extreme Injector detects that a hack you are adding requires MSVCR<version>.dll, MSVCP<version>.dll or d3dx9_<number>.dll and you do not have it installed, it will offer to automatically download the correct version (x86 or x64) from the Microsoft website and install it for you.

If it detects the hack you are adding requires MSVCR<version>D.dll or MSVCP<version>D.dll, it will automatically download the correct version (x86 ox x64) and save it to the correct folder (C:\Windows\system32 or C:\Windows\SysWOW64). This is all so people don’t complain about non-working hacks and don’t end up downloading and saving files to the wrong place.

![](http://i.imgur.com/xALfx1z.png)

# Advanced Module Options
The addition of the ability to execute exported functions from a DLL opens up opportunities for a brand new range of hacks. In particular, it makes injecting .NET DLLs easier than ever. That’s right, you can code your hacks in C# and VB.NET and inject them straight into a game or process.

This is all possible with the help of a library called [Unmanaged Exports by Robert Giesecke](https://sites.google.com/site/robertgiesecke/Home/uploads/unmanagedexports). Simply add the NuGet package to your **Class Library project**. To add the [NuGet package](https://www.nuget.org/packages/UnmanagedExports), either **use the command shown on the link provided or search for Unmanaged Exports under Project > Manage NuGet Packages > Online > Search**. Please note if you are using Visual Studio 2010 or older you need to install NuGet first because it’s not built in.

![](http://i.imgur.com/SlYp1CI.png)

![](http://i.imgur.com/mvbxiSd.png)

![](http://i.imgur.com/1B0Z4V1.png)

Okay, so now I went ahead and made a function to represent the starting point of my hack, this is what it looks like:

## C#:

![](http://i.imgur.com/4ezU2HU.png)

## VB.NET:

![](http://i.imgur.com/2Dq898v.png)

Note that I had to add a reference to _System.Windows.Forms_ to use the MessageBox class. Also note that I specified the **StdCall** convention. This is very important. I recommend you use either **Cdecl** or **StdCall**, it doesn’t matter which one because Extreme Injector supports both.

**NOTE: When building your DLL, make sure to choose to build it as a x86 or x64 DLL. Obviously if the game or process you are intending it for is 32-bit, build it as x86. If you leave it as AnyCPU (default), the export will not work correctly! You can adjust this under Project > Properties > Build (C#) or Project > Properties > Compile (VB).**

![](http://i.imgur.com/e8WzVgD.png)

![](http://i.imgur.com/9EMlWYD.png)

Now that I have built my DLL, I can now add it to the DLL list in Extreme Injector and configure the advanced options (it’s the … button next to the DLL).

![](http://i.imgur.com/D1g1vDh.png)

![](http://i.imgur.com/Pdn1cNx.png)

Notice how the injector automatically detected our Entry function. Amazing right? 😀 If you wanted to, you could add extra parameters/values that can be passed to the function but that’s entirely optional. Our Entry function has no parameters so we cannot add anything. Make sure that the calling convention is the same as the one in your code.

Now, make sure that you have not selected manual map injection because it is not supported with .NET libraries. Now hit Inject and voila!