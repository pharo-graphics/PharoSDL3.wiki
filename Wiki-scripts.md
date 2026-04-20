This was the script used to generate [this Wiki page](https://github.com/pharo-graphics/PharoSDL3/wiki/Table-of-C-Function-and-Pharo-Selector):

```smalltalk
"
Metacello new
	baseline: 'FFICallBrowser';
	repository: 'github://tinchodias/FFICallBrowser';
	load.
"	
analysis := FFICallAnalyzer new
	methodSelectionBlock: [ :aFFICall |
		(aFFICall functionName beginsWith: 'SDL_') and: [
		(aFFICall functionName endsWith: '_dispose') not and: [
		aFFICall method package name beginsWith: 'SDL3'] ] ];
	run;
	newAnalysis.
	
analysis sortByFunctionName.

writeStream := '' writeStream.

analysis ffiCalls do: [ :each |
	writeStream << '| `'.
	writeStream << each functionName.
	writeStream << '` | `#'.
	writeStream << each method selector.
	writeStream << '` |'; lf.
 ].

writeStream contents.
```
