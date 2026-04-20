SDL objects and structs such as `SDL_Window` or `SDL_Texture` are bound as object-oriented such as `SDL3Window` and `SDL3Texture`.
The related SDL functions are bound in `LibSDL3` but also many of them are provided as more idiomatic Smalltalk methods.

- **Accessors:** Getter and setter functions are converted to Smalltalk-style accessors by omitting the `Get` and `Set` prefixes.
  - `SDL_GetWindowFlags(window)` maps to `SDL3Window >> flags`
  - `SDL_SetWindowBordered(window, bordered)` maps to `SDL3Window >> bordered: bordered`
- **Output Parameters (Into):** When a function returns values via pointers (output parameters), the Pharo method typically uses the `Into` keyword in the selector.
  - `SDL_GetWindowSize(window, &w, &h)` maps to `SDL3Window >> getSizeIntoW:w h:h`
  - `SDL_GetRenderClipRect(renderer, &rect)` maps to `SDL3Renderer >> getRenderClipRectInto: rect`

You can explore this high-level API in the following tables.


## SDL3AudioDevice

| Function name | Pharo method |
| - | - |
| `SDL_OpenAudioDevice` | `SDL3AudioDevice>>#openSpec:` |
| `SDL_GetAudioDeviceChannelMap` | `SDL3AudioDevice>>#getChannelMapIntoCount:` |
| `SDL_IsAudioDevicePlayback` | `SDL3AudioDevice>>#isPlayback` |
| `SDL_AudioDevicePaused` | `SDL3AudioDevice>>#isPaused` |
| `SDL_GetAudioDeviceName` | `SDL3AudioDevice>>#name` |
| `SDL_GetAudioDeviceFormat` | `SDL3AudioDevice>>#millisecondsBufferSize` |
| `SDL_GetAudioDeviceFormat` | `SDL3AudioDevice>>#getFormatIntoSpec:sampleFrames:` |
| `SDL_GetAudioDeviceFormat` | `SDL3AudioDevice>>#formatSpec` |
| `SDL_GetAudioDeviceGain` | `SDL3AudioDevice>>#gain` |
| `SDL_BindAudioStreams` | `SDL3AudioDevice>>#bindAudioStreams:numStreams:` |
| `SDL_IsAudioDevicePhysical` | `SDL3AudioDevice>>#isPhysical` |
| `SDL_PauseAudioDevice` | `SDL3AudioDevice>>#pause` |
| `SDL_ResumeAudioDevice` | `SDL3AudioDevice>>#resume` |
| `SDL_SetAudioDeviceGain` | `SDL3AudioDevice>>#gain:` |
| `SDL_CloseAudioDevice` | `SDL3AudioDevice>>#close` |
| `SDL_SetAudioPostmixCallback` | `SDL3AudioDevice>>#audioPostmixCallback:userdata:` |
| `SDL_BindAudioStream` | `SDL3AudioDevice>>#bindAudioStream:` |
| `SDL_OpenAudioDeviceStream` | `SDL3AudioDevice>>#openStreamSpec:callback:userdata:` |

## SDL3AudioStream

| Function name | Pharo method |
| - | - |
| `SDL_DestroyAudioStream` | `SDL3AudioStream>>#destroy` |
| `SDL_SetAudioStreamPutCallback` | `SDL3AudioStream>>#putCallback:userdata:` |
| `SDL_UnbindAudioStream` | `SDL3AudioStream>>#unbind` |
| `SDL_SetAudioStreamFormat` | `SDL3AudioStream>>#formatSrcSpec:dstSpec:` |
| `SDL_GetAudioStreamOutputChannelMap` | `SDL3AudioStream>>#getOutputChannelMapIntoCount:` |
| `SDL_PutAudioStreamPlanarData` | `SDL3AudioStream>>#putPlanarDataChannelBuffers:numChannels:numSamples:` |
| `SDL_ResumeAudioStreamDevice` | `SDL3AudioStream>>#resumeDevice` |
| `SDL_AudioStreamDevicePaused` | `SDL3AudioStream>>#isDevicePaused` |
| `SDL_LockAudioStream` | `SDL3AudioStream>>#lock` |
| `SDL_UnlockAudioStream` | `SDL3AudioStream>>#unlock` |
| `SDL_GetAudioStreamAvailable` | `SDL3AudioStream>>#available` |
| `SDL_SetAudioStreamFrequencyRatio` | `SDL3AudioStream>>#frequencyRatio:` |
| `SDL_GetAudioStreamGain` | `SDL3AudioStream>>#gain` |
| `SDL_SetAudioStreamGain` | `SDL3AudioStream>>#gain:` |
| `SDL_GetAudioStreamDevice` | `SDL3AudioStream>>#deviceID` |
| `SDL_GetAudioStreamQueued` | `SDL3AudioStream>>#queued` |
| `SDL_GetAudioStreamProperties` | `SDL3AudioStream>>#properties` |
| `SDL_PutAudioStreamDataNoCopy` | `SDL3AudioStream>>#putDataNoCopyBuf:len:callback:userdata:` |
| `SDL_PutAudioStreamData` | `SDL3AudioStream>>#putDataBuf:len:` |
| `SDL_PauseAudioStreamDevice` | `SDL3AudioStream>>#pauseDevice` |
| `SDL_SetAudioStreamGetCallback` | `SDL3AudioStream>>#getCallback:userdata:` |
| `SDL_SetAudioStreamInputChannelMap` | `SDL3AudioStream>>#inputChannelMapChmap:count:` |
| `SDL_GetAudioStreamFormat` | `SDL3AudioStream>>#getFormatIntoSrcSpec:dstSpec:` |
| `SDL_ClearAudioStream` | `SDL3AudioStream>>#clear` |
| `SDL_GetAudioStreamFrequencyRatio` | `SDL3AudioStream>>#frequencyRatio` |
| `SDL_GetAudioStreamData` | `SDL3AudioStream>>#getDataIntoBuf:len:` |
| `SDL_GetAudioStreamInputChannelMap` | `SDL3AudioStream>>#getInputChannelMapIntoCount:` |
| `SDL_UnbindAudioStreams` | `SDL3AudioStream>>#unbindsNumStreams:` |
| `SDL_SetAudioStreamOutputChannelMap` | `SDL3AudioStream>>#outputChannelMapChmap:count:` |
| `SDL_FlushAudioStream` | `SDL3AudioStream>>#flush` |

## SDL3Camera

| Function name | Pharo method |
| - | - |
| `SDL_CloseCamera` | `SDL3Camera>>#close` |
| `SDL_GetCameraID` | `SDL3Camera>>#id` |
| `SDL_GetCameraProperties` | `SDL3Camera>>#properties` |
| `SDL_GetCameraFormat` | `SDL3Camera>>#getFormatIntoSpec:` |
| `SDL_GetCameraPermissionState` | `SDL3Camera>>#permissionState` |
| `SDL_AcquireCameraFrame` | `SDL3Camera>>#acquireFrameTimestampNS:` |
| `SDL_ReleaseCameraFrame` | `SDL3Camera>>#releaseFrame:` |

## SDL3Cursor

| Function name | Pharo method |
| - | - |
| `SDL_DestroyCursor` | `SDL3Cursor>>#destroy` |
| `SDL_SetCursor` | `SDL3Cursor>>#setActive` |

## SDL3Display

| Function name | Pharo method |
| - | - |
| `SDL_GetDisplayUsableBounds` | `SDL3Display>>#usableBounds` |
| `SDL_GetFullscreenDisplayModes` | `SDL3Display>>#fullscreenDisplayModes` |
| `SDL_free` | `SDL3Display>>#fullscreenDisplayModes` |
| `SDL_GetCurrentDisplayMode` | `SDL3Display>>#currentDisplayMode` |
| `SDL_GetDirect3D9AdapterIndex` | `SDL3Display>>#direct3D9AdapterIndex` |
| `SDL_GetNaturalDisplayOrientation` | `SDL3Display>>#naturalDisplayOrientation` |
| `SDL_GetDesktopDisplayMode` | `SDL3Display>>#desktopDisplayMode` |
| `SDL_GetDisplayContentScale` | `SDL3Display>>#contentScale` |
| `SDL_GetClosestFullscreenDisplayMode` | `SDL3Display>>#getClosestFullscreenDisplayModeIntoW:h:refreshRate:includeHighDensityModes:closest:` |
| `SDL_GetDisplayBounds` | `SDL3Display>>#bounds` |
| `SDL_GetDXGIOutputInfo` | `SDL3Display>>#getDXGIOutputInfoIntoAdapterIndex:outputIndex:` |
| `SDL_GetDisplayName` | `SDL3Display>>#name` |
| `SDL_GetCurrentDisplayOrientation` | `SDL3Display>>#currentDisplayOrientation` |
| `SDL_GetDisplayProperties` | `SDL3Display>>#propertiesID` |

