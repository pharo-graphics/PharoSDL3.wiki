Welcome to the PharoSDL3 wiki!

[PR/12](https://github.com/pharo-graphics/PharoSDL3/pull/12) serves as a basis for the next time we need to re-generate from scratch the FFI bindings.

Extra scripts post PR/12:

A. Events hierarchy: Add 2 intermediate abstract classes ([commit](https://github.com/pharo-graphics/PharoSDL3/commit/04c6b43f962c10c931435f60d076fdae870a1b8d)):
```smalltalk
superclass :=
	(SDL3MappedEvent << #SDL3WindowIDEvent
		slots: {};
		tag: 'Own';
		package: 'SDL3') install.

SDL3MappedEvent subclasses
	select: [ :each | each includesSelector: #windowID ]
	thenDo: [ :each | each superclass: superclass ].


superclass :=
	(SDL3MappedEvent << #SDL3MouseEvent
		slots: {};
		tag: 'Own';
		package: 'SDL3') install.

SDL3MappedEvent allSubclasses
	select: [ :each |
		(each name includesSubstring: 'Mouse')
		and: [ (each includesSelector: #which)
		and: [ (each includesSelector: #x) ] ] ]
	thenDo: [ :each | each superclass: superclass ]
```

B. Event hierarchy: delete unneeded API ([commit](https://github.com/pharo-graphics/PharoSDL3/commit/d41ca89450517c71f2e86653c282ed48204cc65d))
```smalltalk
SDL3MappedEvent allSubclassesDo: [ :each | each removeSelector: #type ].

(SDL3MappedEvent allSubclasses copyWithout: SDL3UserEvent) 
	do: [ :eachClass |
		(eachClass selectorsInProtocol: #'accessing - structure variables')
			select: [ :eachSelector | eachSelector last = $: ]
			thenDo: [ :eachSelector | eachClass removeSelector: eachSelector ] ].
```

C. Fix argument name from `_Bool` to `bool` ([commit](https://github.com/pharo-graphics/PharoSDL3/commit/91f3f2be3aefd46c017034f4c019546134100102))
```smalltalk
LibSDL3 compile: '_Bool '.
(ReRenameMethodRefactoring new
	model: (RBNamespace onEnvironment: LibSDL3 asEnvironment);
	renameMethod: #_Bool
	in: LibSDL3
	to: 'bool'
	permutation: #(  );
	renameChanges) execute.
LibSDL3 removeSelector: #bool
```