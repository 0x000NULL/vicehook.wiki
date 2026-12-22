Each `vh` function a Lua mod can call, its first release and the page that shows how to use it.

## Lua mods: folder, manifest and limits

| Function | Since | More |
|---|---|---|
| [`vh.notify`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.notify.html) | 0.9.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#messages-and-the-log) |
| [`vh.log`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.log.html) | 0.9.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#messages-and-the-log) |
| [`vh.version`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.version.html) | 0.9.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |
| [`vh.session`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.session.html) | 0.9.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |
| [`vh.has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.has.html) | 0.12.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |
| [`vh.perf`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.perf.html) | 0.12.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |
| [`vh.platform`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.platform.html) | 0.16.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |
| [`vh.stats`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.stats.html) | 0.16.0 | [How a Lua mod works](Lua-mods-folder-manifest-and-limits#about-the-mod-and-the-machine) |

## Call the game from Lua (natives)

| Function | Since | More |
|---|---|---|
| [`vh.native`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.native.html) | 0.9.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.buffer`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.buffer.html) | 0.12.0 | [Natives and buffers](Call-the-game-from-Lua-natives#buffers) |
| [`vh.joaat`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.joaat.html) | 0.12.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.model_hash`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.model_hash.html) | 0.12.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.mem_read`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.mem_read.html) | 0.12.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.game_base`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_base.html) | 0.12.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.native_id`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.native_id.html) | 0.16.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |
| [`vh.mem_string`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.mem_string.html) | 0.16.0 | [Natives and buffers](Call-the-game-from-Lua-natives#functions) |

## Menu pages in Lua

| Function | Since | More |
|---|---|---|
| [`vh.page`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.page.html) | 0.9.0 | [Menu pages](Menu-pages-in-Lua#pages) |
| [`vh.back`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.back.html) | 0.9.0 | [Menu pages](Menu-pages-in-Lua#pages) |
| [`vh.ask_text`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ask_text.html) | 0.9.0 | [Menu pages](Menu-pages-in-Lua#ask-for-a-text) |
| [`vh.asking`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.asking.html) | 0.31.0 | [Menu pages](Menu-pages-in-Lua#ask-for-a-text) |

## Keys, the pad and the mouse in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.hotkey`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hotkey.html) | 0.9.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.on_frame`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.on_frame.html) | 0.9.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.key_down`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.key_down.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.key_pressed`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.key_pressed.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.on_key`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.on_key.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.pad`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pad.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.mouse`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.mouse.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.block_input`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.block_input.html) | 0.12.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_owner`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_owner.html) | 0.21.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_owner_close`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_owner_close.html) | 0.21.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_is_top`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_is_top.html) | 0.21.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_claim`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_claim.html) | 0.20.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_release`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_release.html) | 0.20.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |
| [`vh.input_claims`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.input_claims.html) | 0.20.0 | [Keys and frames](Keys-the-pad-and-the-mouse-in-a-Lua-mod#functions) |

## Draw on the screen from a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.text_width`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.text_width.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.texture`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.texture.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#your-own-picture-on-the-screen) |
| [`vh.thumb`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.thumb.html) | 0.22.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#your-own-picture-on-the-screen) |
| [`vh.draw.rect`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.rect.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.line`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.line.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.poly`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.poly.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.text`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.text.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.image`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.image.html) | 0.12.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#your-own-picture-on-the-screen) |
| [`vh.draw.text_styled`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.text_styled.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#text-with-an-outline-a-shadow-or-a-gradient) |
| [`vh.draw.layer`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.layer.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#keep-a-panel-in-a-layer) |
| [`vh.draw.blur`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.blur.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.gradient`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.gradient.html) | 0.24.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.game_text`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.game_text.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#text-with-an-outline-a-shadow-or-a-gradient) |
| [`vh.draw.image_part`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.image_part.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#your-own-picture-on-the-screen) |
| [`vh.draw.image_part_sdf`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.image_part_sdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#the-games-fonts-and-button-icons) |
| [`vh.font`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.font.html) | 0.16.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#fonts) |
| [`vh.pixels`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pixels.html) | 0.16.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#your-own-picture-on-the-screen) |
| [`vh.screen`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.screen.html) | 0.16.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.layer_begin`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.layer_begin.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#keep-a-panel-in-a-layer) |
| [`vh.layer_end`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.layer_end.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#keep-a-panel-in-a-layer) |
| [`vh.layer_free`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.layer_free.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#keep-a-panel-in-a-layer) |
| [`vh.text_style`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.text_style.html) | 0.21.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#text-with-an-outline-a-shadow-or-a-gradient) |
| [`vh.game_atlas`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_atlas.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#the-games-fonts-and-button-icons) |
| [`vh.game_atlas_sdf`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_atlas_sdf.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#the-games-fonts-and-button-icons) |
| [`vh.game_atlas_glyph`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_atlas_glyph.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#the-games-fonts-and-button-icons) |
| [`vh.game_atlas_icon`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_atlas_icon.html) | 0.20.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#the-games-fonts-and-button-icons) |
| [`vh.draw.clip`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.clip.html) | 0.16.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |
| [`vh.draw.outline`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.draw.outline.html) | 0.16.0 | [Drawing](Draw-on-the-screen-from-a-Lua-mod#shapes-and-text) |

## Windows with buttons and sliders in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.ui.window`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.window.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.focus`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.focus.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.label`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.label.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.button`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.button.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.checkbox`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.checkbox.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.slider`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.slider.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.text_input`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.text_input.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.list`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.list.html) | 0.12.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.separator`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.separator.html) | 0.16.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.same_line`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.same_line.html) | 0.16.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.push_color`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.push_color.html) | 0.16.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |
| [`vh.ui.pop_color`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui.pop_color.html) | 0.16.0 | [Widgets](Windows-with-buttons-and-sliders-in-a-Lua-mod#functions) |

## Save settings and files in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.read_file`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.read_file.html) | 0.9.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#files) |
| [`vh.write_file`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.write_file.html) | 0.9.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#files) |
| [`vh.settings`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.settings.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#settings) |
| [`vh.json.encode`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.json.encode.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#json) |
| [`vh.json.decode`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.json.decode.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#json) |
| [`vh.store.get`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.store.get.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#store) |
| [`vh.store.set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.store.set.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#store) |
| [`vh.store.delete`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.store.delete.html) | 0.12.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#store) |
| [`vh.store.keys`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.store.keys.html) | 0.16.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#store) |
| [`vh.store.clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.store.clear.html) | 0.16.0 | [Settings and files](Save-settings-and-files-in-a-Lua-mod#store) |

## Timers, waiting and events in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.ticks`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ticks.html) | 0.9.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.after`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.after.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.every`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.every.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.cancel`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.cancel.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.wait`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.wait.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.game_time`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_time.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |
| [`vh.on`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.on.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#send-events-between-mods-the-event-bus) |
| [`vh.off`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.off.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#send-events-between-mods-the-event-bus) |
| [`vh.emit`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.emit.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#send-events-between-mods-the-event-bus) |
| [`vh.hold_saves`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hold_saves.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#know-when-the-game-saves) |
| [`vh.autosave_running`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.autosave_running.html) | 0.12.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#know-when-the-game-saves) |
| [`vh.cancel_all`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.cancel_all.html) | 0.16.0 | [Timers and events](Timers-waiting-and-events-in-a-Lua-mod#timers) |

## Map markers, weapons, clothes and story in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.marker_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_add.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.marker_add_for`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_add_for.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.marker_move`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_move.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.marker_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_remove.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.marker_name`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_name.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.marker_sprite`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_sprite.html) | 0.18.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-icons-change-a-markers-sprite-colour-and-size) |
| [`vh.marker_colour`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_colour.html) | 0.18.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-icons-change-a-markers-sprite-colour-and-size) |
| [`vh.marker_scale`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_scale.html) | 0.18.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-icons-change-a-markers-sprite-colour-and-size) |
| [`vh.marker_info`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.marker_info.html) | 0.18.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#map-markers) |
| [`vh.flow_state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.flow_state.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#the-story) |
| [`vh.flow_active`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.flow_active.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#the-story) |
| [`vh.flow`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.flow.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#the-story) |
| [`vh.give_weapon`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.give_weapon.html) | 0.12.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.wheel_item_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.wheel_item_add.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.wheel_item_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.wheel_item_remove.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.wheel_item_has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.wheel_item_has.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.ped_worn`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_worn.html) | 0.28.1 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_worn_keys`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_worn_keys.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_worn_equip`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_worn_equip.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_worn_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_worn_remove.html) | 0.28.1 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_worn_remove_categories`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_worn_remove_categories.html) | 0.28.1 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_body`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_body.html) | 0.28.1 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.ped_body_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_body_set.html) | 0.28.1 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#clothes-and-body) |
| [`vh.timecycle_var`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.timecycle_var.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#camera-and-picture) |
| [`vh.timecycle_var_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.timecycle_var_set.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#camera-and-picture) |
| [`vh.timecycle_var_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.timecycle_var_clear.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#camera-and-picture) |
| [`vh.game_field`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_field.html) | 0.20.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#game-fields) |
| [`vh.game_field_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_field_set.html) | 0.20.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#game-fields) |
| [`vh.game_field_info`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.game_field_info.html) | 0.20.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#game-fields) |
| [`vh.camera_view_mode`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.camera_view_mode.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#camera-and-picture) |
| [`vh.camera_view_mode_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.camera_view_mode_set.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#camera-and-picture) |
| [`vh.weapon_stat`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.weapon_stat.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.weapon_stat_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.weapon_stat_set.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.weapon_stat_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.weapon_stat_clear.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.ped_ammo`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_ammo.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.ped_ammo_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ped_ammo_set.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#weapons-and-ammo) |
| [`vh.item_info_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_info_add.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.item_info_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_info_remove.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.item_info_has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_info_has.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.award_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.award_add.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.award_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.award_remove.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.award_has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.award_has.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.item_price_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_price_add.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.item_price_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_price_remove.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.item_price_has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_price_has.html) | 0.29.2 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#make-an-item) |
| [`vh.picture_dictionary`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.picture_dictionary.html) | 0.21.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#your-own-map-icon-from-a-picture) |
| [`vh.map_sprite`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.map_sprite.html) | 0.21.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#your-own-map-icon-from-a-picture) |
| [`vh.map_sprite_swap`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.map_sprite_swap.html) | 0.21.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#your-own-map-icon-from-a-picture) |
| [`vh.map_sprite_restore`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.map_sprite_restore.html) | 0.21.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#your-own-map-icon-from-a-picture) |
| [`vh.item_count`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_count.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.wardrobe`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.wardrobe.html) | 0.30.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.item_award`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.item_award.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.shop_items`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.shop_items.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.shop_item_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.shop_item_add.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.shop_item_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.shop_item_remove.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.shop_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.shop_clear.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#items-awards-and-shops) |
| [`vh.stream_files`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.stream_files.html) | 0.19.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#loose-files) |
| [`vh.missions`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.missions.html) | 0.16.0 | [The game and player](Map-markers-weapons-clothes-and-story-in-a-Lua-mod#the-story) |

## HUD messages, phone apps and the pause menu in Lua

| Function | Since | More |
|---|---|---|
| [`vh.phone.show`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.show.html) | 0.24.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone.hide`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.hide.html) | 0.24.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone.is_open`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.is_open.html) | 0.24.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone.screen`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.screen.html) | 0.24.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone.home_apps`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.home_apps.html) | 0.26.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.home_status`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.home_status.html) | 0.27.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.threads`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.threads.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.messages`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.messages.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.message_state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.message_state.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.contacts`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.contacts.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.sims`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.sims.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.sim_threads`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.sim_threads.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.reminders`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.reminders.html) | 0.30.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.wallpaper_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.wallpaper_set.html) | 0.27.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#swap-the-phones-icons-and-wallpaper) |
| [`vh.phone.wallpaper_restore`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.wallpaper_restore.html) | 0.27.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#swap-the-phones-icons-and-wallpaper) |
| [`vh.phone.state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.state.html) | 0.28.1 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.phone.selected_app`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone.selected_app.html) | 0.26.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#read-the-phone) |
| [`vh.pause.row_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pause.row_add.html) | 0.28.1 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-row-to-the-pause-menu) |
| [`vh.pause.row_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pause.row_remove.html) | 0.28.1 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-row-to-the-pause-menu) |
| [`vh.pause.row_state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pause.row_state.html) | 0.28.1 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-row-to-the-pause-menu) |
| [`vh.pause.row_pass`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.pause.row_pass.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-row-to-the-pause-menu) |
| [`vh.alert.open`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.alert.open.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#open-the-games-alert-page) |
| [`vh.alert.update`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.alert.update.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#open-the-games-alert-page) |
| [`vh.alert.poll`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.alert.poll.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#open-the-games-alert-page) |
| [`vh.alert.state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.alert.state.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#open-the-games-alert-page) |
| [`vh.alert.close`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.alert.close.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#open-the-games-alert-page) |
| [`vh.phone_app_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone_app_add.html) | 0.12.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone_app_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone_app_remove.html) | 0.12.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.phone_app_shown`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.phone_app_shown.html) | 0.12.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-an-app-to-the-phone) |
| [`vh.hud.objective`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.objective.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.objective_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.objective_clear.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.objective_text`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.objective_text.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.hint`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.hint.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.subtitle`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.subtitle.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.tip`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.tip.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.toast`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.toast.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.prompt`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.prompt.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.pressed`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.pressed.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.choices`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.choices.html) | 0.16.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.chosen`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.chosen.html) | 0.16.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.hud.clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.hud.clear.html) | 0.14.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#messages-on-the-hud) |
| [`vh.text_label`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.text_label.html) | 0.16.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#change-a-text-of-the-game) |
| [`vh.text_label_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.text_label_clear.html) | 0.16.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#change-a-text-of-the-game) |
| [`vh.text_label_get`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.text_label_get.html) | 0.16.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#change-a-text-of-the-game) |
| [`vh.settings_tab_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.settings_tab_add.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-tab-to-the-settings-screen) |
| [`vh.settings_tab_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.settings_tab_remove.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-tab-to-the-settings-screen) |
| [`vh.settings_row_add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.settings_row_add.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-tab-to-the-settings-screen) |
| [`vh.settings_row_remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.settings_row_remove.html) | 0.29.2 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#add-a-tab-to-the-settings-screen) |
| [`vh.ui_picture_swap`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui_picture_swap.html) | 0.21.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#swap-the-phones-icons-and-wallpaper) |
| [`vh.ui_picture_restore`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.ui_picture_restore.html) | 0.21.0 | [HUD and phone](HUD-messages-phone-apps-and-the-pause-menu-in-Lua#swap-the-phones-icons-and-wallpaper) |

## Animations, bones and sound in a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.audio.play`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.play.html) | 0.14.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.audio.play_at`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.play_at.html) | 0.14.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.audio.stop`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.stop.html) | 0.14.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.audio.volume`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.volume.html) | 0.14.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.bone_rotation`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.bone_rotation.html) | 0.20.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#turn-move-or-grow-a-bone) |
| [`vh.bone_rotation_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.bone_rotation_clear.html) | 0.20.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#turn-move-or-grow-a-bone) |
| [`vh.bone_transform`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.bone_transform.html) | 0.28.1 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#turn-move-or-grow-a-bone) |
| [`vh.bone_transform_clear`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.bone_transform_clear.html) | 0.28.1 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#turn-move-or-grow-a-bone) |
| [`vh.radio.add`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.radio.add.html) | 0.31.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#your-own-radio-station) |
| [`vh.radio.remove`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.radio.remove.html) | 0.31.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#your-own-radio-station) |
| [`vh.radio.icon`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.radio.icon.html) | 0.31.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#your-own-radio-station) |
| [`vh.radio.tune`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.radio.tune.html) | 0.31.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#your-own-radio-station) |
| [`vh.radio.now`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.radio.now.html) | 0.31.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#your-own-radio-station) |
| [`vh.anim_scene.make`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.make.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.release`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.release.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.bind`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.bind.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.start`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.start.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.enter`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.enter.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.state`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.state.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.list`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.list.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.has`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.has.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.set_bool`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.set_bool.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.set_int`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.set_int.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.set_float`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.set_float.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.set_hash`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.set_hash.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.get_bool`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.get_bool.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.get_int`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.get_int.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.get_float`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.get_float.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.anim_scene.get_hash`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim_scene.get_hash.html) | 0.30.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#run-one-of-the-games-anim-scenes) |
| [`vh.audio.playing`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.playing.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.audio.move`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.audio.move.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-a-sound-at-a-place) |
| [`vh.anim.exists`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.exists.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.request`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.request.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.loaded`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.loaded.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.release`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.release.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.play`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.play.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.stop`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.stop.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |
| [`vh.anim.playing`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.anim.playing.html) | 0.16.0 | [Animation and sound](Animations-bones-and-sound-in-a-Lua-mod#play-an-animation) |

## Spawn cars, people and objects from a Lua mod

| Function | Since | More |
|---|---|---|
| [`vh.spawn_vehicle`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.spawn_vehicle.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#spawn-a-car-a-person-or-an-object) |
| [`vh.spawn_ped`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.spawn_ped.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#spawn-a-car-a-person-or-an-object) |
| [`vh.spawn_object`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.spawn_object.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#spawn-a-car-a-person-or-an-object) |
| [`vh.delete_entity`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.delete_entity.html) | 0.31.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#delete-what-you-spawned) |
| [`vh.model_key`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.model_key.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#find-a-models-name) |
| [`vh.model_name`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.model_name.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#find-a-models-name) |
| [`vh.find_model`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.find_model.html) | 0.9.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#find-a-models-name) |
| [`vh.change_model`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.change_model.html) | 0.9.1 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#change-the-players-model) |
| [`vh.back_to_own`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.back_to_own.html) | 0.9.1 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#change-the-players-model) |
| [`vh.entity_owner`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.entity_owner.html) | 0.21.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#say-which-entities-are-yours) |
| [`vh.entities_owned`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.entities_owned.html) | 0.21.0 | [Spawning](Spawn-cars-people-and-objects-from-a-Lua-mod#say-which-entities-are-yours) |

## Change a car from a Lua mod: paint, parts, plate and wheels

| Function | Since | More |
|---|---|---|
| [`vh.vehicle_parts`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_parts.html) | 0.9.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#parts) |
| [`vh.add_part`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.add_part.html) | 0.9.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#parts) |
| [`vh.remove_part`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.remove_part.html) | 0.9.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#parts) |
| [`vh.vehicle_pedal`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_pedal.html) | 0.29.2 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#wheels-and-pedals) |
| [`vh.vehicle_wheels`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_wheels.html) | 0.29.2 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#wheels-and-pedals) |
| [`vh.vehicle_plate`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_plate.html) | 0.21.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#the-license-plate) |
| [`vh.vehicle_plate_set`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_plate_set.html) | 0.21.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#the-license-plate) |
| [`vh.paint_nearest`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.paint_nearest.html) | 0.27.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#paint) |
| [`vh.vehicle_paint_nearest`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.vehicle_paint_nearest.html) | 0.27.0 | [Vehicles](Change-a-car-from-a-Lua-mod-paint-parts-plate-and-wheels#paint) |

## Modules, other mods and editing while the game runs

| Function | Since | More |
|---|---|---|
| [`vh.import`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.import.html) | 0.12.0 | [Modules and other mods](Modules-other-mods-and-editing-while-the-game-runs#offer-functions-to-other-mods) |
| [`vh.keep`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.keep.html) | 0.12.0 | [Modules and other mods](Modules-other-mods-and-editing-while-the-game-runs#keep-values-over-a-reload) |
| [`vh.kept`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.kept.html) | 0.12.0 | [Modules and other mods](Modules-other-mods-and-editing-while-the-game-runs#keep-values-over-a-reload) |
| [`vh.on_unload`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.on_unload.html) | 0.16.0 | [Modules and other mods](Modules-other-mods-and-editing-while-the-game-runs#clean-up-when-the-mod-closes) |
| [`vh.imports`](https://projects.ethanaldrich.net/vicehook/api/lua/vh.imports.html) | 0.16.0 | [Modules and other mods](Modules-other-mods-and-editing-while-the-game-runs#offer-functions-to-other-mods) |
