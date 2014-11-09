Strapper is a tool that you can use to add strongly typed string resource wrappers in your code.  What this means is that if you have strings that contain format substitution field, i.e. {0}, {1}, {2:N}, etc.. a method will be generated containing a parameter for each format field.  This avoids run time errors for missing parameters.  This is a particular problem for error messages if your unit tests do not exercise all error paths. You can end up with crash bugs in your product when trying to display an error message, a horrible situation.

To use the tool, assuming you have the `strapper` command installed via [Homebrew](http://brew.sh/):

1. Add a reference to [ToolBelt](https://github.com/jlyonsmith/ToolBelt) to your project.  This is not strictly required if you don't want to use the [Message](https://github.com/jlyonsmith/ToolBelt/blob/master/ToolBelt/Strings/Message.cs) class for caching strings.
1. Add `.resx` or `.strings` files to your project containing your string resources.  I recommend you put them in a `Resources` subdirectory.
1. Create a makefile (or similar) to build your resources:

```makefile
all: \
	$(patsubst %.resx,%.resources,$(wildcard *.resx)) \
	$(patsubst %.strings,%.resources,$(wildcard *.strings))

%.resources: %.resx
	/usr/local/bin/strapper $< -i -n:ToolBelt -w:ToolBelt.Message

%.strings: %.resx
	/usr/local/bin/strapper $< -i -n:ToolBelt -w:ToolBelt.Message

```
1. Run the makefile as part of your build.
1. Include the generated `.resources` and `.cs` file in your project.

`strapper` supports two types of string resources.  The official and hard-to-type-without-a-custom editor Microsoft format, and easy-to-type-in-any-text-editor `.strings` format.

### `.resx`
```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
	<resheader name="resmimetype">
		<value>text/microsoft-resx</value>
	</resheader>
	<resheader name="version">
		<value>2.0</value>
	</resheader>
	<resheader name="reader">
		<value>System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
	</resheader>
	<resheader name="writer">
		<value>System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
	</resheader>
	<data name="InvalidValueForAppSettingArgument" xml:space="preserve">
		<value>Invalid value '{0}' for appSetting '{1}'</value>
	</data>
	<data name="InvalidInitializerClassForAppSettingArgument" xml:space="preserve">
		<value>Invalid Initializer class '{0}' for appSetting '{1}'</value>
	</data>
</root>
```

### `.strings`

As of `Strapper` version 2.3, the .strings file now uses the [TSON](http://tsonspec.org) format.  This is basically different from the original format in that each line needs to end with a comma (,), and strings do not need to be quoted unless they contain a TSON reserved character.  It also means that strings can span multiple lines.

```tson
ActualHasMismatchedElements: "The expected collection contains {1} occurrence(s) of <{2}>. The actual collection contains {3} occurrence(s). {0}",
AreEqualDifferentTypesFailMsg: "Expected:<{1} ({2})>. Actual:<{3} ({4})>. {0}",
AreEqualFailMsg: "Expected:<{1}>. Actual:<{2}>. {0}",
AreNotEqualFailMsg: "Expected any value except:<{1}>. Actual:<{2}>. {0}",
ArgumentArgumentDescription: "Program arguments",
ArgumentArgumentHint: "<arguments>"
```