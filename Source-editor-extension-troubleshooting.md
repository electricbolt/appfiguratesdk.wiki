The following error messages can be output from source editor extension:

Error | Fix
----- | ---
File type must be `Objective-C Source` | The Xcode source editor extension currently only supports Objective-C .m source files. Ensure the `Type` of the source file in Xcode's `Identity and Type` inspector is `Default - Objective-C Source`.
An internal error occurred | Most likely the result of the regular expression parsing routines failing. Please file an [Issue](https://github.com/electricbolt/appfiguratesdk/issues).