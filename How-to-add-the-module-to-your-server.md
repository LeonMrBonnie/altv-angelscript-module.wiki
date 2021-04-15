First download the newest release from the [Releases section](https://github.com/LeonMrBonnie/altv-angelscript-module/releases) for your desired branch. You only need the `.dll` (Windows) or `.so` (Linux) file from the release.

**If you built the module manually yourself:**
Use the `.dll` or `.so` from the `dist` subdirectory.

Copy the `angelscript-module.dll` / `angelscript-module.so` to your server `modules` folder and add it to the `server.cfg` modules array.
The array should look something like this:
```cfg
modules: [
  js-module,
  angelscript-module
]
```

Now when you start the server you should see a message similiar to this:
```
Loaded AngelScript module. Version vX.X.X
```

That's it, you successfully added the module to your server and you can now create AngelScript resources.