## SDL3Environment

| Function name | Pharo method |
| - | - |
| `SDL_UnsetEnvironmentVariable` | `SDL3Environment>>#unsetVariableEnvName:` |
| `SDL_DestroyEnvironment` | `SDL3Environment>>#destroy` |
| `SDL_GetEnvironmentVariable` | `SDL3Environment>>#getVariableEnvIntoName:` |
| `SDL_SetEnvironmentVariable` | `SDL3Environment>>#variableEnvName:value:overwrite:` |
| `SDL_GetEnvironmentVariables` | `SDL3Environment>>#variables` |

## SDL3GPUCommandBuffer

| Function name | Pharo method |
| - | - |
| `SDL_BeginGPUCopyPass` | `SDL3GPUCommandBuffer>>#beginGPUCopyPass` |
| `SDL_PushGPUVertexUniformData` | `SDL3GPUCommandBuffer>>#pushGPUVertexUniformDataSlotIndex:data:length:` |
| `SDL_BlitGPUTexture` | `SDL3GPUCommandBuffer>>#blitGPUTextureInfo:` |
| `SDL_PopGPUDebugGroup` | `SDL3GPUCommandBuffer>>#popGPUDebugGroup` |
| `SDL_SubmitGPUCommandBuffer` | `SDL3GPUCommandBuffer>>#submit` |
| `SDL_BeginGPURenderPass` | `SDL3GPUCommandBuffer>>#beginGPURenderPassColorTargetInfos:numColorTargets:depthStencilTargetInfo:` |
| `SDL_SubmitGPUCommandBufferAndAcquireFence` | `SDL3GPUCommandBuffer>>#submitAndAcquireFence` |
| `SDL_InsertGPUDebugLabel` | `SDL3GPUCommandBuffer>>#insertGPUDebugLabelText:` |
| `SDL_CancelGPUCommandBuffer` | `SDL3GPUCommandBuffer>>#cancel` |
| `SDL_GenerateMipmapsForGPUTexture` | `SDL3GPUCommandBuffer>>#generateMipmapsForGPUTexture:` |
| `SDL_BeginGPUComputePass` | `SDL3GPUCommandBuffer>>#beginGPUComputePassStorageTextureBindings:numStorageTextureBindings:storageBufferBindings:numStorageBufferBindings:` |
| `SDL_AcquireGPUSwapchainTexture` | `SDL3GPUCommandBuffer>>#acquireGPUSwapchainTextureForWindow:into:width:height:` |
| `SDL_WaitAndAcquireGPUSwapchainTexture` | `SDL3GPUCommandBuffer>>#waitAndAcquireGPUSwapchainTextureForWindow:into:width:height:` |
| `SDL_PushGPUDebugGroup` | `SDL3GPUCommandBuffer>>#pushGPUDebugGroupName:` |
| `SDL_PushGPUFragmentUniformData` | `SDL3GPUCommandBuffer>>#pushGPUFragmentUniformDataSlotIndex:data:length:` |
| `SDL_PushGPUComputeUniformData` | `SDL3GPUCommandBuffer>>#pushGPUComputeUniformDataSlotIndex:data:length:` |

## SDL3GPUComputePass

| Function name | Pharo method |
| - | - |
| `SDL_BindGPUComputeSamplers` | `SDL3GPUComputePass>>#bindGPUComputeSamplersFirstSlot:textureSamplerBindings:numBindings:` |
| `SDL_DispatchGPUCompute` | `SDL3GPUComputePass>>#dispatchGPUComputeGroupcountX:groupcountY:groupcountZ:` |
| `SDL_DispatchGPUComputeIndirect` | `SDL3GPUComputePass>>#dispatchGPUComputeIndirectBuffer:offset:` |
| `SDL_BindGPUComputeStorageBuffers` | `SDL3GPUComputePass>>#bindGPUComputeStorageBuffersFirstSlot:storageBuffers:numBindings:` |
| `SDL_BindGPUComputePipeline` | `SDL3GPUComputePass>>#bindGPUComputePipeline:` |
| `SDL_EndGPUComputePass` | `SDL3GPUComputePass>>#end` |
| `SDL_BindGPUComputeStorageTextures` | `SDL3GPUComputePass>>#bindGPUComputeStorageTexturesFirstSlot:storageTextures:numBindings:` |

## SDL3GPUCopyPass

| Function name | Pharo method |
| - | - |
| `SDL_EndGPUCopyPass` | `SDL3GPUCopyPass>>#end` |
| `SDL_DownloadFromGPUBuffer` | `SDL3GPUCopyPass>>#downloadFromGPUBufferSource:destination:` |
| `SDL_CopyGPUBufferToBuffer` | `SDL3GPUCopyPass>>#copyGPUBufferToBufferSource:destination:size:cycle:` |
| `SDL_CopyGPUTextureToTexture` | `SDL3GPUCopyPass>>#copyGPUTextureToTextureSource:destination:w:h:d:cycle:` |
| `SDL_UploadToGPUTexture` | `SDL3GPUCopyPass>>#uploadToGPUTextureSource:destination:cycle:` |
| `SDL_DownloadFromGPUTexture` | `SDL3GPUCopyPass>>#downloadFromGPUTextureSource:destination:` |
| `SDL_UploadToGPUBuffer` | `SDL3GPUCopyPass>>#uploadToGPUBufferSource:destination:cycle:` |

## SDL3GPUDevice

| Function name | Pharo method |
| - | - |
| `SDL_CreateGPUTexture` | `SDL3GPUDevice>>#newGPUTextureCreateinfo:` |
| `SDL_ReleaseWindowFromGPUDevice` | `SDL3GPUDevice>>#releaseWindow:` |
| `SDL_WindowSupportsGPUPresentMode` | `SDL3GPUDevice>>#windowSupportsGPUPresentModeWindow:presentMode:` |
| `SDL_WaitForGPUIdle` | `SDL3GPUDevice>>#waitForGPUIdle` |
| `SDL_ReleaseGPUTransferBuffer` | `SDL3GPUDevice>>#releaseGPUTransferBuffer:` |
| `SDL_CreateGPUBuffer` | `SDL3GPUDevice>>#newGPUBufferCreateinfo:` |
| `SDL_ClaimWindowForGPUDevice` | `SDL3GPUDevice>>#claimWindow:` |
| `SDL_MapGPUTransferBuffer` | `SDL3GPUDevice>>#mapGPUTransferBuffer:cycle:` |
| `SDL_CreateGPUGraphicsPipeline` | `SDL3GPUDevice>>#newGPUGraphicsPipelineCreateinfo:` |
| `SDL_SetGPUTextureName` | `SDL3GPUDevice>>#gpuTextureNameTexture:text:` |
| `SDL_ReleaseGPUSampler` | `SDL3GPUDevice>>#releaseGPUSampler:` |
| `SDL_QueryGPUFence` | `SDL3GPUDevice>>#queryGPUFence:` |
| `SDL_ReleaseGPUComputePipeline` | `SDL3GPUDevice>>#releaseGPUComputePipeline:` |
| `SDL_ReleaseGPUGraphicsPipeline` | `SDL3GPUDevice>>#releaseGPUGraphicsPipeline:` |
| `SDL_GetGPUDeviceProperties` | `SDL3GPUDevice>>#properties` |
| `SDL_SetGPUBufferName` | `SDL3GPUDevice>>#gpuBufferNameBuffer:text:` |
| `SDL_SetGPUSwapchainParameters` | `SDL3GPUDevice>>#gpuSwapchainParametersWindow:swapchainComposition:presentMode:` |
| `SDL_ReleaseGPUBuffer` | `SDL3GPUDevice>>#releaseGPUBuffer:` |
| `SDL_CreateGPURenderer` | `SDL3GPUDevice>>#newGPURendererWindow:` |
| `SDL_ReleaseGPUTexture` | `SDL3GPUDevice>>#releaseGPUTexture:` |
| `SDL_ReleaseGPUFence` | `SDL3GPUDevice>>#releaseGPUFence:` |
| `SDL_GetGPUSwapchainTextureFormat` | `SDL3GPUDevice>>#getGPUSwapchainTextureFormatIntoWindow:` |
| `SDL_CreateGPUTransferBuffer` | `SDL3GPUDevice>>#newGPUTransferBufferCreateinfo:` |
| `SDL_UnmapGPUTransferBuffer` | `SDL3GPUDevice>>#unmapGPUTransferBuffer:` |
| `SDL_CreateGPUComputePipeline` | `SDL3GPUDevice>>#newGPUComputePipelineCreateinfo:` |
| `SDL_WaitForGPUSwapchain` | `SDL3GPUDevice>>#waitForGPUSwapchainWindow:` |
| `SDL_SetGPUAllowedFramesInFlight` | `SDL3GPUDevice>>#gpuAllowedFramesInFlightAllowedFramesInFlight:` |
| `SDL_GPUTextureSupportsSampleCount` | `SDL3GPUDevice>>#gpuTextureSupportsSampleCountFormat:sampleCount:` |
| `SDL_WindowSupportsGPUSwapchainComposition` | `SDL3GPUDevice>>#windowSupportsGPUSwapchainCompositionWindow:swapchainComposition:` |
| `SDL_CreateGPUShader` | `SDL3GPUDevice>>#newGPUShaderCreateinfo:` |
| `SDL_CreateGPUSampler` | `SDL3GPUDevice>>#newGPUSamplerCreateinfo:` |
| `SDL_WaitForGPUFences` | `SDL3GPUDevice>>#waitForGPUFencesWaitAll:fences:numFences:` |
| `SDL_GetGPUDeviceDriver` | `SDL3GPUDevice>>#driver` |
| `SDL_GPUTextureSupportsFormat` | `SDL3GPUDevice>>#gpuTextureSupportsFormat:type:usage:` |
| `SDL_GetGPUShaderFormats` | `SDL3GPUDevice>>#gpuShaderFormats` |
| `SDL_AcquireGPUCommandBuffer` | `SDL3GPUDevice>>#acquireGPUCommandBuffer` |
| `SDL_ReleaseGPUShader` | `SDL3GPUDevice>>#releaseGPUShader:` |
| `SDL_DestroyGPUDevice` | `SDL3GPUDevice>>#destroy` |

