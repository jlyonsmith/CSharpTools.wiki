## Description

You can use Vamper to automatically update the version numbers in any project text file that you wish.  Typically, Vamper searches for something that looks like a version number in your source code and replaces it with an updated one.  Vamper has support for automatically incrementing the build part of the version number.

Vamper currently supports the following build number formats.

### Microsoft (simple revision) 

**Major.Minor.Build.Revision**

This a slight modification to the [Microsoft Version Number Format](http://en.wikipedia.org/wiki/Microsoft_version_numbering), in that the revision does not include hot fix information.

This version number is represented by 64-bits in the bit grouping **16.16.16.16**  Therefore the range of each part is 0 - 65536.

A `Major` increment implies new functionality and breaking changes, a `Minor` increment implies new functionality, a `Build`.`Revision` update implies bug fixes.

`Build` is based on the current date.  Because the `Build` value must fit in 16-bits, of which the maximum value is 65535, it is not possible to use the full year value.  Hence we record the `StartYear` for the project. The value 1 represents the `StartYear` and increments by one for every subsequent calendar year after that.   

> Example: for a project with a `StartYear` of 2014, and build on the date 2014-08-23 will have a `Build` number of 10823.  On 2015-01-01 the build number will be 20101.  And so on.

`Revision` supports multiple builds on the same day.  The first build of the day starts at `Revision` 1 and increments by 1 for each subsequent build.

## Operation

Vamper works as follows:

1. Running the tool reads in a `.version` file with the current project version number and a list of files to be updated, relative to the location of the `.version` file.
2. Vamper reads in a `.version.config` file containing rules for different file extensions.  The rules can be search/replace based on a regular expression or just file contents to place in the file.
3. Vamper updates the `Build` or increments the `Revision` number.
4. For each file, Vamper opens it, applies the appropriate rule from the `.version.config` file and then *overwrites the original file*.

After running Vamper the newly versioned files should be checked in to version control.

## `.version` file

A default version file looks like:

```
<?xml version="1.0" encoding="utf-8"?>
<Version>
  <Files>
    <File>Xyz/Abc.txt</File>
    ...
  </Files>
  <Major>1</Major>
  <Minor>0</Minor>
  <Build>0</Build>
  <Revision>0</Revision>
  <StartYear>2014</StartYear>
</Version>
```

After running `Vamper` the first time `Build` is replaced with the J-Date value described above.

## `.version.config` file

If you create a `.version` file then run Vamper with a `-u` option it will automatically create a default `.version.config` file.  The format should be self explanatory.  It requires knowledge of [Regular Expressions](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx).

## Properties

Within the .version.config file the following properties are available as part of the replace strings in addition to any named regular expression groups:

- ${Major} 
- ${Minor}
- ${Build}
- ${Revision}
- ${StartYear}