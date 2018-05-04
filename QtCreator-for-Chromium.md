All the instructions are located here : 

https://chromium.googlesource.com/chromium/src/+/master/docs/qtcreator.md

### Code Styling (my taste) :

Copy the following content in a file (choose_a_name.xml) and put it inside this directory `.config/QtProject/qtcreator/styles` (you may need to create the directory) : 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<style-scheme version="1.0" name="Alexis">
  <style name="Text" foreground="#e6e5e2" background="#1e201a"/>
  <style name="Link" foreground="#66d9ef"/>
  <style name="Selection" foreground="#e6e5e2" background="#49483e"/>
  <style name="LineNumber" foreground="#a0a19c" background="#272822"/>
  <style name="SearchResult" foreground="#ffffff" background="#2572b8"/>
  <style name="SearchScope" foreground="#000000" background="#e2efff"/>
  <style name="Parentheses" foreground="#ff0000" background="#515d6a"/>
  <style name="ParenthesesMismatch" foreground="#000000" background="#ff00ff"/>
  <style name="AutoComplete" foreground="#000080" background="#c0c0ff"/>
  <style name="CurrentLine" background="#272822"/>
  <style name="CurrentLineNumber" foreground="#fb8419" background="#161814"/>
  <style name="Occurrences" foreground="#000000" background="#b4b4b4"/>
  <style name="Occurrences.Unused" foreground="#e70b02"/>
  <style name="Occurrences.Rename" foreground="#000000" background="#ff6464"/>
  <style name="Number" foreground="#d85fa7"/>
  <style name="String" foreground="#fb433b"/>
  <style name="Type" foreground="#ffd700"/>
  <style name="Local" foreground="#408080"/>
  <style name="Global" foreground="#ce5c00"/>
  <style name="Field" foreground="#2eb436"/>
  <style name="Static" foreground="#7aac18" italic="true"/>
  <style name="VirtualMethod" foreground="#ff6d90"/>
  <style name="Function" foreground="#d97f00"/>
  <style name="Keyword" foreground="#f92672"/>
  <style name="PrimitiveType" foreground="#66d9ef" italic="true"/>
  <style name="Operator" foreground="#e6e5e2"/>
  <style name="Preprocessor" foreground="#ae81ff"/>
  <style name="Label" foreground="#800000"/>
  <style name="Comment" foreground="#808080"/>
  <style name="Doxygen.Comment" foreground="#808080" italic="true"/>
  <style name="Doxygen.Tag" foreground="#808080" bold="true" italic="true"/>
  <style name="VisualWhitespace" foreground="#3e3d32"/>
  <style name="QmlLocalId" foreground="#42cf89" italic="true"/>
  <style name="QmlExternalId" foreground="#0000da" italic="true"/>
  <style name="QmlTypeId" foreground="#b500b5"/>
  <style name="QmlRootObjectProperty" foreground="#66d9ef" italic="true"/>
  <style name="QmlScopeObjectProperty" foreground="#66d9ef" italic="true"/>
  <style name="QmlExternalObjectProperty" foreground="#0000da" italic="true"/>
  <style name="JsScopeVar" foreground="#2985c7" italic="true"/>
  <style name="JsImportVar" foreground="#0055af" italic="true"/>
  <style name="JsGlobalVar" foreground="#0055af" italic="true"/>
  <style name="QmlStateName" foreground="#66d9ef" italic="true"/>
  <style name="Binding" foreground="#c10000"/>
  <style name="DisabledCode" foreground="#a0a19c" background="#1e201a"/>
  <style name="AddedLine" foreground="#3875d7"/>
  <style name="RemovedLine" foreground="#ff0000"/>
  <style name="DiffFile" foreground="#a6e22e"/>
  <style name="DiffLocation" foreground="#0000ff"/>
  <style name="DiffFileLine" foreground="#3e3d32" background="#ffff48"/>
  <style name="DiffContextLine" foreground="#a0a19c" background="#39474c"/>
  <style name="DiffSourceLine" foreground="#e10000" background="#272822"/>
  <style name="DiffSourceChar" foreground="#ff0000" background="#484739"/>
  <style name="DiffDestLine" foreground="#00e100" background="#272822"/>
  <style name="DiffDestChar" foreground="#00ff00" background="#484739"/>
  <style name="LogChangeLine" foreground="#c00000"/>
  <style name="Warning" underlineColor="#ffbe00" underlineStyle="SingleUnderline"/>
  <style name="WarningContext" underlineColor="#ffbe00" underlineStyle="DotLine"/>
  <style name="Error" underlineColor="#ff0000" underlineStyle="SingleUnderline"/>
  <style name="ErrorContext" underlineColor="#ff0000" underlineStyle="DotLine"/>
  <style name="Declaration" bold="true"/>
  <style name="FunctionDefinition"/>
  <style name="OutputArgument" italic="true"/>
</style-scheme>
```

Then in Tools - Options - Text Editor - Font & Colors you can select it in the dropdown menu.

### Build and clean steps :

You can add a custom build steps (e.g. ninja and -j110 -C out/Debug chrome) and add env variables (PATH and ICECC_VERSION) so you can use icecream just fine.