## SDL3GPURenderPass

| Function name | Pharo method |
| - | - |
| `SDL_BindGPUFragmentStorageBuffers` | `SDL3GPURenderPass>>#bindGPUFragmentStorageBuffersFirstSlot:storageBuffers:numBindings:` |
| `SDL_BindGPUFragmentSamplers` | `SDL3GPURenderPass>>#bindGPUFragmentSamplersFirstSlot:textureSamplerBindings:numBindings:` |
| `SDL_BindGPUVertexStorageTextures` | `SDL3GPURenderPass>>#bindGPUVertexStorageTexturesFirstSlot:storageTextures:numBindings:` |
| `SDL_BindGPUGraphicsPipeline` | `SDL3GPURenderPass>>#bindGPUGraphicsPipeline:` |
| `SDL_DrawGPUIndexedPrimitivesIndirect` | `SDL3GPURenderPass>>#drawGPUIndexedPrimitivesIndirectBuffer:offset:drawCount:` |
| `SDL_BindGPUIndexBuffer` | `SDL3GPURenderPass>>#bindGPUIndexBufferBinding:indexElementSize:` |
| `SDL_DrawGPUPrimitives` | `SDL3GPURenderPass>>#drawGPUPrimitivesNumVertices:numInstances:firstVertex:firstInstance:` |
| `SDL_DrawGPUPrimitivesIndirect` | `SDL3GPURenderPass>>#drawGPUPrimitivesIndirectBuffer:offset:drawCount:` |
| `SDL_SetGPUScissor` | `SDL3GPURenderPass>>#scissor:` |
| `SDL_DrawGPUIndexedPrimitives` | `SDL3GPURenderPass>>#drawGPUIndexedPrimitivesNumIndices:numInstances:firstIndex:vertexOffset:firstInstance:` |
| `SDL_SetGPUStencilReference` | `SDL3GPURenderPass>>#stencilReference:` |
| `SDL_SetGPUViewport` | `SDL3GPURenderPass>>#viewport:` |
| `SDL_BindGPUVertexSamplers` | `SDL3GPURenderPass>>#bindGPUVertexSamplersFirstSlot:textureSamplerBindings:numBindings:` |
| `SDL_BindGPUVertexStorageBuffers` | `SDL3GPURenderPass>>#bindGPUVertexStorageBuffersFirstSlot:storageBuffers:numBindings:` |
| `SDL_EndGPURenderPass` | `SDL3GPURenderPass>>#end` |
| `SDL_BindGPUFragmentStorageTextures` | `SDL3GPURenderPass>>#bindGPUFragmentStorageTexturesFirstSlot:storageTextures:numBindings:` |
| `SDL_SetGPUBlendConstants` | `SDL3GPURenderPass>>#blendConstants:` |
| `SDL_BindGPUVertexBuffers` | `SDL3GPURenderPass>>#bindGPUVertexBuffersFirstSlot:bindings:numBindings:` |

## SDL3GPURenderState

| Function name | Pharo method |
| - | - |
| `SDL_DestroyGPURenderState` | `SDL3GPURenderState>>#destroy` |
| `SDL_SetGPURenderStateFragmentUniforms` | `SDL3GPURenderState>>#fragmentUniformsSlotIndex:data:length:` |

## SDL3Gamepad

| Function name | Pharo method |
| - | - |
| `SDL_GetGamepadAxis` | `SDL3Gamepad>>#getAxisInto:` |
| `SDL_GetGamepadProductVersion` | `SDL3Gamepad>>#productVersion` |
| `SDL_GetGamepadMapping` | `SDL3Gamepad>>#mapping` |
| `SDL_GetGamepadButton` | `SDL3Gamepad>>#getButtonInto:` |
| `SDL_SetGamepadPlayerIndex` | `SDL3Gamepad>>#playerIndexPlayerIndex:` |
| `SDL_GetGamepadType` | `SDL3Gamepad>>#type` |
| `SDL_GetGamepadSteamHandle` | `SDL3Gamepad>>#steamHandle` |
| `SDL_GetGamepadSerial` | `SDL3Gamepad>>#serial` |
| `SDL_GetGamepadConnectionState` | `SDL3Gamepad>>#connectionState` |
| `SDL_SetGamepadSensorEnabled` | `SDL3Gamepad>>#sensorEnabledType:enabled:` |
| `SDL_GetGamepadPath` | `SDL3Gamepad>>#path` |
| `SDL_GamepadHasSensor` | `SDL3Gamepad>>#hasSensorType:` |
| `SDL_GetGamepadVendor` | `SDL3Gamepad>>#vendor` |
| `SDL_GetGamepadName` | `SDL3Gamepad>>#name` |
| `SDL_GetNumGamepadTouchpadFingers` | `SDL3Gamepad>>#getNumTouchpadFingersIntoTouchpad:` |
| `SDL_GetGamepadFirmwareVersion` | `SDL3Gamepad>>#firmwareVersion` |
| `SDL_GamepadHasAxis` | `SDL3Gamepad>>#hasAxis:` |
| `SDL_GetRealGamepadType` | `SDL3Gamepad>>#realType` |
| `SDL_GetGamepadProduct` | `SDL3Gamepad>>#product` |
| `SDL_GetGamepadPlayerIndex` | `SDL3Gamepad>>#playerIndex` |
| `SDL_GetGamepadPowerInfo` | `SDL3Gamepad>>#getPowerInfoIntoPercent:` |
| `SDL_GetGamepadID` | `SDL3Gamepad>>#id` |
| `SDL_RumbleGamepadTriggers` | `SDL3Gamepad>>#rumbleTriggersLeftRumble:rightRumble:durationMs:` |
| `SDL_GetGamepadProperties` | `SDL3Gamepad>>#properties` |
| `SDL_GamepadSensorEnabled` | `SDL3Gamepad>>#sensorEnabledType:` |
| `SDL_CloseGamepad` | `SDL3Gamepad>>#close` |
| `SDL_GetGamepadBindings` | `SDL3Gamepad>>#getBindingsIntoCount:` |
| `SDL_GetNumGamepadTouchpads` | `SDL3Gamepad>>#numberOfTouchpads` |
| `SDL_SetGamepadLED` | `SDL3Gamepad>>#ledRed:green:blue:` |
| `SDL_GetGamepadTouchpadFinger` | `SDL3Gamepad>>#getTouchpadFingerIntoTouchpad:finger:down:x:y:pressure:` |
| `SDL_GetGamepadJoystick` | `SDL3Gamepad>>#joystick` |
| `SDL_GetGamepadButtonLabel` | `SDL3Gamepad>>#getButtonLabelIntoButton:` |
| `SDL_GetGamepadSensorData` | `SDL3Gamepad>>#getSensorDataIntoType:data:numValues:` |
| `SDL_GetGamepadAppleSFSymbolsNameForButton` | `SDL3Gamepad>>#getAppleSFSymbolsNameForButtonInto:` |
| `SDL_GamepadConnected` | `SDL3Gamepad>>#connected` |
| `SDL_GamepadHasButton` | `SDL3Gamepad>>#hasButton:` |
| `SDL_GetGamepadAppleSFSymbolsNameForAxis` | `SDL3Gamepad>>#getAppleSFSymbolsNameForAxisInto:` |
| `SDL_GetGamepadSensorDataRate` | `SDL3Gamepad>>#getSensorDataRateIntoType:` |
| `SDL_RumbleGamepad` | `SDL3Gamepad>>#rumbleLowFrequencyRumble:highFrequencyRumble:durationMs:` |
| `SDL_SendGamepadEffect` | `SDL3Gamepad>>#sendEffectData:size:` |

