Each function a plugin can call, its first release and the page that shows how to use it.

## Reload plugins while the game runs

| Function | Since | More |
|---|---|---|
| [`pluginsReload`](https://vicehook.com/api/c/pluginsReload.html) | 0.9.0 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |
| [`unloadHandlerRegister`](https://vicehook.com/api/c/unloadHandlerRegister.html) | 0.10.0 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |
| [`requestPluginReload`](https://vicehook.com/api/c/requestPluginReload.html) | 0.9.1 | [Hot reload](Reload-plugins-while-the-game-runs#reload-from-code) |

## Scripts and natives in C++

| Function | Since | More |
|---|---|---|
| [`scriptRegister`](https://vicehook.com/api/c/scriptRegister.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptUnregister`](https://vicehook.com/api/c/scriptUnregister.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptRegisterAdditionalThread`](https://vicehook.com/api/c/scriptRegisterAdditionalThread.html) | 0.11.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`scriptWait`](https://vicehook.com/api/c/scriptWait.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#scripts) |
| [`nativeInit`](https://vicehook.com/api/c/nativeInit.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativePush64`](https://vicehook.com/api/c/nativePush64.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativeCall`](https://vicehook.com/api/c/nativeCall.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`nativeExists`](https://vicehook.com/api/c/nativeExists.html) | 0.1.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#natives) |
| [`addStoryCash`](https://vicehook.com/api/c/addStoryCash.html) | 0.5.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`flowRun`](https://vicehook.com/api/c/flowRun.html) | 0.6.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`getFlowState`](https://vicehook.com/api/c/getFlowState.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`setFlowRunning`](https://vicehook.com/api/c/setFlowRunning.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`getFlowActiveNodes`](https://vicehook.com/api/c/getFlowActiveNodes.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-story) |
| [`holdGameSaves`](https://vicehook.com/api/c/holdGameSaves.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`dropHeldSaves`](https://vicehook.com/api/c/dropHeldSaves.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`autosaveRunning`](https://vicehook.com/api/c/autosaveRunning.html) | 0.9.1 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`holdPauseSave`](https://vicehook.com/api/c/holdPauseSave.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`pauseSavesRefused`](https://vicehook.com/api/c/pauseSavesRefused.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#saves) |
| [`nativeWatch`](https://vicehook.com/api/c/nativeWatch.html) | 0.10.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#watch-the-games-own-calls) |
| [`scriptList`](https://vicehook.com/api/c/scriptList.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptStatics`](https://vicehook.com/api/c/scriptStatics.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptFunctionCall`](https://vicehook.com/api/c/scriptFunctionCall.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`scriptNativeAs`](https://vicehook.com/api/c/scriptNativeAs.html) | 0.19.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#the-games-running-scripts) |
| [`gameState`](https://vicehook.com/api/c/gameState.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#is-the-player-free) |
| [`savesState`](https://vicehook.com/api/c/savesState.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |
| [`savesInfo`](https://vicehook.com/api/c/savesInfo.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |
| [`savesList`](https://vicehook.com/api/c/savesList.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |
| [`savesBackup`](https://vicehook.com/api/c/savesBackup.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |
| [`savesRestore`](https://vicehook.com/api/c/savesRestore.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |
| [`savesCancel`](https://vicehook.com/api/c/savesCancel.html) | 0.32.0 | [Scripts and natives](Scripts-and-natives-in-Cpp#copies-of-the-saves) |

## Keys, pad and mouse in a C++ plugin

| Function | Since | More |
|---|---|---|
| [`keyboardHandlerRegister`](https://vicehook.com/api/c/keyboardHandlerRegister.html) | 0.1.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`keyboardHandlerUnregister`](https://vicehook.com/api/c/keyboardHandlerUnregister.html) | 0.1.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`keyIsDown`](https://vicehook.com/api/c/keyIsDown.html) | 0.32.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`blockGameInput`](https://vicehook.com/api/c/blockGameInput.html) | 0.2.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`blockGameKey`](https://vicehook.com/api/c/blockGameKey.html) | 0.9.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`holdGamePad`](https://vicehook.com/api/c/holdGamePad.html) | 0.31.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keep-input-from-the-game) |
| [`keyToText`](https://vicehook.com/api/c/keyToText.html) | 0.10.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#keyboard) |
| [`getPadState`](https://vicehook.com/api/c/getPadState.html) | 0.6.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#pad) |
| [`getPadKind`](https://vicehook.com/api/c/getPadKind.html) | 0.12.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#pad) |
| [`getMouseState`](https://vicehook.com/api/c/getMouseState.html) | 0.12.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#mouse) |
| [`inputClaim`](https://vicehook.com/api/c/inputClaim.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputRelease`](https://vicehook.com/api/c/inputRelease.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputConflicts`](https://vicehook.com/api/c/inputConflicts.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputClaimsText`](https://vicehook.com/api/c/inputClaimsText.html) | 0.20.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#share-keys-with-other-mods) |
| [`inputOwnerPush`](https://vicehook.com/api/c/inputOwnerPush.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerPop`](https://vicehook.com/api/c/inputOwnerPop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerIsTop`](https://vicehook.com/api/c/inputOwnerIsTop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`inputOwnerTop`](https://vicehook.com/api/c/inputOwnerTop.html) | 0.21.0 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#menus-and-windows) |
| [`getHookKey`](https://vicehook.com/api/c/getHookKey.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |
| [`setHookKey`](https://vicehook.com/api/c/setHookKey.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |
| [`gameInView`](https://vicehook.com/api/c/gameInView.html) | 0.9.1 | [Input](Keys-pad-and-mouse-in-a-Cpp-plugin#vicehooks-own-keys) |

## Draw on the screen from a C++ plugin

| Function | Since | More |
|---|---|---|
| [`drawRect`](https://vicehook.com/api/c/drawRect.html) | 0.1.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawText`](https://vicehook.com/api/c/drawText.html) | 0.1.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getTextWidth`](https://vicehook.com/api/c/getTextWidth.html) | 0.10.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getTextHeight`](https://vicehook.com/api/c/getTextHeight.html) | 0.32.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`createTexture`](https://vicehook.com/api/c/createTexture.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImage`](https://vicehook.com/api/c/drawImage.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`createTextureFromPixels`](https://vicehook.com/api/c/createTextureFromPixels.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`setTexturePixels`](https://vicehook.com/api/c/setTexturePixels.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`showNotification`](https://vicehook.com/api/c/showNotification.html) | 0.2.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#a-message-in-the-corner) |
| [`drawTextFont`](https://vicehook.com/api/c/drawTextFont.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawPoly`](https://vicehook.com/api/c/drawPoly.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawLine`](https://vicehook.com/api/c/drawLine.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`beginMask`](https://vicehook.com/api/c/beginMask.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`endMask`](https://vicehook.com/api/c/endMask.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`drawImageAdd`](https://vicehook.com/api/c/drawImageAdd.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`preloadTextures`](https://vicehook.com/api/c/preloadTextures.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`releaseTexture`](https://vicehook.com/api/c/releaseTexture.html) | 0.11.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`createFont`](https://vicehook.com/api/c/createFont.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getTextWidthFont`](https://vicehook.com/api/c/getTextWidthFont.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`getImageInfo`](https://vicehook.com/api/c/getImageInfo.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImageFrame`](https://vicehook.com/api/c/drawImageFrame.html) | 0.15.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`drawImagePart`](https://vicehook.com/api/c/drawImagePart.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#pictures) |
| [`gameAtlas`](https://vicehook.com/api/c/gameAtlas.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasError`](https://vicehook.com/api/c/gameAtlasError.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasFont`](https://vicehook.com/api/c/gameAtlasFont.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasGlyph`](https://vicehook.com/api/c/gameAtlasGlyph.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasIcon`](https://vicehook.com/api/c/gameAtlasIcon.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasIconName`](https://vicehook.com/api/c/gameAtlasIconName.html) | 0.19.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAt`](https://vicehook.com/api/c/gameAtlasAt.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtError`](https://vicehook.com/api/c/gameAtlasAtError.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtGlyph`](https://vicehook.com/api/c/gameAtlasAtGlyph.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasAtIcon`](https://vicehook.com/api/c/gameAtlasAtIcon.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdf`](https://vicehook.com/api/c/gameAtlasSdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdfError`](https://vicehook.com/api/c/gameAtlasSdfError.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`gameAtlasSdfGlyph`](https://vicehook.com/api/c/gameAtlasSdfGlyph.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`drawImagePartSdf`](https://vicehook.com/api/c/drawImagePartSdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`textStyleCreate`](https://vicehook.com/api/c/textStyleCreate.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawTextStyled`](https://vicehook.com/api/c/drawTextStyled.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#text) |
| [`drawGameText`](https://vicehook.com/api/c/drawGameText.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#the-games-own-fonts-and-button-icons) |
| [`layerBegin`](https://vicehook.com/api/c/layerBegin.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerEnd`](https://vicehook.com/api/c/layerEnd.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerDraw`](https://vicehook.com/api/c/layerDraw.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`layerFree`](https://vicehook.com/api/c/layerFree.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#keep-a-panel-in-a-layer) |
| [`drawBlur`](https://vicehook.com/api/c/drawBlur.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`drawGradient`](https://vicehook.com/api/c/drawGradient.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#boxes-lines-and-shapes) |
| [`clipBegin`](https://vicehook.com/api/c/clipBegin.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`clipEnd`](https://vicehook.com/api/c/clipEnd.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#show-only-a-part) |
| [`presentRegister`](https://vicehook.com/api/c/presentRegister.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`presentUnregister`](https://vicehook.com/api/c/presentUnregister.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`presentSeen`](https://vicehook.com/api/c/presentSeen.html) | 0.14.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#in-the-games-own-frame) |
| [`captureScreen`](https://vicehook.com/api/c/captureScreen.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#save-a-picture-of-the-game) |
| [`captureScreenState`](https://vicehook.com/api/c/captureScreenState.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Cpp-plugin#save-a-picture-of-the-game) |

## Add menu pages from a C++ plugin

| Function | Since | More |
|---|---|---|
| [`pauseRowAdd`](https://vicehook.com/api/c/pauseRowAdd.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowRemove`](https://vicehook.com/api/c/pauseRowRemove.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowInfo`](https://vicehook.com/api/c/pauseRowInfo.html) | 0.28.1 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`pauseRowPass`](https://vicehook.com/api/c/pauseRowPass.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#add-a-row-to-the-pause-menu) |
| [`alertOpen`](https://vicehook.com/api/c/alertOpen.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertUpdate`](https://vicehook.com/api/c/alertUpdate.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertPoll`](https://vicehook.com/api/c/alertPoll.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertState`](https://vicehook.com/api/c/alertState.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`alertClose`](https://vicehook.com/api/c/alertClose.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#the-games-alert-page) |
| [`settingsSectionAdd`](https://vicehook.com/api/c/settingsSectionAdd.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsSectionRemove`](https://vicehook.com/api/c/settingsSectionRemove.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsRowAdd`](https://vicehook.com/api/c/settingsRowAdd.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`settingsRowRemove`](https://vicehook.com/api/c/settingsRowRemove.html) | 0.29.2 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#a-tab-in-the-games-settings-screen) |
| [`menuPageAdd`](https://vicehook.com/api/c/menuPageAdd.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuItemAdd`](https://vicehook.com/api/c/menuItemAdd.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuItemSet`](https://vicehook.com/api/c/menuItemSet.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuPageOpen`](https://vicehook.com/api/c/menuPageOpen.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#pages-in-vicemenu) |
| [`menuRegistryVersion`](https://vicehook.com/api/c/menuRegistryVersion.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuPageList`](https://vicehook.com/api/c/menuPageList.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuPageInfo`](https://vicehook.com/api/c/menuPageInfo.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuItemInfo`](https://vicehook.com/api/c/menuItemInfo.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuItemUse`](https://vicehook.com/api/c/menuItemUse.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |
| [`menuTakeOpen`](https://vicehook.com/api/c/menuTakeOpen.html) | 0.12.0 | [Menu pages](Add-menu-pages-from-a-Cpp-plugin#draw-the-pages-in-your-own-menu) |

## Peds, weapons, money and the world in C++

| Function | Since | More |
|---|---|---|
| [`pedBoneRotationSet`](https://vicehook.com/api/c/pedBoneRotationSet.html) | 0.20.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneRotationClear`](https://vicehook.com/api/c/pedBoneRotationClear.html) | 0.20.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneTransformSet`](https://vicehook.com/api/c/pedBoneTransformSet.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBoneTransformClear`](https://vicehook.com/api/c/pedBoneTransformClear.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBonesSet`](https://vicehook.com/api/c/pedBonesSet.html) | 0.32.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`cameraViewMode`](https://vicehook.com/api/c/cameraViewMode.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`cameraViewModeSet`](https://vicehook.com/api/c/cameraViewModeSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`raycast`](https://vicehook.com/api/c/raycast.html) | 0.32.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#what-is-between-two-points) |
| [`worldToScreen`](https://vicehook.com/api/c/worldToScreen.html) | 0.32.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#what-is-between-two-points) |
| [`weaponStatGet`](https://vicehook.com/api/c/weaponStatGet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`weaponStatSet`](https://vicehook.com/api/c/weaponStatSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`weaponStatClear`](https://vicehook.com/api/c/weaponStatClear.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#aim-numbers) |
| [`pedAmmo`](https://vicehook.com/api/c/pedAmmo.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#ammo) |
| [`pedAmmoSet`](https://vicehook.com/api/c/pedAmmoSet.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#ammo) |
| [`itemInfoAdd`](https://vicehook.com/api/c/itemInfoAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemInfoRemove`](https://vicehook.com/api/c/itemInfoRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemInfoHas`](https://vicehook.com/api/c/itemInfoHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardAdd`](https://vicehook.com/api/c/awardAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardRemove`](https://vicehook.com/api/c/awardRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`awardHas`](https://vicehook.com/api/c/awardHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceAdd`](https://vicehook.com/api/c/itemPriceAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceRemove`](https://vicehook.com/api/c/itemPriceRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`itemPriceHas`](https://vicehook.com/api/c/itemPriceHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`spawnObject`](https://vicehook.com/api/c/spawnObject.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnVehicle`](https://vicehook.com/api/c/spawnVehicle.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnPed`](https://vicehook.com/api/c/spawnPed.html) | 0.3.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`giveWeapon`](https://vicehook.com/api/c/giveWeapon.html) | 0.6.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`giveItem`](https://vicehook.com/api/c/giveItem.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`itemCount`](https://vicehook.com/api/c/itemCount.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wardrobeItems`](https://vicehook.com/api/c/wardrobeItems.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`itemAwardGrant`](https://vicehook.com/api/c/itemAwardGrant.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`shopItemAdd`](https://vicehook.com/api/c/shopItemAdd.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`shopItemRemove`](https://vicehook.com/api/c/shopItemRemove.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`shopItems`](https://vicehook.com/api/c/shopItems.html) | 0.19.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#clothes-and-items-of-your-own) |
| [`wheelItemAdd`](https://vicehook.com/api/c/wheelItemAdd.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wheelItemRemove`](https://vicehook.com/api/c/wheelItemRemove.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`wheelItemHas`](https://vicehook.com/api/c/wheelItemHas.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#weapons-and-items) |
| [`worldGetAll`](https://vicehook.com/api/c/worldGetAll.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#find-what-is-in-the-world) |
| [`worldGetNear`](https://vicehook.com/api/c/worldGetNear.html) | 0.32.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#find-what-is-in-the-world) |
| [`poolCapacity`](https://vicehook.com/api/c/poolCapacity.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#find-what-is-in-the-world) |
| [`scriptSpawnCount`](https://vicehook.com/api/c/scriptSpawnCount.html) | 0.22.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`scriptSpawnCounts`](https://vicehook.com/api/c/scriptSpawnCounts.html) | 0.22.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`spawnPedOutfit`](https://vicehook.com/api/c/spawnPedOutfit.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#spawn-things) |
| [`animSceneMake`](https://vicehook.com/api/c/animSceneMake.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneRelease`](https://vicehook.com/api/c/animSceneRelease.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneBind`](https://vicehook.com/api/c/animSceneBind.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneStart`](https://vicehook.com/api/c/animSceneStart.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneEnter`](https://vicehook.com/api/c/animSceneEnter.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneState`](https://vicehook.com/api/c/animSceneState.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneSet`](https://vicehook.com/api/c/animSceneSet.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneGet`](https://vicehook.com/api/c/animSceneGet.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`animSceneList`](https://vicehook.com/api/c/animSceneList.html) | 0.30.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#anim-scenes) |
| [`outfitSave`](https://vicehook.com/api/c/outfitSave.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`outfitApply`](https://vicehook.com/api/c/outfitApply.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`outfitRelease`](https://vicehook.com/api/c/outfitRelease.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`pedsDressed`](https://vicehook.com/api/c/pedsDressed.html) | 0.23.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#whole-outfits) |
| [`pedWorn`](https://vicehook.com/api/c/pedWorn.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornRemove`](https://vicehook.com/api/c/pedWornRemove.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornRemoveCategories`](https://vicehook.com/api/c/pedWornRemoveCategories.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornKeys`](https://vicehook.com/api/c/pedWornKeys.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedWornEquip`](https://vicehook.com/api/c/pedWornEquip.html) | 0.29.2 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#one-piece-at-a-time) |
| [`pedBody`](https://vicehook.com/api/c/pedBody.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`pedBodySet`](https://vicehook.com/api/c/pedBodySet.html) | 0.28.1 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#bodies-and-bones) |
| [`timecycleSet`](https://vicehook.com/api/c/timecycleSet.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleClear`](https://vicehook.com/api/c/timecycleClear.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarGet`](https://vicehook.com/api/c/timecycleVarGet.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarSet`](https://vicehook.com/api/c/timecycleVarSet.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`timecycleVarClear`](https://vicehook.com/api/c/timecycleVarClear.html) | 0.18.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#camera-and-screen-look) |
| [`moneyGet`](https://vicehook.com/api/c/moneyGet.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#money) |
| [`moneyAdd`](https://vicehook.com/api/c/moneyAdd.html) | 0.14.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#money) |
| [`entityOwnerSet`](https://vicehook.com/api/c/entityOwnerSet.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |
| [`entityOwnerGet`](https://vicehook.com/api/c/entityOwnerGet.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |
| [`entitiesOwnedBy`](https://vicehook.com/api/c/entitiesOwnedBy.html) | 0.21.0 | [World and player](Peds-weapons-money-and-the-world-in-Cpp#say-which-entities-are-yours) |

## Change vehicles in C++

| Function | Since | More |
|---|---|---|
| [`vehicleModFits`](https://vicehook.com/api/c/vehicleModFits.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`vehiclePartValue`](https://vicehook.com/api/c/vehiclePartValue.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`vehicleHandlingSet`](https://vicehook.com/api/c/vehicleHandlingSet.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleHandlingGet`](https://vicehook.com/api/c/vehicleHandlingGet.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleHandlingReset`](https://vicehook.com/api/c/vehicleHandlingReset.html) | 0.22.0 | [Vehicles](Change-vehicles-in-Cpp#handling) |
| [`vehicleSirenTraffic`](https://vicehook.com/api/c/vehicleSirenTraffic.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`vehiclePedal`](https://vicehook.com/api/c/vehiclePedal.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`vehicleWheels`](https://vicehook.com/api/c/vehicleWheels.html) | 0.29.2 | [Vehicles](Change-vehicles-in-Cpp#wheels-pedals-and-sirens) |
| [`radioStationAdd`](https://vicehook.com/api/c/radioStationAdd.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationRemove`](https://vicehook.com/api/c/radioStationRemove.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationIcon`](https://vicehook.com/api/c/radioStationIcon.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationTune`](https://vicehook.com/api/c/radioStationTune.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`radioStationNow`](https://vicehook.com/api/c/radioStationNow.html) | 0.24.0 | [Vehicles](Change-vehicles-in-Cpp#your-own-radio-station) |
| [`vehiclePlateGet`](https://vicehook.com/api/c/vehiclePlateGet.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#the-license-plate) |
| [`vehiclePlateSet`](https://vicehook.com/api/c/vehiclePlateSet.html) | 0.21.0 | [Vehicles](Change-vehicles-in-Cpp#the-license-plate) |
| [`getVehicleParts`](https://vicehook.com/api/c/getVehicleParts.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`addVehiclePart`](https://vicehook.com/api/c/addVehiclePart.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`removeVehiclePart`](https://vicehook.com/api/c/removeVehiclePart.html) | 0.9.0 | [Vehicles](Change-vehicles-in-Cpp#parts) |
| [`paintNearest`](https://vicehook.com/api/c/paintNearest.html) | 0.27.0 | [Vehicles](Change-vehicles-in-Cpp#paint) |
| [`vehiclePaintNearest`](https://vicehook.com/api/c/vehiclePaintNearest.html) | 0.27.0 | [Vehicles](Change-vehicles-in-Cpp#paint) |

## Map markers, HUD messages and phone apps in C++

| Function | Since | More |
|---|---|---|
| [`mapMarkerAdd`](https://vicehook.com/api/c/mapMarkerAdd.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerAddForEntity`](https://vicehook.com/api/c/mapMarkerAddForEntity.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerMove`](https://vicehook.com/api/c/mapMarkerMove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerRemove`](https://vicehook.com/api/c/mapMarkerRemove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerName`](https://vicehook.com/api/c/mapMarkerName.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`mapMarkerSprite`](https://vicehook.com/api/c/mapMarkerSprite.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerColour`](https://vicehook.com/api/c/mapMarkerColour.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerScale`](https://vicehook.com/api/c/mapMarkerScale.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-markers-icon-colour-and-size) |
| [`mapMarkerInfo`](https://vicehook.com/api/c/mapMarkerInfo.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#map-markers) |
| [`pictureDictionaryLoad`](https://vicehook.com/api/c/pictureDictionaryLoad.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteAdd`](https://vicehook.com/api/c/mapSpriteAdd.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteSwap`](https://vicehook.com/api/c/mapSpriteSwap.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`mapSpriteRestore`](https://vicehook.com/api/c/mapSpriteRestore.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`uiPictureSwap`](https://vicehook.com/api/c/uiPictureSwap.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`uiPictureRestore`](https://vicehook.com/api/c/uiPictureRestore.html) | 0.20.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#your-own-map-icons) |
| [`hudObjective`](https://vicehook.com/api/c/hudObjective.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudObjectiveClear`](https://vicehook.com/api/c/hudObjectiveClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudObjectiveGet`](https://vicehook.com/api/c/hudObjectiveGet.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudHint`](https://vicehook.com/api/c/hudHint.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudHintClear`](https://vicehook.com/api/c/hudHintClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudMessageStatus`](https://vicehook.com/api/c/hudMessageStatus.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitle`](https://vicehook.com/api/c/hudSubtitle.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitleClear`](https://vicehook.com/api/c/hudSubtitleClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudSubtitleCount`](https://vicehook.com/api/c/hudSubtitleCount.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudNotice`](https://vicehook.com/api/c/hudNotice.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudNoticeClear`](https://vicehook.com/api/c/hudNoticeClear.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-objective-line-hints-and-subtitles) |
| [`hudTextCard`](https://vicehook.com/api/c/hudTextCard.html) | 0.33.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#text-cards) |
| [`hudTextCardStatus`](https://vicehook.com/api/c/hudTextCardStatus.html) | 0.33.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#text-cards) |
| [`hudTextCardOpened`](https://vicehook.com/api/c/hudTextCardOpened.html) | 0.33.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#text-cards) |
| [`hudTextCardClear`](https://vicehook.com/api/c/hudTextCardClear.html) | 0.33.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#text-cards) |
| [`hudPrompt`](https://vicehook.com/api/c/hudPrompt.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptFor`](https://vicehook.com/api/c/hudPromptFor.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptPressed`](https://vicehook.com/api/c/hudPromptPressed.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptShown`](https://vicehook.com/api/c/hudPromptShown.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`hudPromptDelete`](https://vicehook.com/api/c/hudPromptDelete.html) | 0.14.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#ask-the-player-with-a-button-prompt) |
| [`textLabelSet`](https://vicehook.com/api/c/textLabelSet.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`textLabelClear`](https://vicehook.com/api/c/textLabelClear.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`textLabelGet`](https://vicehook.com/api/c/textLabelGet.html) | 0.16.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#change-a-text-of-the-game) |
| [`phoneAppAdd`](https://vicehook.com/api/c/phoneAppAdd.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneAppRemove`](https://vicehook.com/api/c/phoneAppRemove.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneAppBadge`](https://vicehook.com/api/c/phoneAppBadge.html) | 0.33.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneAppShown`](https://vicehook.com/api/c/phoneAppShown.html) | 0.10.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-tile) |
| [`phoneHomeApps`](https://vicehook.com/api/c/phoneHomeApps.html) | 0.26.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneHomeStatus`](https://vicehook.com/api/c/phoneHomeStatus.html) | 0.27.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneHomeGeneration`](https://vicehook.com/api/c/phoneHomeGeneration.html) | 0.28.1 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneFocusedApp`](https://vicehook.com/api/c/phoneFocusedApp.html) | 0.26.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneThreads`](https://vicehook.com/api/c/phoneThreads.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneMessages`](https://vicehook.com/api/c/phoneMessages.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneMessageState`](https://vicehook.com/api/c/phoneMessageState.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneContacts`](https://vicehook.com/api/c/phoneContacts.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneSims`](https://vicehook.com/api/c/phoneSims.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneSimThreads`](https://vicehook.com/api/c/phoneSimThreads.html) | 0.29.2 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneReminders`](https://vicehook.com/api/c/phoneReminders.html) | 0.30.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneCall`](https://vicehook.com/api/c/phoneCall.html) | 0.32.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#read-the-phone) |
| [`phoneScreenShow`](https://vicehook.com/api/c/phoneScreenShow.html) | 0.24.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-screen) |
| [`phoneScreenOpen`](https://vicehook.com/api/c/phoneScreenOpen.html) | 0.24.0 | [Phone and HUD](Map-markers-HUD-messages-and-phone-apps-in-Cpp#the-screen) |

## Events, sounds and settings in a C++ plugin

| Function | Since | More |
|---|---|---|
| [`eventSubscribe`](https://vicehook.com/api/c/eventSubscribe.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`eventUnsubscribe`](https://vicehook.com/api/c/eventUnsubscribe.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`eventEmit`](https://vicehook.com/api/c/eventEmit.html) | 0.12.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#send-events-to-lua-mods-and-other-plugins) |
| [`audioPlay`](https://vicehook.com/api/c/audioPlay.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioPlayAt`](https://vicehook.com/api/c/audioPlayAt.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioError`](https://vicehook.com/api/c/audioError.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioStop`](https://vicehook.com/api/c/audioStop.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioVolume`](https://vicehook.com/api/c/audioVolume.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioPlaying`](https://vicehook.com/api/c/audioPlaying.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioState`](https://vicehook.com/api/c/audioState.html) | 0.14.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`audioMove`](https://vicehook.com/api/c/audioMove.html) | 0.16.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#play-a-sound-file) |
| [`logLine`](https://vicehook.com/api/c/logLine.html) | 0.1.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#write-to-the-log) |
| [`configGetInt`](https://vicehook.com/api/c/configGetInt.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`configGetFloat`](https://vicehook.com/api/c/configGetFloat.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`configGetBool`](https://vicehook.com/api/c/configGetBool.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`configGetString`](https://vicehook.com/api/c/configGetString.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`configSet`](https://vicehook.com/api/c/configSet.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`configVersion`](https://vicehook.com/api/c/configVersion.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#settings) |
| [`modLog`](https://vicehook.com/api/c/modLog.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#write-to-the-log) |
| [`configGetStringIn`](https://vicehook.com/api/c/configGetStringIn.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#a-file-by-its-path) |
| [`configSetIn`](https://vicehook.com/api/c/configSetIn.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#a-file-by-its-path) |
| [`configVersionIn`](https://vicehook.com/api/c/configVersionIn.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#a-file-by-its-path) |
| [`modLogIn`](https://vicehook.com/api/c/modLogIn.html) | 0.32.0 | [Events and storage](Events-sounds-and-settings-in-a-Cpp-plugin#a-file-by-its-path) |

## The game's functions, fields and memory in C++

| Function | Since | More |
|---|---|---|
| [`gameImageSet`](https://vicehook.com/api/c/gameImageSet.html) | 0.17.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`getGameBase`](https://vicehook.com/api/c/getGameBase.html) | 0.1.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`memRead`](https://vicehook.com/api/c/memRead.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`memWrite`](https://vicehook.com/api/c/memWrite.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`hookInstall`](https://vicehook.com/api/c/hookInstall.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`hookRemove`](https://vicehook.com/api/c/hookRemove.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`patternFind`](https://vicehook.com/api/c/patternFind.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#hook-a-game-function) |
| [`getGameImage`](https://vicehook.com/api/c/getGameImage.html) | 0.12.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-write-memory-without-a-crash) |
| [`gameFn`](https://vicehook.com/api/c/gameFn.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#call-an-engine-function-by-name) |
| [`gameFieldInfo`](https://vicehook.com/api/c/gameFieldInfo.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |
| [`gameFieldGet`](https://vicehook.com/api/c/gameFieldGet.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |
| [`gameFieldSet`](https://vicehook.com/api/c/gameFieldSet.html) | 0.20.0 | [Engine and memory](The-game-s-functions-fields-and-memory-in-Cpp#read-and-change-a-game-field-by-name) |

## Game files, catalogues and textures in C++

| Function | Since | More |
|---|---|---|
| [`catalogGet`](https://vicehook.com/api/c/catalogGet.html) | 0.21.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#catalogues) |
| [`catalogGetError`](https://vicehook.com/api/c/catalogGetError.html) | 0.21.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#catalogues) |
| [`thumbGet`](https://vicehook.com/api/c/thumbGet.html) | 0.22.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#pictures-of-vehicles-and-weapons) |
| [`thumbGetError`](https://vicehook.com/api/c/thumbGetError.html) | 0.22.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#pictures-of-vehicles-and-weapons) |
| [`streamFiles`](https://vicehook.com/api/c/streamFiles.html) | 0.19.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#loose-files-the-game-loaded) |
| [`textureSwapAdd`](https://vicehook.com/api/c/textureSwapAdd.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureSwapRemove`](https://vicehook.com/api/c/textureSwapRemove.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureReplace`](https://vicehook.com/api/c/textureReplace.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`textureSwapReads`](https://vicehook.com/api/c/textureSwapReads.html) | 0.25.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#swap-a-texture-while-the-game-runs) |
| [`rpfModInstall`](https://vicehook.com/api/c/rpfModInstall.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModUninstall`](https://vicehook.com/api/c/rpfModUninstall.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModList`](https://vicehook.com/api/c/rpfModList.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModJobState`](https://vicehook.com/api/c/rpfModJobState.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModJobOutput`](https://vicehook.com/api/c/rpfModJobOutput.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |
| [`rpfModInfo`](https://vicehook.com/api/c/rpfModInfo.html) | 0.13.0 | [Game files](Game-files-catalogues-and-textures-in-Cpp#install-a-vicerpf-mod-from-your-plugin) |

## Compatibility, versions and updates in C++

| Function | Since | More |
|---|---|---|
| [`updatesState`](https://vicehook.com/api/c/updatesState.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesAnswer`](https://vicehook.com/api/c/updatesAnswer.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesCheck`](https://vicehook.com/api/c/updatesCheck.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesStatus`](https://vicehook.com/api/c/updatesStatus.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`updatesList`](https://vicehook.com/api/c/updatesList.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#for-a-menu) |
| [`getGameVersion`](https://vicehook.com/api/c/getGameVersion.html) | 0.1.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getGameBuildName`](https://vicehook.com/api/c/getGameBuildName.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`gameStoryKnown`](https://vicehook.com/api/c/gameStoryKnown.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getHookFeature`](https://vicehook.com/api/c/getHookFeature.html) | 0.12.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getHookVersion`](https://vicehook.com/api/c/getHookVersion.html) | 0.1.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`getNativeCount`](https://vicehook.com/api/c/getNativeCount.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getLayerName`](https://vicehook.com/api/c/getLayerName.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getLogPath`](https://vicehook.com/api/c/getLogPath.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getPatterns`](https://vicehook.com/api/c/getPatterns.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`getPluginCount`](https://vicehook.com/api/c/getPluginCount.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginTime`](https://vicehook.com/api/c/getPluginTime.html) | 0.12.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginNeeds`](https://vicehook.com/api/c/getPluginNeeds.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`turnPluginOn`](https://vicehook.com/api/c/turnPluginOn.html) | 0.32.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getModAside`](https://vicehook.com/api/c/getModAside.html) | 0.32.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getPluginInfo`](https://vicehook.com/api/c/getPluginInfo.html) | 0.9.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#the-plugins-that-are-loaded) |
| [`getHookBuild`](https://vicehook.com/api/c/getHookBuild.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#versions-and-features) |
| [`supportBundle`](https://vicehook.com/api/c/supportBundle.html) | 0.21.0 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
| [`setPerfLog`](https://vicehook.com/api/c/setPerfLog.html) | 0.9.1 | [Compatibility](Compatibility-versions-and-updates-in-Cpp#information-for-a-bug-report) |
