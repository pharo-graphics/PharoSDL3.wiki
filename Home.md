Welcome to the PharoSDL3 wiki!

The following snippet should serve to generate again the bindings using CIG:

(For the record: SDL v3.2.8; Pharo 12; CIG on [this commit](https://github.com/estebanlm/pharo-cig/commit/a054077949b6e325e7d2d9bbe706e7834be1b348)).

```smalltalk 
lib := CigCLibraryGenerator new.
lib
  prefix: 'S3';
  packageName: 'SDL3';
  libraryName: 'SDL3'.
lib
  cIncludePath: './';
  cIncludePath: './SDL';
  cIncludePath: '/usr/include'.

{'_Bool'. #bool.
'const _Bool'. #bool.
'signed char'. #char.
'wchar_t'. #int.
} pairsDo: [ :a :b |
	CigType typeMap at: a put: b ].


lib import: '/usr/include/stdint.h'.
lib import: './SDL/include/SDL3/SDL_assert.h'.
lib import: './SDL/include/SDL3/SDL_platform_defines.h'.
lib import: './SDL/include/SDL3/SDL_stdinc.h'.
lib import: './SDL/include/SDL3/SDL_properties.h'.
lib import: './SDL/include/SDL3/SDL_error.h'.

"basic utils (generally need only SDL_stdinc and SDL_error)"

lib import: './SDL/include/SDL3/SDL_version.h'.
lib import: './SDL/include/SDL3/SDL_init.h'.
lib import: './SDL/include/SDL3/SDL_time.h'.																		
lib import: './SDL/include/SDL3/SDL_timer.h'.
lib import: './SDL/include/SDL3/SDL_clipboard.h'.
lib import: './SDL/include/SDL3/SDL_cpuinfo.h'.
lib import: './SDL/include/SDL3/SDL_filesystem.h'.
lib import: './SDL/include/SDL3/SDL_misc.h'.


"video stuff"

lib import: './SDL/include/SDL3/SDL_endian.h'.
lib import: './SDL/include/SDL3/SDL_pixels.h'.
lib import: './SDL/include/SDL3/SDL_rect.h'.
lib import: './SDL/include/SDL3/SDL_blendmode.h'.
lib import: './SDL/include/SDL3/SDL_iostream.h'.
lib import: './SDL/include/SDL3/SDL_surface.h'.
lib import: './SDL/include/SDL3/SDL_video.h'.
lib import: './SDL/include/SDL3/SDL_render.h'.
lib import: './SDL/include/SDL3/SDL_gpu.h'.

"utils that need video"

lib import: './SDL/include/SDL3/SDL_dialog.h'.
lib import: './SDL/include/SDL3/SDL_messagebox.h'.

"input and events stuff"

lib import: './SDL/include/SDL3/SDL_sensor.h'.
lib import: './SDL/include/SDL3/SDL_mouse.h'.
lib import: './SDL/include/SDL3/SDL_touch.h'.
lib import: './SDL/include/SDL3/SDL_pen.h'.

lib import: './SDL/include/SDL3/SDL_scancode.h'.
lib import: './SDL/include/SDL3/SDL_keycode.h'.
lib import: './SDL/include/SDL3/SDL_keyboard.h'.

lib import: './SDL/include/SDL3/SDL_atomic.h'.
lib import: './SDL/include/SDL3/SDL_thread.h'.
lib import: './SDL/include/SDL3/SDL_mutex.h'.
lib import: './SDL/include/SDL3/SDL_audio.h'.

lib import: './SDL/include/SDL3/SDL_camera.h'.
lib import: './SDL/include/SDL3/SDL_power.h'.

lib import: './SDL/include/SDL3/SDL_guid.h'.
lib import: './SDL/include/SDL3/SDL_joystick.h'.

lib import: './SDL/include/SDL3/SDL_events.h'.

"other features"
lib import: './SDL/include/SDL3/SDL_asyncio.h'.
lib import: './SDL/include/SDL3/SDL_loadso.h'.
lib import: './SDL/include/SDL3/SDL_locale.h'.
lib import: './SDL/include/SDL3/SDL_platform.h'.
lib import: './SDL/include/SDL3/SDL_system.h'.
lib import: './SDL/include/SDL3/SDL_tray.h'.


"Generation signals an error, but the main work is done anyway:"
lib generate.

"Or log progress via:
logger := MemoryLogger new.
logger runDuring: [ lib generate ].
logger recordings asStringWithCr"


"After the error:"

S3SDL3Typedef initialize. "There was a problem with the order of variables in the generated #initialize... run it again."

"Re-try struct initialization. The result should be empty:"
Array streamContents: [ :stream |
	S3Structure allSubclassesDo: [ :each |
		[each rebuildFieldAccessors] onErrorDo: [
			stream nextPut: each ] ] ].

"Alternative to S3Enumeration class >> initialize"
S3Enumeration allSubclassesDo: #initializeEnumeration.

"Create S3SDLMappedEvent and make all events subclass of it with:"
evts := S3Structure subclasses select: [ :each | each name endsWith: 'Event' ].
evts := evts copyWithout: S3SDLMappedEvent.
evts do: [ :e | e superclass: S3SDLMappedEvent ]
```