## SDL3Haptic

| Function name | Pharo method |
| - | - |
| `SDL_GetMaxHapticEffects` | `SDL3Haptic>>#maxEffects` |
| `SDL_StopHapticEffects` | `SDL3Haptic>>#stopEffects` |
| `SDL_SetHapticAutocenter` | `SDL3Haptic>>#autocenter:` |
| `SDL_StopHapticEffect` | `SDL3Haptic>>#stopEffect:` |
| `SDL_GetHapticFeatures` | `SDL3Haptic>>#features` |
| `SDL_GetHapticID` | `SDL3Haptic>>#id` |
| `SDL_RunHapticEffect` | `SDL3Haptic>>#runEffect:iterations:` |
| `SDL_DestroyHapticEffect` | `SDL3Haptic>>#destroyEffect:` |
| `SDL_SetHapticGain` | `SDL3Haptic>>#gain:` |
| `SDL_PauseHaptic` | `SDL3Haptic>>#pause` |
| `SDL_InitHapticRumble` | `SDL3Haptic>>#initRumble` |
| `SDL_UpdateHapticEffect` | `SDL3Haptic>>#updateEffect:data:` |
| `SDL_GetNumHapticAxes` | `SDL3Haptic>>#numberOfAxes` |
| `SDL_ResumeHaptic` | `SDL3Haptic>>#resume` |
| `SDL_GetHapticName` | `SDL3Haptic>>#name` |
| `SDL_HapticRumbleSupported` | `SDL3Haptic>>#rumbleSupported` |
| `SDL_GetHapticEffectStatus` | `SDL3Haptic>>#getEffectStatusIntoEffect:` |
| `SDL_PlayHapticRumble` | `SDL3Haptic>>#playRumbleStrength:length:` |
| `SDL_GetMaxHapticEffectsPlaying` | `SDL3Haptic>>#maxEffectsPlaying` |
| `SDL_StopHapticRumble` | `SDL3Haptic>>#stopRumble` |
| `SDL_CloseHaptic` | `SDL3Haptic>>#close` |
| `SDL_CreateHapticEffect` | `SDL3Haptic>>#newEffect:` |
| `SDL_HapticEffectSupported` | `SDL3Haptic>>#effectSupportedEffect:` |

## SDL3IOStream

| Function name | Pharo method |
| - | - |
| `SDL_WriteS64LE` | `SDL3IOStream>>#writeS64LEValue:` |
| `SDL_LoadPNG_IO` | `SDL3IOStream>>#loadPNGCloseio:` |
| `SDL_ReadU64BE` | `SDL3IOStream>>#readU64BEValue:` |
| `SDL_GetIOSize` | `SDL3IOStream>>#ioSize` |
| `SDL_WriteU16BE` | `SDL3IOStream>>#writeU16BEValue:` |
| `SDL_ReadU16LE` | `SDL3IOStream>>#readU16LEValue:` |
| `SDL_ReadS8` | `SDL3IOStream>>#readS8Value:` |
| `SDL_LoadSurface_IO` | `SDL3IOStream>>#loadSurfaceCloseio:` |
| `SDL_ReadS32LE` | `SDL3IOStream>>#readS32LEValue:` |
| `SDL_WriteU32BE` | `SDL3IOStream>>#writeU32BEValue:` |
| `SDL_WriteU64LE` | `SDL3IOStream>>#writeU64LEValue:` |
| `SDL_CloseIO` | `SDL3IOStream>>#closeIO` |
| `SDL_LoadBMP_IO` | `SDL3IOStream>>#loadBMPCloseio:` |
| `SDL_SeekIO` | `SDL3IOStream>>#seekOffset:whence:` |
| `SDL_ReadS16BE` | `SDL3IOStream>>#readS16BEValue:` |
| `SDL_FlushIO` | `SDL3IOStream>>#flushIO` |
| `SDL_ReadU32LE` | `SDL3IOStream>>#readU32LEValue:` |
| `SDL_WriteU8` | `SDL3IOStream>>#writeU8Value:` |
| `SDL_WriteS64BE` | `SDL3IOStream>>#writeS64BEValue:` |
| `SDL_ReadS32BE` | `SDL3IOStream>>#readS32BEValue:` |
| `SDL_GetIOProperties` | `SDL3IOStream>>#ioProperties` |
| `SDL_WriteIO` | `SDL3IOStream>>#writePtr:size:` |
| `SDL_ReadS64LE` | `SDL3IOStream>>#readS64LEValue:` |
| `SDL_WriteS16LE` | `SDL3IOStream>>#writeS16LEValue:` |
| `SDL_WriteS32LE` | `SDL3IOStream>>#writeS32LEValue:` |
| `SDL_ReadU16BE` | `SDL3IOStream>>#readU16BEValue:` |
| `SDL_TellIO` | `SDL3IOStream>>#tellIO` |
| `SDL_WriteU64BE` | `SDL3IOStream>>#writeU64BEValue:` |
| `SDL_ReadU32BE` | `SDL3IOStream>>#readU32BEValue:` |
| `SDL_WriteU16LE` | `SDL3IOStream>>#writeU16LEValue:` |
| `SDL_GetIOStatus` | `SDL3IOStream>>#ioStatus` |
| `SDL_LoadWAV_IO` | `SDL3IOStream>>#loadWAVCloseio:spec:audioBuf:audioLen:` |
| `SDL_ReadU8` | `SDL3IOStream>>#readU8Value:` |
| `SDL_SaveFile_IO` | `SDL3IOStream>>#saveFileData:datasize:closeio:` |
| `SDL_WriteS16BE` | `SDL3IOStream>>#writeS16BEValue:` |
| `SDL_ReadIO` | `SDL3IOStream>>#readPtr:size:` |
| `SDL_ReadU64LE` | `SDL3IOStream>>#readU64LEValue:` |
| `SDL_WriteS8` | `SDL3IOStream>>#writeS8Value:` |
| `SDL_ReadS64BE` | `SDL3IOStream>>#readS64BEValue:` |
| `SDL_WriteU32LE` | `SDL3IOStream>>#writeU32LEValue:` |
| `SDL_ReadS16LE` | `SDL3IOStream>>#readS16LEValue:` |
| `SDL_AddGamepadMappingsFromIO` | `SDL3IOStream>>#addGamepadMappingsFromCloseio:` |
| `SDL_WriteS32BE` | `SDL3IOStream>>#writeS32BEValue:` |
| `SDL_LoadFile_IO` | `SDL3IOStream>>#loadFileDatasize:closeio:` |

## SDL3Joystick

