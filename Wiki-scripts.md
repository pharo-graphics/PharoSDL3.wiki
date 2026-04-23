This was the script used to generate other pages of this Wiki:

## Load dependency
```smalltalk
Metacello new
	baseline: 'FFICallBrowser';
	repository: 'github://tinchodias/FFICallBrowser';
	load.
```

## Tables
```smalltalk
"== General =="

analysis := FFICallAnalyzer new
	methodSelectionBlock: [ :aFFICall |
		(aFFICall functionName beginsWith: 'SDL_') and: [
		(aFFICall functionName endsWith: '_dispose') not and: [
		aFFICall method package name beginsWith: 'SDL3'] ] ];
	run;
	newAnalysis.
	
analysis sortByFunctionName.

"== LibSDL3 API =="
writeStream := '' writeStream.
writeStream
	<< '| C function | Pharo LibSDL3 selector |'; lf;
	<< '| - | - |'; lf.
analysis ffiCalls do: [ :each |
	writeStream << '| `'.
	writeStream << each functionName.
	writeStream << '` | `#'.
	writeStream << each method selector.
	writeStream << '` |'; lf ].
writeStream contents.


"== High-level API =="
callsByObject := Dictionary new.
analysis ffiCalls do: [ :each |
	each method senders
		select: [ :eachSender |
			{ SDL3BaseObject. SDL3BaseIDObject. SDL3Structure. SDL3Union} includesAny: eachSender origin allSuperclasses ]
		thenDo: [ :eachSender |
			(callsByObject at: eachSender origin name ifAbsentPut: [ Set new ])
				add: (each functionName -> eachSender) ] ].
writeStream := '' writeStream.
callsByObject keys sorted do: [ :eachName |
	writeStream
		lf;
		<< '## '; << eachName; lf; lf;
		<< '| C function | Pharo method |'; lf;
		<< '| - | - |'; lf.
	(callsByObject at: eachName) do: [ :eachAssoc |
		writeStream << '| `'.
		writeStream << eachAssoc key.
		writeStream << '` | `'.
		writeStream print: eachAssoc value.
		writeStream << '` |'; lf ] ].
writeStream contents.
```