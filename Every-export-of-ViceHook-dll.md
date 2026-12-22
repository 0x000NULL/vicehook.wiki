Each function a plugin can call, its first release and the page that shows how to use it.

## Reload plugins while the game runs

| Function | Since | More |
|---|---|---|
| [`pluginsReload`](https://projects.ethanaldrich.net/vicehook/api/c/pluginsReload.html) | 0.9.0 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |
| [`unloadHandlerRegister`](https://projects.ethanaldrich.net/vicehook/api/c/unloadHandlerRegister.html) | 0.10.0 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |
| [`requestPluginReload`](https://projects.ethanaldrich.net/vicehook/api/c/requestPluginReload.html) | 0.9.1 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |

## Scripts and natives in C++

| Function | Since | More |
|---|---|---|
| [`scriptRegister`](https://projects.ethanaldrich.net/vicehook/api/c/scriptRegister.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptUnregister`](https://projects.ethanaldrich.net/vicehook/api/c/scriptUnregister.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptRegisterAdditionalThread`](https://projects.ethanaldrich.net/vicehook/api/c/scriptRegisterAdditionalThread.html) | 0.11.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptWait`](https://projects.ethanaldrich.net/vicehook/api/c/scriptWait.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`nativeInit`](https://projects.ethanaldrich.net/vicehook/api/c/nativeInit.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativePush64`](https://projects.ethanaldrich.net/vicehook/api/c/nativePush64.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativeCall`](https://projects.ethanaldrich.net/vicehook/api/c/nativeCall.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativeExists`](https://projects.ethanaldrich.net/vicehook/api/c/nativeExists.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`addStoryCash`](https://projects.ethanaldrich.net/vicehook/api/c/addStoryCash.html) | 0.5.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`flowRun`](https://projects.ethanaldrich.net/vicehook/api/c/flowRun.html) | 0.6.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`getFlowState`](https://projects.ethanaldrich.net/vicehook/api/c/getFlowState.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`setFlowRunning`](https://projects.ethanaldrich.net/vicehook/api/c/setFlowRunning.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`getFlowActiveNodes`](https://projects.ethanaldrich.net/vicehook/api/c/getFlowActiveNodes.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`holdGameSaves`](https://projects.ethanaldrich.net/vicehook/api/c/holdGameSaves.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`dropHeldSaves`](https://projects.ethanaldrich.net/vicehook/api/c/dropHeldSaves.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`autosaveRunning`](https://projects.ethanaldrich.net/vicehook/api/c/autosaveRunning.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`nativeWatch`](https://projects.ethanaldrich.net/vicehook/api/c/nativeWatch.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#watch-the-games-own-calls) |
| [`scriptList`](https://projects.ethanaldrich.net/vicehook/api/c/scriptList.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptStatics`](https://projects.ethanaldrich.net/vicehook/api/c/scriptStatics.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptFunctionCall`](https://projects.ethanaldrich.net/vicehook/api/c/scriptFunctionCall.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptNativeAs`](https://projects.ethanaldrich.net/vicehook/api/c/scriptNativeAs.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |

## Keys, pad and mouse in a C++ plugin

| Function | Since | More |
|---|---|---|
| [`keyboardHandlerRegister`](https://projects.ethanaldrich.net/vicehook/api/c/keyboardHandlerRegister.html) | 0.1.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`keyboardHandlerUnregister`](https://projects.ethanaldrich.net/vicehook/api/c/keyboardHandlerUnregister.html) | 0.1.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`blockGameInput`](https://projects.ethanaldrich.net/vicehook/api/c/blockGameInput.html) | 0.2.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`blockGameKey`](https://projects.ethanaldrich.net/vicehook/api/c/blockGameKey.html) | 0.9.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`holdGamePad`](https://projects.ethanaldrich.net/vicehook/api/c/holdGamePad.html) | 0.31.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`keyToText`](https://projects.ethanaldrich.net/vicehook/api/c/keyToText.html) | 0.10.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`getPadState`](https://projects.ethanaldrich.net/vicehook/api/c/getPadState.html) | 0.6.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#pad) |
| [`getPadKind`](https://projects.ethanaldrich.net/vicehook/api/c/getPadKind.html) | 0.12.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#pad) |
| [`getMouseState`](https://projects.ethanaldrich.net/vicehook/api/c/getMouseState.html) | 0.12.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#mouse) |
| [`inputClaim`](https://projects.ethanaldrich.net/vicehook/api/c/inputClaim.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputRelease`](https://projects.ethanaldrich.net/vicehook/api/c/inputRelease.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputConflicts`](https://projects.ethanaldrich.net/vicehook/api/c/inputConflicts.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputClaimsText`](https://projects.ethanaldrich.net/vicehook/api/c/inputClaimsText.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputOwnerPush`](https://projects.ethanaldrich.net/vicehook/api/c/inputOwnerPush.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerPop`](https://projects.ethanaldrich.net/vicehook/api/c/inputOwnerPop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerIsTop`](https://projects.ethanaldrich.net/vicehook/api/c/inputOwnerIsTop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerTop`](https://projects.ethanaldrich.net/vicehook/api/c/inputOwnerTop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`getHookKey`](https://projects.ethanaldrich.net/vicehook/api/c/getHookKey.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |
| [`setHookKey`](https://projects.ethanaldrich.net/vicehook/api/c/setHookKey.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |
| [`gameInView`](https://projects.ethanaldrich.net/vicehook/api/c/gameInView.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |

## Draw on the screen from a C++ plugin

| Function | Since | More |
|---|---|---|
| [`drawRect`](https://projects.ethanaldrich.net/vicehook/api/c/drawRect.html) | 0.1.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawText`](https://projects.ethanaldrich.net/vicehook/api/c/drawText.html) | 0.1.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getTextWidth`](https://projects.ethanaldrich.net/vicehook/api/c/getTextWidth.html) | 0.10.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`createTexture`](https://projects.ethanaldrich.net/vicehook/api/c/createTexture.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImage`](https://projects.ethanaldrich.net/vicehook/api/c/drawImage.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`createTextureFromPixels`](https://projects.ethanaldrich.net/vicehook/api/c/createTextureFromPixels.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`setTexturePixels`](https://projects.ethanaldrich.net/vicehook/api/c/setTexturePixels.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`showNotification`](https://projects.ethanaldrich.net/vicehook/api/c/showNotification.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#a-message-in-the-corner) |
| [`drawTextFont`](https://projects.ethanaldrich.net/vicehook/api/c/drawTextFont.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawPoly`](https://projects.ethanaldrich.net/vicehook/api/c/drawPoly.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawLine`](https://projects.ethanaldrich.net/vicehook/api/c/drawLine.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`beginMask`](https://projects.ethanaldrich.net/vicehook/api/c/beginMask.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`endMask`](https://projects.ethanaldrich.net/vicehook/api/c/endMask.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`drawImageAdd`](https://projects.ethanaldrich.net/vicehook/api/c/drawImageAdd.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`preloadTextures`](https://projects.ethanaldrich.net/vicehook/api/c/preloadTextures.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`releaseTexture`](https://projects.ethanaldrich.net/vicehook/api/c/releaseTexture.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`createFont`](https://projects.ethanaldrich.net/vicehook/api/c/createFont.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getTextWidthFont`](https://projects.ethanaldrich.net/vicehook/api/c/getTextWidthFont.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getImageInfo`](https://projects.ethanaldrich.net/vicehook/api/c/getImageInfo.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImageFrame`](https://projects.ethanaldrich.net/vicehook/api/c/drawImageFrame.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImagePart`](https://projects.ethanaldrich.net/vicehook/api/c/drawImagePart.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`gameAtlas`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlas.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasError.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasFont`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasFont.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasGlyph.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasIcon`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasIcon.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasIconName`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasIconName.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAt`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAt.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtError.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtGlyph.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtIcon`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasAtIcon.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdf`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdfError`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdfError.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdfGlyph`](https://projects.ethanaldrich.net/vicehook/api/c/gameAtlasSdfGlyph.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`drawImagePartSdf`](https://projects.ethanaldrich.net/vicehook/api/c/drawImagePartSdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`textStyleCreate`](https://projects.ethanaldrich.net/vicehook/api/c/textStyleCreate.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawTextStyled`](https://projects.ethanaldrich.net/vicehook/api/c/drawTextStyled.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawGameText`](https://projects.ethanaldrich.net/vicehook/api/c/drawGameText.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`layerBegin`](https://projects.ethanaldrich.net/vicehook/api/c/layerBegin.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerEnd`](https://projects.ethanaldrich.net/vicehook/api/c/layerEnd.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerDraw`](https://projects.ethanaldrich.net/vicehook/api/c/layerDraw.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerFree`](https://projects.ethanaldrich.net/vicehook/api/c/layerFree.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`drawBlur`](https://projects.ethanaldrich.net/vicehook/api/c/drawBlur.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawGradient`](https://projects.ethanaldrich.net/vicehook/api/c/drawGradient.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`clipBegin`](https://projects.ethanaldrich.net/vicehook/api/c/clipBegin.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`clipEnd`](https://projects.ethanaldrich.net/vicehook/api/c/clipEnd.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`presentRegister`](https://projects.ethanaldrich.net/vicehook/api/c/presentRegister.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`presentUnregister`](https://projects.ethanaldrich.net/vicehook/api/c/presentUnregister.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`presentSeen`](https://projects.ethanaldrich.net/vicehook/api/c/presentSeen.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`captureScreen`](https://projects.ethanaldrich.net/vicehook/api/c/captureScreen.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#save-a-picture-of-the-game) |
| [`captureScreenState`](https://projects.ethanaldrich.net/vicehook/api/c/captureScreenState.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#save-a-picture-of-the-game) |

## Add menu pages from a C++ plugin

| Function | Since | More |
|---|---|---|
| [`pauseRowAdd`](https://projects.ethanaldrich.net/vicehook/api/c/pauseRowAdd.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowRemove`](https://projects.ethanaldrich.net/vicehook/api/c/pauseRowRemove.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowInfo`](https://projects.ethanaldrich.net/vicehook/api/c/pauseRowInfo.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowPass`](https://projects.ethanaldrich.net/vicehook/api/c/pauseRowPass.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`alertOpen`](https://projects.ethanaldrich.net/vicehook/api/c/alertOpen.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertUpdate`](https://projects.ethanaldrich.net/vicehook/api/c/alertUpdate.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertPoll`](https://projects.ethanaldrich.net/vicehook/api/c/alertPoll.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertState`](https://projects.ethanaldrich.net/vicehook/api/c/alertState.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertClose`](https://projects.ethanaldrich.net/vicehook/api/c/alertClose.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`settingsSectionAdd`](https://projects.ethanaldrich.net/vicehook/api/c/settingsSectionAdd.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsSectionRemove`](https://projects.ethanaldrich.net/vicehook/api/c/settingsSectionRemove.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsRowAdd`](https://projects.ethanaldrich.net/vicehook/api/c/settingsRowAdd.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsRowRemove`](https://projects.ethanaldrich.net/vicehook/api/c/settingsRowRemove.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`menuPageAdd`](https://projects.ethanaldrich.net/vicehook/api/c/menuPageAdd.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuItemAdd`](https://projects.ethanaldrich.net/vicehook/api/c/menuItemAdd.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuItemSet`](https://projects.ethanaldrich.net/vicehook/api/c/menuItemSet.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuPageOpen`](https://projects.ethanaldrich.net/vicehook/api/c/menuPageOpen.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuRegistryVersion`](https://projects.ethanaldrich.net/vicehook/api/c/menuRegistryVersion.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuPageList`](https://projects.ethanaldrich.net/vicehook/api/c/menuPageList.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuPageInfo`](https://projects.ethanaldrich.net/vicehook/api/c/menuPageInfo.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuItemInfo`](https://projects.ethanaldrich.net/vicehook/api/c/menuItemInfo.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuItemUse`](https://projects.ethanaldrich.net/vicehook/api/c/menuItemUse.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuTakeOpen`](https://projects.ethanaldrich.net/vicehook/api/c/menuTakeOpen.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |

## Peds, weapons, money and the world in C++

| Function | Since | More |
|---|---|---|
| [`pedBoneRotationSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneRotationSet.html) | 0.20.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneRotationClear`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneRotationClear.html) | 0.20.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneTransformSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneTransformSet.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneTransformClear`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneTransformClear.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`cameraViewMode`](https://projects.ethanaldrich.net/vicehook/api/c/cameraViewMode.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`cameraViewModeSet`](https://projects.ethanaldrich.net/vicehook/api/c/cameraViewModeSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`weaponStatGet`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatGet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`weaponStatSet`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`weaponStatClear`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatClear.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`pedAmmo`](https://projects.ethanaldrich.net/vicehook/api/c/pedAmmo.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#ammo) |
| [`pedAmmoSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedAmmoSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#ammo) |
| [`itemInfoAdd`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemInfoRemove`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemInfoHas`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardAdd`](https://projects.ethanaldrich.net/vicehook/api/c/awardAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardRemove`](https://projects.ethanaldrich.net/vicehook/api/c/awardRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardHas`](https://projects.ethanaldrich.net/vicehook/api/c/awardHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceAdd`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceRemove`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceHas`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`spawnObject`](https://projects.ethanaldrich.net/vicehook/api/c/spawnObject.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnVehicle`](https://projects.ethanaldrich.net/vicehook/api/c/spawnVehicle.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnPed`](https://projects.ethanaldrich.net/vicehook/api/c/spawnPed.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`giveWeapon`](https://projects.ethanaldrich.net/vicehook/api/c/giveWeapon.html) | 0.6.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`giveItem`](https://projects.ethanaldrich.net/vicehook/api/c/giveItem.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`itemCount`](https://projects.ethanaldrich.net/vicehook/api/c/itemCount.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wardrobeItems`](https://projects.ethanaldrich.net/vicehook/api/c/wardrobeItems.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`itemAwardGrant`](https://projects.ethanaldrich.net/vicehook/api/c/itemAwardGrant.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`shopItemAdd`](https://projects.ethanaldrich.net/vicehook/api/c/shopItemAdd.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`shopItemRemove`](https://projects.ethanaldrich.net/vicehook/api/c/shopItemRemove.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`shopItems`](https://projects.ethanaldrich.net/vicehook/api/c/shopItems.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`wheelItemAdd`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wheelItemRemove`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wheelItemHas`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`worldGetAll`](https://projects.ethanaldrich.net/vicehook/api/c/worldGetAll.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#find-what-is-in-the-world) |
| [`poolCapacity`](https://projects.ethanaldrich.net/vicehook/api/c/poolCapacity.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#find-what-is-in-the-world) |
| [`scriptSpawnCount`](https://projects.ethanaldrich.net/vicehook/api/c/scriptSpawnCount.html) | 0.22.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`scriptSpawnCounts`](https://projects.ethanaldrich.net/vicehook/api/c/scriptSpawnCounts.html) | 0.22.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnPedOutfit`](https://projects.ethanaldrich.net/vicehook/api/c/spawnPedOutfit.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`animSceneMake`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneMake.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneRelease`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneRelease.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneBind`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneBind.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneStart`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneStart.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneEnter`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneEnter.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneState`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneState.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneSet`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneSet.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneGet`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneGet.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneList`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneList.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`outfitSave`](https://projects.ethanaldrich.net/vicehook/api/c/outfitSave.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`outfitApply`](https://projects.ethanaldrich.net/vicehook/api/c/outfitApply.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`outfitRelease`](https://projects.ethanaldrich.net/vicehook/api/c/outfitRelease.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`pedsDressed`](https://projects.ethanaldrich.net/vicehook/api/c/pedsDressed.html) | 0.23.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`pedWorn`](https://projects.ethanaldrich.net/vicehook/api/c/pedWorn.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornRemove`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornRemove.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornRemoveCategories`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornRemoveCategories.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornKeys`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornKeys.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornEquip`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornEquip.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedBody`](https://projects.ethanaldrich.net/vicehook/api/c/pedBody.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBodySet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBodySet.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`timecycleSet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleSet.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleClear`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleClear.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarGet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarGet.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarSet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarSet.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarClear`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarClear.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`moneyGet`](https://projects.ethanaldrich.net/vicehook/api/c/moneyGet.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#money) |
| [`moneyAdd`](https://projects.ethanaldrich.net/vicehook/api/c/moneyAdd.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#money) |
| [`entityOwnerSet`](https://projects.ethanaldrich.net/vicehook/api/c/entityOwnerSet.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |
| [`entityOwnerGet`](https://projects.ethanaldrich.net/vicehook/api/c/entityOwnerGet.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |
| [`entitiesOwnedBy`](https://projects.ethanaldrich.net/vicehook/api/c/entitiesOwnedBy.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |

## Change vehicles in C++

| Function | Since | More |
|---|---|---|
| [`vehicleModFits`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleModFits.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`vehiclePartValue`](https://projects.ethanaldrich.net/vicehook/api/c/vehiclePartValue.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`vehicleHandlingSet`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleHandlingSet.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleHandlingGet`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleHandlingGet.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleHandlingReset`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleHandlingReset.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleSirenTraffic`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleSirenTraffic.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`vehiclePedal`](https://projects.ethanaldrich.net/vicehook/api/c/vehiclePedal.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`vehicleWheels`](https://projects.ethanaldrich.net/vicehook/api/c/vehicleWheels.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`radioStationAdd`](https://projects.ethanaldrich.net/vicehook/api/c/radioStationAdd.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationRemove`](https://projects.ethanaldrich.net/vicehook/api/c/radioStationRemove.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationIcon`](https://projects.ethanaldrich.net/vicehook/api/c/radioStationIcon.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationTune`](https://projects.ethanaldrich.net/vicehook/api/c/radioStationTune.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationNow`](https://projects.ethanaldrich.net/vicehook/api/c/radioStationNow.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`vehiclePlateGet`](https://projects.ethanaldrich.net/vicehook/api/c/vehiclePlateGet.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#the-license-plate) |
| [`vehiclePlateSet`](https://projects.ethanaldrich.net/vicehook/api/c/vehiclePlateSet.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#the-license-plate) |
| [`getVehicleParts`](https://projects.ethanaldrich.net/vicehook/api/c/getVehicleParts.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`addVehiclePart`](https://projects.ethanaldrich.net/vicehook/api/c/addVehiclePart.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`removeVehiclePart`](https://projects.ethanaldrich.net/vicehook/api/c/removeVehiclePart.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`paintNearest`](https://projects.ethanaldrich.net/vicehook/api/c/paintNearest.html) | 0.27.0 | [Vehicles](Change-vehicles-in-Cpp#paint) |
| [`vehiclePaintNearest`](https://projects.ethanaldrich.net/vicehook/api/c/vehiclePaintNearest.html) | 0.27.0 | [Vehicles](Change-vehicles-in-Cpp#paint) |

## Map markers, HUD messages and phone apps in C++

| Function | Since | More |
|---|---|---|
| [`mapMarkerAdd`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerAdd.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerAddForEntity`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerAddForEntity.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerMove`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerMove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerRemove`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerRemove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerName`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerName.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerSprite`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerSprite.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerColour`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerColour.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerScale`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerScale.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerInfo`](https://projects.ethanaldrich.net/vicehook/api/c/mapMarkerInfo.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`pictureDictionaryLoad`](https://projects.ethanaldrich.net/vicehook/api/c/pictureDictionaryLoad.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteAdd`](https://projects.ethanaldrich.net/vicehook/api/c/mapSpriteAdd.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteSwap`](https://projects.ethanaldrich.net/vicehook/api/c/mapSpriteSwap.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteRestore`](https://projects.ethanaldrich.net/vicehook/api/c/mapSpriteRestore.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`uiPictureSwap`](https://projects.ethanaldrich.net/vicehook/api/c/uiPictureSwap.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`uiPictureRestore`](https://projects.ethanaldrich.net/vicehook/api/c/uiPictureRestore.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`hudObjective`](https://projects.ethanaldrich.net/vicehook/api/c/hudObjective.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudObjectiveClear`](https://projects.ethanaldrich.net/vicehook/api/c/hudObjectiveClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudObjectiveGet`](https://projects.ethanaldrich.net/vicehook/api/c/hudObjectiveGet.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudHint`](https://projects.ethanaldrich.net/vicehook/api/c/hudHint.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudHintClear`](https://projects.ethanaldrich.net/vicehook/api/c/hudHintClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudMessageStatus`](https://projects.ethanaldrich.net/vicehook/api/c/hudMessageStatus.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitle`](https://projects.ethanaldrich.net/vicehook/api/c/hudSubtitle.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitleClear`](https://projects.ethanaldrich.net/vicehook/api/c/hudSubtitleClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitleCount`](https://projects.ethanaldrich.net/vicehook/api/c/hudSubtitleCount.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudNotice`](https://projects.ethanaldrich.net/vicehook/api/c/hudNotice.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudNoticeClear`](https://projects.ethanaldrich.net/vicehook/api/c/hudNoticeClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudPrompt`](https://projects.ethanaldrich.net/vicehook/api/c/hudPrompt.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptFor`](https://projects.ethanaldrich.net/vicehook/api/c/hudPromptFor.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptPressed`](https://projects.ethanaldrich.net/vicehook/api/c/hudPromptPressed.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptShown`](https://projects.ethanaldrich.net/vicehook/api/c/hudPromptShown.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptDelete`](https://projects.ethanaldrich.net/vicehook/api/c/hudPromptDelete.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`textLabelSet`](https://projects.ethanaldrich.net/vicehook/api/c/textLabelSet.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`textLabelClear`](https://projects.ethanaldrich.net/vicehook/api/c/textLabelClear.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`textLabelGet`](https://projects.ethanaldrich.net/vicehook/api/c/textLabelGet.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`phoneAppAdd`](https://projects.ethanaldrich.net/vicehook/api/c/phoneAppAdd.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneAppRemove`](https://projects.ethanaldrich.net/vicehook/api/c/phoneAppRemove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneAppShown`](https://projects.ethanaldrich.net/vicehook/api/c/phoneAppShown.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneHomeApps`](https://projects.ethanaldrich.net/vicehook/api/c/phoneHomeApps.html) | 0.26.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneHomeStatus`](https://projects.ethanaldrich.net/vicehook/api/c/phoneHomeStatus.html) | 0.27.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneHomeGeneration`](https://projects.ethanaldrich.net/vicehook/api/c/phoneHomeGeneration.html) | 0.28.1 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneFocusedApp`](https://projects.ethanaldrich.net/vicehook/api/c/phoneFocusedApp.html) | 0.26.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneThreads`](https://projects.ethanaldrich.net/vicehook/api/c/phoneThreads.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneMessages`](https://projects.ethanaldrich.net/vicehook/api/c/phoneMessages.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneMessageState`](https://projects.ethanaldrich.net/vicehook/api/c/phoneMessageState.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneContacts`](https://projects.ethanaldrich.net/vicehook/api/c/phoneContacts.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneSims`](https://projects.ethanaldrich.net/vicehook/api/c/phoneSims.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneSimThreads`](https://projects.ethanaldrich.net/vicehook/api/c/phoneSimThreads.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneReminders`](https://projects.ethanaldrich.net/vicehook/api/c/phoneReminders.html) | 0.30.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneScreenShow`](https://projects.ethanaldrich.net/vicehook/api/c/phoneScreenShow.html) | 0.24.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-screen) |
| [`phoneScreenOpen`](https://projects.ethanaldrich.net/vicehook/api/c/phoneScreenOpen.html) | 0.24.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-screen) |

## Events, sounds and settings in a C++ plugin

| Function | Since | More |
|---|---|---|
| [`eventSubscribe`](https://projects.ethanaldrich.net/vicehook/api/c/eventSubscribe.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`eventUnsubscribe`](https://projects.ethanaldrich.net/vicehook/api/c/eventUnsubscribe.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`eventEmit`](https://projects.ethanaldrich.net/vicehook/api/c/eventEmit.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`audioPlay`](https://projects.ethanaldrich.net/vicehook/api/c/audioPlay.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioPlayAt`](https://projects.ethanaldrich.net/vicehook/api/c/audioPlayAt.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioError`](https://projects.ethanaldrich.net/vicehook/api/c/audioError.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioStop`](https://projects.ethanaldrich.net/vicehook/api/c/audioStop.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioVolume`](https://projects.ethanaldrich.net/vicehook/api/c/audioVolume.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioPlaying`](https://projects.ethanaldrich.net/vicehook/api/c/audioPlaying.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioState`](https://projects.ethanaldrich.net/vicehook/api/c/audioState.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioMove`](https://projects.ethanaldrich.net/vicehook/api/c/audioMove.html) | 0.16.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`logLine`](https://projects.ethanaldrich.net/vicehook/api/c/logLine.html) | 0.1.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#write-to-the-log) |

## The game's functions, fields and memory in C++

| Function | Since | More |
|---|---|---|
| [`gameImageSet`](https://projects.ethanaldrich.net/vicehook/api/c/gameImageSet.html) | 0.17.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`getGameBase`](https://projects.ethanaldrich.net/vicehook/api/c/getGameBase.html) | 0.1.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`memRead`](https://projects.ethanaldrich.net/vicehook/api/c/memRead.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`memWrite`](https://projects.ethanaldrich.net/vicehook/api/c/memWrite.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`hookInstall`](https://projects.ethanaldrich.net/vicehook/api/c/hookInstall.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`hookRemove`](https://projects.ethanaldrich.net/vicehook/api/c/hookRemove.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`patternFind`](https://projects.ethanaldrich.net/vicehook/api/c/patternFind.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`getGameImage`](https://projects.ethanaldrich.net/vicehook/api/c/getGameImage.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`gameFn`](https://projects.ethanaldrich.net/vicehook/api/c/gameFn.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#call-an-engine-function-by-name) |
| [`gameFieldInfo`](https://projects.ethanaldrich.net/vicehook/api/c/gameFieldInfo.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |
| [`gameFieldGet`](https://projects.ethanaldrich.net/vicehook/api/c/gameFieldGet.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |
| [`gameFieldSet`](https://projects.ethanaldrich.net/vicehook/api/c/gameFieldSet.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |

## Game files, catalogues and textures in C++

| Function | Since | More |
|---|---|---|
| [`catalogGet`](https://projects.ethanaldrich.net/vicehook/api/c/catalogGet.html) | 0.21.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#catalogues) |
| [`catalogGetError`](https://projects.ethanaldrich.net/vicehook/api/c/catalogGetError.html) | 0.21.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#catalogues) |
| [`thumbGet`](https://projects.ethanaldrich.net/vicehook/api/c/thumbGet.html) | 0.22.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#pictures-of-vehicles-and-weapons) |
| [`thumbGetError`](https://projects.ethanaldrich.net/vicehook/api/c/thumbGetError.html) | 0.22.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#pictures-of-vehicles-and-weapons) |
| [`streamFiles`](https://projects.ethanaldrich.net/vicehook/api/c/streamFiles.html) | 0.19.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#loose-files-the-game-loaded) |
| [`textureSwapAdd`](https://projects.ethanaldrich.net/vicehook/api/c/textureSwapAdd.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureSwapRemove`](https://projects.ethanaldrich.net/vicehook/api/c/textureSwapRemove.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureReplace`](https://projects.ethanaldrich.net/vicehook/api/c/textureReplace.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureSwapReads`](https://projects.ethanaldrich.net/vicehook/api/c/textureSwapReads.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`rpfModInstall`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModInstall.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModUninstall`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModUninstall.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModList`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModList.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModJobState`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModJobState.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModJobOutput`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModJobOutput.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModInfo`](https://projects.ethanaldrich.net/vicehook/api/c/rpfModInfo.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |

## Compatibility, versions and updates in C++

| Function | Since | More |
|---|---|---|
| [`updatesState`](https://projects.ethanaldrich.net/vicehook/api/c/updatesState.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesAnswer`](https://projects.ethanaldrich.net/vicehook/api/c/updatesAnswer.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesCheck`](https://projects.ethanaldrich.net/vicehook/api/c/updatesCheck.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesStatus`](https://projects.ethanaldrich.net/vicehook/api/c/updatesStatus.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesList`](https://projects.ethanaldrich.net/vicehook/api/c/updatesList.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`getGameVersion`](https://projects.ethanaldrich.net/vicehook/api/c/getGameVersion.html) | 0.1.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getGameBuildName`](https://projects.ethanaldrich.net/vicehook/api/c/getGameBuildName.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`gameStoryKnown`](https://projects.ethanaldrich.net/vicehook/api/c/gameStoryKnown.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getHookFeature`](https://projects.ethanaldrich.net/vicehook/api/c/getHookFeature.html) | 0.12.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getHookVersion`](https://projects.ethanaldrich.net/vicehook/api/c/getHookVersion.html) | 0.1.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getNativeCount`](https://projects.ethanaldrich.net/vicehook/api/c/getNativeCount.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getLayerName`](https://projects.ethanaldrich.net/vicehook/api/c/getLayerName.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getLogPath`](https://projects.ethanaldrich.net/vicehook/api/c/getLogPath.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getPatterns`](https://projects.ethanaldrich.net/vicehook/api/c/getPatterns.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getPluginCount`](https://projects.ethanaldrich.net/vicehook/api/c/getPluginCount.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginTime`](https://projects.ethanaldrich.net/vicehook/api/c/getPluginTime.html) | 0.12.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginNeeds`](https://projects.ethanaldrich.net/vicehook/api/c/getPluginNeeds.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginInfo`](https://projects.ethanaldrich.net/vicehook/api/c/getPluginInfo.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getHookBuild`](https://projects.ethanaldrich.net/vicehook/api/c/getHookBuild.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`supportBundle`](https://projects.ethanaldrich.net/vicehook/api/c/supportBundle.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`setPerfLog`](https://projects.ethanaldrich.net/vicehook/api/c/setPerfLog.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