| Function name | Pharo method |
| - | - |
| `SDL_IsJoystickHaptic` | `SDL3Joystick>>#isHaptic` |
| `SDL_GetJoystickConnectionState` | `SDL3Joystick>>#connectionState` |
| `SDL_OpenHapticFromJoystick` | `SDL3Joystick>>#openHapticFrom` |
| `SDL_GetJoystickID` | `SDL3Joystick>>#id` |
| `SDL_SetJoystickLED` | `SDL3Joystick>>#ledRed:green:blue:` |
| `SDL_GetJoystickPlayerIndex` | `SDL3Joystick>>#playerIndex` |
| `SDL_CloseJoystick` | `SDL3Joystick>>#close` |
| `SDL_GetJoystickSerial` | `SDL3Joystick>>#serial` |
| `SDL_GetJoystickProperties` | `SDL3Joystick>>#properties` |
| `SDL_RumbleJoystickTriggers` | `SDL3Joystick>>#rumbleTriggersLeftRumble:rightRumble:durationMs:` |
| `SDL_GetNumJoystickButtons` | `SDL3Joystick>>#numButtons` |
| `SDL_GetJoystickVendor` | `SDL3Joystick>>#vendor` |
| `SDL_GetJoystickProductVersion` | `SDL3Joystick>>#productVersion` |
| `SDL_GetJoystickAxisInitialState` | `SDL3Joystick>>#getAxisInitialStateIntoAxis:state:` |
| `SDL_GetJoystickProduct` | `SDL3Joystick>>#product` |
| `SDL_GetJoystickButton` | `SDL3Joystick>>#getButtonInto:` |
| `SDL_SetJoystickPlayerIndex` | `SDL3Joystick>>#playerIndexPlayerIndex:` |
| `SDL_SendJoystickEffect` | `SDL3Joystick>>#sendEffectData:size:` |
| `SDL_GetJoystickHat` | `SDL3Joystick>>#getHatInto:` |
| `SDL_SetJoystickVirtualBall` | `SDL3Joystick>>#virtualBall:xrel:yrel:` |
| `SDL_GetJoystickPowerInfo` | `SDL3Joystick>>#getPowerInfoIntoPercent:` |
| `SDL_SetJoystickVirtualButton` | `SDL3Joystick>>#virtualButton:down:` |
| `SDL_SetJoystickVirtualAxis` | `SDL3Joystick>>#virtualAxis:value:` |
| `SDL_GetJoystickBall` | `SDL3Joystick>>#getBallInto:dx:dy:` |
| `SDL_RumbleJoystick` | `SDL3Joystick>>#rumbleLowFrequencyRumble:highFrequencyRumble:durationMs:` |
| `SDL_GetJoystickAxis` | `SDL3Joystick>>#getAxisInto:` |
| `SDL_GetJoystickType` | `SDL3Joystick>>#type` |
| `SDL_GetNumJoystickHats` | `SDL3Joystick>>#numHats` |
| `SDL_SetJoystickVirtualHat` | `SDL3Joystick>>#virtualHat:value:` |
| `SDL_GetJoystickGUID` | `SDL3Joystick>>#guid` |
| `SDL_GetNumJoystickAxes` | `SDL3Joystick>>#numAxes` |
| `SDL_GetJoystickName` | `SDL3Joystick>>#name` |
| `SDL_GetNumJoystickBalls` | `SDL3Joystick>>#numBalls` |
| `SDL_JoystickConnected` | `SDL3Joystick>>#connected` |
| `SDL_GetJoystickPath` | `SDL3Joystick>>#path` |
| `SDL_GetJoystickFirmwareVersion` | `SDL3Joystick>>#firmwareVersion` |
| `SDL_SendJoystickVirtualSensorData` | `SDL3Joystick>>#sendVirtualSensorDataType:sensorTimestamp:data:numValues:` |
| `SDL_SetJoystickVirtualTouchpad` | `SDL3Joystick>>#virtualTouchpad:finger:down:x:y:pressure:` |

## SDL3Palette

| Function name | Pharo method |
| - | - |
| `SDL_DestroyPalette` | `SDL3Palette>>#destroy` |
| `SDL_SetPaletteColors` | `SDL3Palette>>#colors:firstcolor:ncolors:` |

## SDL3PropertyGroup

| Function name | Pharo method |
| - | - |
| `SDL_ClearProperty` | `SDL3PropertyGroup>>#removeKey:` |
| `SDL_CreateProcessWithProperties` | `SDL3PropertyGroup>>#newProcess` |
| `SDL_CreateGPUDeviceWithProperties` | `SDL3PropertyGroup>>#newGPUDevice` |
| `SDL_GPUSupportsProperties` | `SDL3PropertyGroup>>#doesGPUSupportProperties` |
| `SDL_CreateWindowWithProperties` | `SDL3PropertyGroup>>#newWindow` |
| `SDL_DestroyProperties` | `SDL3PropertyGroup>>#destroy` |
| `SDL_CreateRendererWithProperties` | `SDL3PropertyGroup>>#newRenderer` |
| `SDL_GetNumberProperty` | `SDL3PropertyGroup>>#numberAt:ifAbsent:` |
| `SDL_SetStringProperty` | `SDL3PropertyGroup>>#stringAt:put:` |
| `SDL_GetFloatProperty` | `SDL3PropertyGroup>>#floatAt:ifAbsent:` |
| `SDL_LockProperties` | `SDL3PropertyGroup>>#lock` |
| `SDL_GetStringProperty` | `SDL3PropertyGroup>>#stringAt:ifAbsent:` |
| `SDL_SetNumberProperty` | `SDL3PropertyGroup>>#numberAt:put:` |
| `SDL_EnumerateProperties` | `SDL3PropertyGroup>>#enumerateCallback:userdata:` |
| `SDL_SetPointerPropertyWithCleanup` | `SDL3PropertyGroup>>#pointerWithCleanupAt:put:cleanup:userdata:` |
| `SDL_CopyProperties` | `SDL3PropertyGroup>>#copyTo:` |
| `SDL_SetBooleanProperty` | `SDL3PropertyGroup>>#booleanAt:put:` |
| `SDL_GetBooleanProperty` | `SDL3PropertyGroup>>#booleanAt:ifAbsent:` |
| `SDL_GetPointerProperty` | `SDL3PropertyGroup>>#pointerAt:ifAbsent:` |
| `SDL_SetPointerProperty` | `SDL3PropertyGroup>>#pointerAt:put:` |
| `SDL_UnlockProperties` | `SDL3PropertyGroup>>#unlock` |
| `SDL_CreateThreadWithProperties` | `SDL3PropertyGroup>>#newThread` |
| `SDL_GetPropertyType` | `SDL3PropertyGroup>>#typeAt:` |
| `SDL_SetFloatProperty` | `SDL3PropertyGroup>>#floatAt:put:` |
| `SDL_HasProperty` | `SDL3PropertyGroup>>#includesKey:` |

## SDL3Renderer

| Function name | Pharo method |
| - | - |
| `SDL_RenderCoordinatesToWindow` | `SDL3Renderer>>#convertRenderCoordinatesToWindowX:y:intoWindowX:windowY:` |
| `SDL_CreateTextureFromSurface` | `SDL3Renderer>>#newTextureFromSurface:` |
| `SDL_SetRenderLogicalPresentation` | `SDL3Renderer>>#renderLogicalPresentationW:h:mode:` |
| `SDL_GetRenderSafeArea` | `SDL3Renderer>>#getRenderSafeAreaIntoRect:` |
| `SDL_RenderGeometry` | `SDL3Renderer>>#renderGeometryTexture:vertices:numVertices:indices:numIndices:` |
| `SDL_DestroyRenderer` | `SDL3Renderer>>#destroy` |
| `SDL_GetRenderDrawBlendMode` | `SDL3Renderer>>#getRenderDrawBlendModeIntoBlendMode:` |
| `SDL_GetRenderScale` | `SDL3Renderer>>#getScaleIntoX:y:` |
| `SDL_GetRendererProperties` | `SDL3Renderer>>#properties` |
| `SDL_SetRenderDrawColorFloat` | `SDL3Renderer>>#renderDrawColorFloatR:g:b:a:` |
| `SDL_SetRenderDrawBlendMode` | `SDL3Renderer>>#renderDrawBlendMode:` |
| `SDL_SetRenderScale` | `SDL3Renderer>>#renderScaleX:scaleY:` |
| `SDL_RenderTextureRotated` | `SDL3Renderer>>#renderTextureRotatedTexture:srcrect:dstrect:angle:center:flip:` |
| `SDL_SetRenderTarget` | `SDL3Renderer>>#renderTargetTexture:` |
| `SDL_GetRenderMetalCommandEncoder` | `SDL3Renderer>>#renderMetalCommandEncoder` |
| `SDL_RenderPoints` | `SDL3Renderer>>#renderPoints:count:` |
| `SDL_RenderFillRect` | `SDL3Renderer>>#renderFillRect:` |
| `SDL_GetRenderWindow` | `SDL3Renderer>>#renderWindow` |
| `SDL_GetRenderLogicalPresentation` | `SDL3Renderer>>#getRenderLogicalPresentationIntoW:h:mode:` |
| `SDL_RenderLine` | `SDL3Renderer>>#renderLineX1:y1:x2:y2:` |
| `SDL_GetDefaultTextureScaleMode` | `SDL3Renderer>>#getDefaultTextureScaleModeIntoScaleMode:` |
| `SDL_GetRenderDrawColor` | `SDL3Renderer>>#getRenderDrawColorIntoR:g:b:a:` |
| `SDL_RenderTexture` | `SDL3Renderer>>#renderTexture:srcrect:dstrect:` |
| `SDL_RenderTexture9Grid` | `SDL3Renderer>>#renderTexture9GridTexture:srcrect:leftWidth:rightWidth:topHeight:bottomHeight:scale:dstrect:` |
| `SDL_CreateTexture` | `SDL3Renderer>>#newTextureFormat:access:w:h:` |
| `SDL_GetRenderMetalLayer` | `SDL3Renderer>>#renderMetalLayer` |
| `SDL_ConvertEventToRenderCoordinates` | `SDL3Renderer>>#convertEventToRenderCoordinatesEvent:` |
| `SDL_RenderClear` | `SDL3Renderer>>#renderClear` |
| `SDL_RenderClipEnabled` | `SDL3Renderer>>#isRenderClipEnabled` |
| `SDL_RenderTextureTiled` | `SDL3Renderer>>#renderTextureTiledTexture:srcrect:scale:dstrect:` |
| `SDL_RenderViewportSet` | `SDL3Renderer>>#isRenderViewportSet` |
| `SDL_SetRenderTextureAddressMode` | `SDL3Renderer>>#renderTextureAddressModeUMode:vMode:` |
| `SDL_SetRenderColorScale` | `SDL3Renderer>>#renderColorScale:` |
| `SDL_GetGPURendererDevice` | `SDL3Renderer>>#gpuDevice` |
| `SDL_FlushRenderer` | `SDL3Renderer>>#flush` |
| `SDL_RenderDebugText` | `SDL3Renderer>>#renderDebugTextX:y:str:` |
| `SDL_GetRenderClipRect` | `SDL3Renderer>>#getRenderClipRectInto:` |
| `SDL_RenderPresent` | `SDL3Renderer>>#renderPresent` |
| `SDL_GetRenderOutputSize` | `SDL3Renderer>>#getRenderOutputSizeIntoW:h:` |
| `SDL_CreateTextureWithProperties` | `SDL3Renderer>>#newTextureWithProperties:` |
| `SDL_GetRendererName` | `SDL3Renderer>>#name` |
| `SDL_GetRenderVSync` | `SDL3Renderer>>#getRenderVSyncInto:` |
| `SDL_GetCurrentRenderOutputSize` | `SDL3Renderer>>#getCurrentRenderOutputSizeIntoW:h:` |
| `SDL_SetGPURenderState` | `SDL3Renderer>>#gpuRenderState:` |
| `SDL_SetRenderClipRect` | `SDL3Renderer>>#renderClipRect:` |
| `SDL_RenderPoint` | `SDL3Renderer>>#renderPointX:y:` |
| `SDL_AddVulkanRenderSemaphores` | `SDL3Renderer>>#addVulkanRenderSemaphoresWaitStageMask:waitSemaphore:signalSemaphore:` |
| `SDL_SetRenderVSync` | `SDL3Renderer>>#renderVsync:` |
| `SDL_GetRenderViewport` | `SDL3Renderer>>#getRenderViewportIntoRect:` |
| `SDL_RenderRect` | `SDL3Renderer>>#renderRect:` |
| `SDL_GetRenderDrawColorFloat` | `SDL3Renderer>>#getRenderDrawColorFloatIntoR:g:b:a:` |
| `SDL_SetRenderViewport` | `SDL3Renderer>>#renderViewportRect:` |
| `SDL_SetDefaultTextureScaleMode` | `SDL3Renderer>>#defaultTextureScaleModeScaleMode:` |
| `SDL_GetRenderTarget` | `SDL3Renderer>>#renderTarget` |
| `SDL_RenderCoordinatesFromWindow` | `SDL3Renderer>>#convertRenderCoordinatesFromWindowX:windowY:intoX:y:` |
| `SDL_RenderTexture9GridTiled` | `SDL3Renderer>>#renderTexture9GridTiledTexture:srcrect:leftWidth:rightWidth:topHeight:bottomHeight:scale:dstrect:tileScale:` |
| `SDL_GetRenderLogicalPresentationRect` | `SDL3Renderer>>#getRenderLogicalPresentationRectInto:` |
| `SDL_RenderFillRects` | `SDL3Renderer>>#renderFillRects:count:` |
| `SDL_CreateGPURenderState` | `SDL3Renderer>>#newGPURenderStateCreateinfo:` |
| `SDL_GetRenderColorScale` | `SDL3Renderer>>#getRenderColorScaleInto:` |
| `SDL_RenderRects` | `SDL3Renderer>>#renderRects:count:` |
| `SDL_GetRenderTextureAddressMode` | `SDL3Renderer>>#getRenderTextureAddressModeIntoUMode:vMode:` |
| `SDL_RenderTextureAffine` | `SDL3Renderer>>#renderTextureAffineTexture:srcrect:origin:right:down:` |
| `SDL_RenderGeometryRaw` | `SDL3Renderer>>#renderGeometryRawTexture:xy:xyStride:color:colorStride:uv:uvStride:numVertices:indices:numIndices:sizeIndices:` |
| `SDL_RenderReadPixels` | `SDL3Renderer>>#renderReadPixelsRect:` |
| `SDL_SetRenderDrawColor` | `SDL3Renderer>>#renderDrawColorR:g:b:a:` |
| `SDL_RenderLines` | `SDL3Renderer>>#renderLinesPoints:count:` |

## SDL3Sensor

| Function name | Pharo method |
| - | - |
| `SDL_GetSensorName` | `SDL3Sensor>>#name` |
| `SDL_CloseSensor` | `SDL3Sensor>>#close` |
| `SDL_GetSensorNonPortableType` | `SDL3Sensor>>#nonPortableType` |
| `SDL_GetSensorType` | `SDL3Sensor>>#type` |
| `SDL_GetSensorID` | `SDL3Sensor>>#id` |
| `SDL_GetSensorData` | `SDL3Sensor>>#getDataInto:numValues:` |
| `SDL_GetSensorProperties` | `SDL3Sensor>>#properties` |

## SDL3Surface

| Function name | Pharo method |
| - | - |
| `SDL_SetSurfaceBlendMode` | `SDL3Surface>>#blendModeBlendMode:` |
| `SDL_ConvertSurfaceAndColorspace` | `SDL3Surface>>#copyWithFormat:palette:colorspace:props:` |
| `SDL_PremultiplySurfaceAlpha` | `SDL3Surface>>#premultiplyAlphaLinear:` |
| `SDL_RotateSurface` | `SDL3Surface>>#rotateAngle:` |
| `SDL_GetSurfaceClipRect` | `SDL3Surface>>#getClipRectInto:` |
| `SDL_GetSurfaceImages` | `SDL3Surface>>#getImagesIntoCount:` |
| `SDL_SetSurfaceColorspace` | `SDL3Surface>>#colorspace:` |
| `SDL_FillSurfaceRects` | `SDL3Surface>>#fillRectsDstRects:count:color:` |
| `SDL_BlitSurfaceUncheckedScaled` | `SDL3Surface>>#blitUncheckedScaledSrcrect:dst:dstrect:scaleMode:` |
| `SDL_CreateColorCursor` | `SDL3Surface>>#newColorCursorHotX:hotY:` |
| `SDL_GetSurfaceAlphaMod` | `SDL3Surface>>#getAlphaModIntoAlpha:` |
| `SDL_GetSurfaceColorKey` | `SDL3Surface>>#getColorKeyInto:` |
| `SDL_SetSurfaceColorMod` | `SDL3Surface>>#colorModR:g:b:` |
| `SDL_AddSurfaceAlternateImage` | `SDL3Surface>>#addAlternateImage:` |
| `SDL_CreateSurfacePalette` | `SDL3Surface>>#newPalette` |
| `SDL_SaveBMP_IO` | `SDL3Surface>>#saveBMPIODst:closeio:` |
| `SDL_GetSurfaceProperties` | `SDL3Surface>>#properties` |
| `SDL_CreateTray` | `SDL3Surface>>#newTrayIconTooltip:` |
| `SDL_ReadSurfacePixelFloat` | `SDL3Surface>>#readPixelFloatX:y:r:g:b:a:` |
| `SDL_BlitSurfaceTiledWithScale` | `SDL3Surface>>#blitTiledWithScaleSrcrect:scale:scaleMode:dst:dstrect:` |
| `SDL_BlitSurfaceUnchecked` | `SDL3Surface>>#blitUncheckedSrcrect:dst:dstrect:` |
| `SDL_SurfaceHasColorKey` | `SDL3Surface>>#hasColorKey` |
| `SDL_FillSurfaceRect` | `SDL3Surface>>#fillRectDstRect:color:` |
| `SDL_GetSurfaceBlendMode` | `SDL3Surface>>#getBlendModeIntoBlendMode:` |
| `SDL_MapSurfaceRGBA` | `SDL3Surface>>#mapRGBAR:g:b:a:` |
| `SDL_SurfaceHasRLE` | `SDL3Surface>>#hasRLE` |
| `SDL_StretchSurface` | `SDL3Surface>>#stretchSrcrect:dst:dstrect:scaleMode:` |
| `SDL_ReadSurfacePixel` | `SDL3Surface>>#readPixelX:y:r:g:b:a:` |
| `SDL_DestroySurface` | `SDL3Surface>>#destroy` |
| `SDL_WriteSurfacePixel` | `SDL3Surface>>#writePixelX:y:r:g:b:a:` |
| `SDL_SurfaceHasAlternateImages` | `SDL3Surface>>#hasAlternateImages` |
| `SDL_LockSurface` | `SDL3Surface>>#lock` |
| `SDL_ConvertSurface` | `SDL3Surface>>#copyWithFormat:` |
| `SDL_GetSurfaceColorMod` | `SDL3Surface>>#getColorModIntoR:g:b:` |
| `SDL_RemoveSurfaceAlternateImages` | `SDL3Surface>>#removeAlternateImages` |
| `SDL_ClearSurface` | `SDL3Surface>>#cleaR:g:b:a:` |
| `SDL_BlitSurfaceScaled` | `SDL3Surface>>#blitScaledSrcrect:dst:dstrect:scaleMode:` |
| `SDL_ScaleSurface` | `SDL3Surface>>#scaleWidth:height:scaleMode:` |
| `SDL_SetSurfaceClipRect` | `SDL3Surface>>#clipRect:` |
| `SDL_UnlockSurface` | `SDL3Surface>>#unlock` |
| `SDL_MapSurfaceRGB` | `SDL3Surface>>#mapRGBR:g:b:` |
| `SDL_BlitSurface` | `SDL3Surface>>#blitSrcrect:dst:dstrect:` |
| `SDL_SaveBMP` | `SDL3Surface>>#saveBMPFile:` |
| `SDL_SetSurfaceRLE` | `SDL3Surface>>#isRLEEnabled:` |
| `SDL_SavePNG` | `SDL3Surface>>#savePNGFile:` |
| `SDL_WriteSurfacePixelFloat` | `SDL3Surface>>#writePixelFloatX:y:r:g:b:a:` |
| `SDL_SetSurfaceAlphaMod` | `SDL3Surface>>#alphaModAlpha:` |
| `SDL_CreateSoftwareRenderer` | `SDL3Surface>>#newSoftwareRenderer` |
| `SDL_GetSurfacePalette` | `SDL3Surface>>#palette` |
| `SDL_GetSurfaceColorspace` | `SDL3Surface>>#colorspace` |
| `SDL_FlipSurface` | `SDL3Surface>>#flip:` |
| `SDL_BlitSurfaceTiled` | `SDL3Surface>>#blitTiledSrcrect:dst:dstrect:` |
| `SDL_DuplicateSurface` | `SDL3Surface>>#duplicate` |
| `SDL_SavePNG_IO` | `SDL3Surface>>#savePNGIODst:closeio:` |
| `SDL_SetSurfaceColorKey` | `SDL3Surface>>#colorKeyEnabled:key:` |
| `SDL_SetSurfacePalette` | `SDL3Surface>>#palette:` |
| `SDL_BlitSurface9Grid` | `SDL3Surface>>#blit9GridSrcrect:leftWidth:rightWidth:topHeight:bottomHeight:scale:scaleMode:dst:dstrect:` |

## SDL3Texture

| Function name | Pharo method |
| - | - |
| `SDL_GetTextureScaleMode` | `SDL3Texture>>#getScaleModeIntoScaleMode:` |
| `SDL_UnlockTexture` | `SDL3Texture>>#unlock` |
| `SDL_UpdateNVTexture` | `SDL3Texture>>#updateNVRect:yplane:ypitch:uVplane:uVpitch:` |
| `SDL_SetTextureAlphaModFloat` | `SDL3Texture>>#alphaModFloatAlpha:` |
| `SDL_UpdateTexture` | `SDL3Texture>>#updateRect:pixels:pitch:` |
| `SDL_GetTextureColorModFloat` | `SDL3Texture>>#getColorModFloatIntoR:g:b:` |
| `SDL_GetTextureColorMod` | `SDL3Texture>>#getColorModIntoR:g:b:` |
| `SDL_SetTextureColorMod` | `SDL3Texture>>#colorModR:g:b:` |
| `SDL_SetTextureScaleMode` | `SDL3Texture>>#scaleMode:` |
| `SDL_LockTextureToSurface` | `SDL3Texture>>#lockToSurfaceRect:surface:` |
| `SDL_UpdateYUVTexture` | `SDL3Texture>>#updateYUVRect:yplane:ypitch:uplane:upitch:vplane:vpitch:` |
| `SDL_GetTextureAlphaModFloat` | `SDL3Texture>>#getAlphaModFloatIntoAlpha:` |
| `SDL_LockTexture` | `SDL3Texture>>#lockRect:pixels:pitch:` |
| `SDL_SetTextureBlendMode` | `SDL3Texture>>#blendModeBlendMode:` |
| `SDL_GetTexturePalette` | `SDL3Texture>>#palette` |
| `SDL_GetRendererFromTexture` | `SDL3Texture>>#renderer` |
| `SDL_GetTextureSize` | `SDL3Texture>>#getSizeIntoW:h:` |
| `SDL_DestroyTexture` | `SDL3Texture>>#destroy` |
| `SDL_GetTextureProperties` | `SDL3Texture>>#properties` |
| `SDL_SetTexturePalette` | `SDL3Texture>>#palette:` |
| `SDL_GetTextureAlphaMod` | `SDL3Texture>>#getAlphaModIntoAlpha:` |
| `SDL_SetTextureAlphaMod` | `SDL3Texture>>#alphaModAlpha:` |
| `SDL_SetTextureColorModFloat` | `SDL3Texture>>#colorModFloatR:g:b:` |
| `SDL_GetTextureBlendMode` | `SDL3Texture>>#getBlendModeIntoBlendMode:` |

## SDL3Tray

| Function name | Pharo method |
| - | - |
| `SDL_DestroyTray` | `SDL3Tray>>#destroy` |
| `SDL_SetTrayIcon` | `SDL3Tray>>#icon:` |
| `SDL_CreateTrayMenu` | `SDL3Tray>>#newMenu` |
| `SDL_GetTrayMenu` | `SDL3Tray>>#menu` |
| `SDL_SetTrayTooltip` | `SDL3Tray>>#tooltip:` |

## SDL3TrayEntry

| Function name | Pharo method |
| - | - |
| `SDL_ClickTrayEntry` | `SDL3TrayEntry>>#click` |
| `SDL_SetTrayEntryLabel` | `SDL3TrayEntry>>#label:` |
| `SDL_RemoveTrayEntry` | `SDL3TrayEntry>>#remove` |
| `SDL_SetTrayEntryCallback` | `SDL3TrayEntry>>#callback:userdata:` |
| `SDL_GetTraySubmenu` | `SDL3TrayEntry>>#submenu` |
| `SDL_CreateTraySubmenu` | `SDL3TrayEntry>>#newSubmenu` |
| `SDL_SetTrayEntryChecked` | `SDL3TrayEntry>>#checked:` |
| `SDL_SetTrayEntryEnabled` | `SDL3TrayEntry>>#enabled:` |
| `SDL_GetTrayEntryLabel` | `SDL3TrayEntry>>#label` |
| `SDL_GetTrayEntryParent` | `SDL3TrayEntry>>#parent` |
| `SDL_GetTrayEntryEnabled` | `SDL3TrayEntry>>#enabled` |
| `SDL_GetTrayEntryChecked` | `SDL3TrayEntry>>#checked` |

## SDL3TrayMenu

| Function name | Pharo method |
| - | - |
| `SDL_GetTrayMenuParentTray` | `SDL3TrayMenu>>#parentTray` |
| `SDL_GetTrayMenuParentEntry` | `SDL3TrayMenu>>#parentEntry` |
| `SDL_InsertTrayEntryAt` | `SDL3TrayMenu>>#insertEntryAt:label:flags:` |
| `SDL_GetTrayEntries` | `SDL3TrayMenu>>#getEntriesIntoCount:` |

## SDL3Window

| Function name | Pharo method |
| - | - |
| `SDL_SetWindowAlwaysOnTop` | `SDL3Window>>#alwaysOnTopOnTop:` |
| `SDL_GetWindowMaximumSize` | `SDL3Window>>#getMaximumSizeIntoW:h:` |
| `SDL_StopTextInput` | `SDL3Window>>#stopTextInput` |
| `SDL_SetWindowProgressValue` | `SDL3Window>>#progressValue:` |
| `SDL_GetWindowDisplayScale` | `SDL3Window>>#displayScale` |
| `SDL_CreateRenderer` | `SDL3Window>>#newRendererFor:` |
| `SDL_SetWindowIcon` | `SDL3Window>>#icon:` |
| `SDL_GetWindowPixelDensity` | `SDL3Window>>#pixelDensity` |
| `SDL_SetWindowKeyboardGrab` | `SDL3Window>>#keyboardGrabbed:` |
| `SDL_SetWindowRelativeMouseMode` | `SDL3Window>>#relativeMouseModeEnabled:` |
| `SDL_SetWindowFullscreenMode` | `SDL3Window>>#fullscreenMode:` |
| `SDL_GetWindowProgressValue` | `SDL3Window>>#progressValue` |
| `SDL_GetWindowFullscreenMode` | `SDL3Window>>#isFullscreenMode` |
| `SDL_WindowHasSurface` | `SDL3Window>>#hasSurface` |
| `SDL_ScreenKeyboardShown` | `SDL3Window>>#isScreenKeyboardShown` |
| `SDL_SetWindowModal` | `SDL3Window>>#modal:` |
| `SDL_GetWindowID` | `SDL3Window>>#id` |
| `SDL_SetWindowShape` | `SDL3Window>>#shape:` |
| `SDL_HideWindow` | `SDL3Window>>#hide` |
| `SDL_SetWindowBordered` | `SDL3Window>>#bordered:` |
| `SDL_GL_CreateContext` | `SDL3Window>>#glNewContext` |
| `SDL_UpdateWindowSurface` | `SDL3Window>>#updateSurface` |
| `SDL_GetTextInputArea` | `SDL3Window>>#getTextInputAreaIntoRect:cursor:` |
| `SDL_SetiOSAnimationCallback` | `SDL3Window>>#setiOSAnimationCallbackInterval:callback:callbackParam:` |
| `SDL_SetWindowAspectRatio` | `SDL3Window>>#aspectRatioMinAspect:maxAspect:` |
| `SDL_SetWindowResizable` | `SDL3Window>>#resizable:` |
| `SDL_SetWindowParent` | `SDL3Window>>#parent:` |
| `SDL_SetTextInputArea` | `SDL3Window>>#textInputAreaRect:cursor:` |
| `SDL_GetWindowSurfaceVSync` | `SDL3Window>>#getSurfaceVSyncInto:` |
| `SDL_ClearComposition` | `SDL3Window>>#clearComposition` |
| `SDL_GetWindowFlags` | `SDL3Window>>#flags` |
| `SDL_GetRenderer` | `SDL3Window>>#renderer` |
| `SDL_StartTextInputWithProperties` | `SDL3Window>>#startTextInputWithPropertiesProps:` |
| `SDL_GetWindowPixelFormat` | `SDL3Window>>#pixelFormat` |
| `SDL_GetWindowMouseGrab` | `SDL3Window>>#isMouseGrabbed` |
| `SDL_UpdateWindowSurfaceRects` | `SDL3Window>>#updateSurfaceRects:numrects:` |
| `SDL_GetDisplayForWindow` | `SDL3Window>>#displayID` |
| `SDL_Metal_CreateView` | `SDL3Window>>#metalCreateView` |
| `SDL_GetWindowMouseRect` | `SDL3Window>>#mouseRect` |
| `SDL_GetWindowSurface` | `SDL3Window>>#surface` |
| `SDL_DestroyWindow` | `SDL3Window>>#destroy` |
| `SDL_SetWindowMouseGrab` | `SDL3Window>>#mouseGrabbed:` |
| `SDL_SetWindowMaximumSize` | `SDL3Window>>#maximumSizeMaxW:maxH:` |
| `SDL_SetWindowSize` | `SDL3Window>>#sizeW:h:` |
| `SDL_FlashWindow` | `SDL3Window>>#flashWithOperation:` |
| `SDL_GetWindowTitle` | `SDL3Window>>#title` |
| `SDL_GetWindowKeyboardGrab` | `SDL3Window>>#isKeyboardGrabbed` |
| `SDL_SetWindowMouseRect` | `SDL3Window>>#mouseRect:` |
| `SDL_TextInputActive` | `SDL3Window>>#isTextInputActive` |
| `SDL_SetWindowFocusable` | `SDL3Window>>#focusable:` |
| `SDL_GetWindowParent` | `SDL3Window>>#parent` |
| `SDL_GetWindowOpacity` | `SDL3Window>>#opacity` |
| `SDL_GL_SwapWindow` | `SDL3Window>>#glSwap` |
| `SDL_GetWindowMinimumSize` | `SDL3Window>>#getMinimumSizeIntoW:h:` |
| `SDL_SyncWindow` | `SDL3Window>>#sync` |
| `SDL_WarpMouseInWindow` | `SDL3Window>>#warpMouseInX:y:` |
| `SDL_GetWindowICCProfile` | `SDL3Window>>#getICCProfileIntoSize:` |
| `SDL_SetWindowPosition` | `SDL3Window>>#positionX:y:` |
| `SDL_GetWindowSafeArea` | `SDL3Window>>#getSafeAreaIntoRect:` |
| `SDL_SetWindowOpacity` | `SDL3Window>>#opacity:` |
| `SDL_SetWindowHitTest` | `SDL3Window>>#hitTestCallback:callbackData:` |
| `SDL_SetWindowProgressState` | `SDL3Window>>#progressState:` |
| `SDL_GetWindowSize` | `SDL3Window>>#getSizeIntoW:h:` |
| `SDL_GetWindowRelativeMouseMode` | `SDL3Window>>#isRelativeMouseMode` |
| `SDL_GetWindowPosition` | `SDL3Window>>#getPositionIntoX:y:` |
| `SDL_CreatePopupWindow` | `SDL3Window>>#newPopupParentOffsetX:offsetY:w:h:flags:` |
| `SDL_GetWindowProgressState` | `SDL3Window>>#progressState` |
| `SDL_RestoreWindow` | `SDL3Window>>#restore` |
| `SDL_GL_MakeCurrent` | `SDL3Window>>#glMakeCurrentContext:` |
| `SDL_RaiseWindow` | `SDL3Window>>#raise` |
| `SDL_GetWindowAspectRatio` | `SDL3Window>>#getAspectRatioIntoMinAspect:maxAspect:` |
| `SDL_ShowWindow` | `SDL3Window>>#show` |
| `SDL_GetWindowProperties` | `SDL3Window>>#properties` |
| `SDL_ShowWindowSystemMenu` | `SDL3Window>>#showSystemMenuX:y:` |
| `SDL_SetWindowTitle` | `SDL3Window>>#title:` |
| `SDL_SetWindowSurfaceVSync` | `SDL3Window>>#surfaceVsync:` |
| `SDL_DestroyWindowSurface` | `SDL3Window>>#destroySurface` |
| `SDL_GetWindowSizeInPixels` | `SDL3Window>>#getSizeInPixelsIntoW:h:` |
| `SDL_StartTextInput` | `SDL3Window>>#startTextInput` |
| `SDL_MinimizeWindow` | `SDL3Window>>#minimize` |
| `SDL_MaximizeWindow` | `SDL3Window>>#maximize` |
| `SDL_EGL_GetWindowSurface` | `SDL3Window>>#eglSurface` |
| `SDL_SetWindowFillDocument` | `SDL3Window>>#fillDocumentSpace:` |
| `SDL_SetWindowFullscreen` | `SDL3Window>>#fullscreen:` |
| `SDL_SetWindowMinimumSize` | `SDL3Window>>#minimumSizeMinW:minH:` |
| `SDL_GetWindowBordersSize` | `SDL3Window>>#getBordersSizeIntoTop:left:bottom:right:` |
