ViceHook adds functions for the things natives in GTA VI don't do well: spawning, giving weapons and items, clothes, bones, ammo and money. This page has all of them, and the camera and screen look too.

This plugin makes a friend. Press J and a ped dressed like you appears in front of you with a pistol, and you get $500.

```cpp
#include <atomic>

#include "natives.h"

static std::atomic<bool> g_go{false};

static void onKey(DWORD key, WORD, BYTE, BOOL, BOOL, BOOL wasDown, BOOL isUp) {
    if (key == 'J' && !wasDown && !isUp) g_go = true;
}

static void makeFriend() {
    const uint64_t kJason = 0x6B13B6B43F959856ull;  // player_story000_00
    const uint32_t kPistol = 0x63701876;            // WEAPONSPEC_PISTOL_SERVICE_DEFAULT
    const Ped me = PLAYER::PLAYER_PED_ID();
    const Vector3 place = ENTITY::GET_OFFSET_FROM_ENTITY_IN_WORLD_COORDS(me, Vector3{0.0f, 2.0f, 0.0f});

    const uint32_t outfit = outfitSave(me);
    Ped ped{};
    // FALSE with a ped means only the outfit failed, so look at the ped
    if (outfit) spawnPedOutfit(kJason, place, 0.0f, outfit, &ped);
    else spawnPed(kJason, place, 0.0f, &ped);
    if (outfit) outfitRelease(outfit);
    if (!ped.valid()) {
        showNotification("No ped: see ViceHook.log");
        return;
    }
    entityOwnerSet(ped, "make-a-friend");
    giveWeapon(ped, kPistol);
    moneyAdd(VH_MONEY_WALLET, 500);
    // let the ped go, so the game can remove it when you're away
    ENTITY::SET_PED_AS_NO_LONGER_NEEDED(reinterpret_cast<Any>(&ped));
    showNotification("A friend, and $500");
}

static void scriptMain() {
    for (;;) {
        if (g_go.exchange(false)) makeFriend();
        WAIT(0);
    }
}

BOOL APIENTRY DllMain(HMODULE module, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        keyboardHandlerRegister(onKey);
        scriptRegister(module, scriptMain);
    } else if (reason == DLL_PROCESS_DETACH) {
        keyboardHandlerUnregister(onKey);
        scriptUnregister(module);
    }
    return TRUE;
}
```

In the tables, "Script only" means call it from your script. "Own script" is stricter: the function waits, so it only works in `scriptMain` or another function you gave to `scriptRegister`. A key handler or a menu callback can't call it.

Many of them take a joaat, the 32-bit hash of a name. The name is made lowercase first, so the case of its letters doesn't count. You can work one out in your code:

```cpp
auto joaat = [](const char* name) {
    uint32_t hash = 0;
    for (; *name; name++) {
        const char c = *name >= 'A' && *name <= 'Z' ? static_cast<char>(*name + 32) : *name;
        hash += static_cast<uint8_t>(c);
        hash += hash << 10;
        hash ^= hash >> 6;
    }
    hash += hash << 3;
    hash ^= hash >> 11;
    return hash + (hash << 15);
};
const uint32_t pistol = joaat("WEAPONSPEC_PISTOL_SERVICE_DEFAULT");  // 0x63701876
```

## Spawn things

GTA VI has no plain `CREATE_PED`. Its own natives for it run over several frames and need types only the game's scripts have, so use these.

| Export | |
|---|---|
| `spawnObject(modelKey, pos, &object)` | Makes an object and waits for it, a few frames. FALSE with the reason in `ViceHook.log`. Own script. Since 0.3.0. |
| `spawnVehicle(modelKey, pos, heading, &vehicle)` | Makes a vehicle, the same way. Own script. Since 0.3.0. |
| `spawnPed(modelKey, pos, heading, &ped)` | Makes a ped and shows it (the game makes it hidden). Own script. Since 0.3.0. |
| `spawnPedOutfit(modelKey, pos, heading, outfit, &ped)` | `spawnPed`, then puts an outfit from `outfitSave` on it. If only the outfit fails it's FALSE, but `ped` is set. Own script. Since 0.14.0. |
| `scriptSpawnCount(kind, &count, &limit)` | How many peds, vehicles or objects the plugins own together, and the limit. The player's ped isn't counted. A limit of 0 means none was seen. Own script. Since 0.22.0. |
| `scriptSpawnCounts(out, cap)` | The same for every script that owns something, the game's too. Returns how many scripts, or -1 off a script. Own script. Since 0.22.0. |

**Model keys are 64-bit.** They are not the 32-bit hashes from GTA V. A key is the low 64 bits of MurmurHash3 x64_128, seed 0, of the lowercase model name. `menu/spawnlist.h` in the repo has names with their keys. In the game, `GET_ENTITY_MODEL` in the [console](The-console-and-its-commands#call-a-native) shows the key of anything you have a handle for.

**The game stops a script at 120 peds or 98 vehicles**, measured on build 1.0.2.1. It counts what a script owns, however empty the world is. To the game all plugins are one script, so they share that count. `spawnPed` and `spawnVehicle` refuse at that count at once, with a line in the log. No limit was seen for objects at 200. To make room, delete some, or let them go with `SET_PED_AS_NO_LONGER_NEEDED` and `SET_VEHICLE_AS_NO_LONGER_NEEDED`. The game may then remove them when you're away.

How this was worked out is in the [spawning notes](Spawning-entities-research-notes).

## Find what is in the world

| Export | |
|---|---|
| `worldGetAll(kind, out, cap)` | The peds, vehicles or objects that have a script handle now, or the pickups. Returns how many it found, which can be more than `cap`. With `cap` 0 it only counts. -1 when this game build isn't supported. Script only. Since 0.14.0. |
| `poolCapacity(kind, &used, &max)` | How full the game's own list of peds, vehicles or objects is. FALSE for pickups. Any thread. Since 0.21.0. |

The kinds are `VH_WORLD_PEDS`, `VH_WORLD_VEHICLES`, `VH_WORLD_OBJECTS` and `VH_WORLD_PICKUPS`. Pickups are only the ones scripts made with `CREATE_PICKUP`.

**A list of traffic or map objects has gaps.** `worldGetAll` leaves out anything the game hasn't given a script handle. What a mod spawns has one, so your own things are in the list. Traffic often has none. In the worst vehicle count we logged, 117 of 209 had one. In the one object count we logged, 9 of 4,495 did. `poolCapacity` counts them all, with or without a handle.

```cpp
static Entity cars[1024];
int count = worldGetAll(VH_WORLD_VEHICLES, cars, 1024);
if (count > 1024) count = 1024;
for (int i = 0; i < count; i++) {
    if (ENTITY::GET_ENTITY_SPEED(cars[i]) > 40.0f) showNotification("Somebody is in a hurry");
}
```

### Say which entities are yours

A tag tells other mods and cleanup tools who made an entity. It protects nothing. Any mod can still delete it.

| Export | |
|---|---|
| `entityOwnerSet(entity, owner)` | Tags an entity with a name of up to 64 bytes. A null or empty name takes the tag off. FALSE for no such entity, or when 4,096 are tagged already. Script only. Since 0.21.0. |
| `entityOwnerGet(entity, out, cap)` | Copies the tag and returns its whole length, or 0 for none. Script only. Since 0.21.0. |
| `entitiesOwnedBy(owner, out, cap)` | The entities with that tag, and how many. A null owner gives every tagged one. Script only. Since 0.21.0. |

Since 0.31.0, a tag stays as long as the entity exists. In game, two tags set from Lua were still there after 7 seconds, and a deleted entity's tag was gone. Lua and C++ use the same list. Tags set from C++, and tags after your plugin unloads, are not tested yet. Up to 0.30.0, ViceHook lost every tag about a second after you set it, so keep your own list there. If the tag is still there after a [hot reload](Reload-plugins-while-the-game-runs), `entitiesOwnedBy` finds what you made before it.

## Weapons and items

| Export | |
|---|---|
| `giveWeapon(ped, weaponKey)` | Gives a ped one weapon and waits for it. The key is the joaat of its `WEAPONSPEC_*` name. FALSE when the ped hasn't got it afterwards. Own script. Since 0.6.0. |
| `giveItem(ped, itemKey, count)` | Gives 1 to 65,535 of an inventory item, by the joaat of its name. TRUE only when the ped got it. It only takes what the game's weapon table has. Give clothes with an award. Own script. Since 0.14.0. |
| `itemCount(ped, itemKey)` | How many of an item a ped has, or -1 when it can't tell. A clothing piece you own counts 1 or more. Script only. Since 0.19.0. |
| `wardrobeItems(ped, out, cap)` | The key of every item in the player's wardrobe, and how many. Only for the player's ped: -1 for any other. Script only. Since 0.29.2. |
| `itemAwardGrant(award)` | Grants one of the game's awards by the joaat of its name. Everything in the award goes to the player and stays in the save. Returns a transaction id, or 0 when the game refuses it. Script only. Since 0.19.0. |
| `wheelItemAdd(key)` | Puts an item of your mod in the weapon wheel and keeps it there. When the game takes it away, ViceHook gives it again after 3 seconds. Own script. Since 0.29.2. |
| `wheelItemRemove(key)` | Takes it out of the wheel. TRUE once it's gone. From a key handler or a menu callback it's FALSE, and the item goes a moment later. A plugin reload takes out every one. Script only. Since 0.29.2. |
| `wheelItemHas(key)` | Whether the wheel has it now. Script only. Since 0.29.2. |

An item the player had before `wheelItemAdd` stays theirs. Neither function takes it away. How the wheel works is in the [weapon wheel notes](https://github.com/0x000NULL/vicehook/blob/main/docs/research/weapon-wheel.md).

### Ammo

| Export | |
|---|---|
| `pedAmmo(ped, out, cap)` | Fills `VhAmmo` for each weapon: its hash, the magazine size, the rounds in the magazine and the total. Returns how many weapons, or -1 when it can't tell. Script only. Since 0.29.2. |
| `pedAmmoSet(ped, weapon, rounds, total)` | Sets the rounds in the magazine and the total. The total is up to 100,000 and includes the magazine. The rounds can't be more than the magazine holds. TRUE when both read back. FALSE when the ped has no object of that weapon. Script only. Since 0.29.2. |

These only see a weapon that has an object in the world: in the hand or on the body. A weapon the ped carries but doesn't show isn't listed. The game's HUD shows `rounds / (total - rounds)`.

### Aim numbers

| Export | |
|---|---|
| `weaponStatGet(weapon, stat, &value)` | Reads one aim number of a weapon type. Script only. Since 0.29.2. |
| `weaponStatSet(weapon, stat, value)` | Sets it, from 0 to 100. It counts from the next shot. Script only. Since 0.29.2. |
| `weaponStatClear(weapon, stat)` | Gives the game's value back. Weapon 0 is every weapon, and a null stat is every stat. Script only. Since 0.29.2. |

| Stat | What it is |
|---|---|
| `accuracy_spread` | How far the bullets scatter. |
| `recoil_accuracy_max` | How wide the aim circle can get. |
| `recoil_error_time` | How the circle recovers. |
| `recoil_recovery_rate` | How the circle recovers. |

A change is for the weapon type. Everyone who holds that weapon gets it, not only the player. A plugin reload gives the game's values back.

## Money

| Export | |
|---|---|
| `moneyGet(which)` | How much is in one place, or -1 when it can't be read. Script only. Since 0.14.0. |
| `moneyAdd(which, amount)` | Pays money in, as the game does it. FALSE with the reason in the log. Script only, and own script for the checking account. Since 0.14.0. |

| Place | Pay in | Take out |
|---|---|---|
| `VH_MONEY_WALLET`, the current character's cash | Up to $999,999,999 at once | Yes, with a negative amount. FALSE when there isn't enough. |
| `VH_MONEY_STASH`, Jason's stash | Yes | No |
| `VH_MONEY_CHECKING`, BuckMe checking | Up to $16,777,216 at once, since 0.19.0. The save needs the account, which the game opens in chapter 1. | No |
| `VH_MONEY_SAVINGS`, Family Savings | No | No |

This works on build 1.0.2.1. `addStoryCash` is the older way: see [the story](Scripts-and-natives-in-Cpp#the-story).

## Clothes

### Whole outfits

| Export | |
|---|---|
| `outfitSave(ped)` | Keeps a copy of what a ped wears and returns its id, or 0. Script only. Since 0.14.0. |
| `outfitApply(ped, outfit)` | Puts a saved outfit on any ped. It waits for the game to load it, up to 5 seconds. Own script. Since 0.14.0. |
| `outfitRelease(outfit)` | Lets the copy go. Do this when you're done with it. Script only. Since 0.14.0. |
| `pedsDressed(out, cap)` | The peds the game dressed itself in the last frame, or -1 when it can't tell. The first call starts it, so that one gives 0. Script only. Since 0.23.0. |

After the first `pedsDressed` call, ViceHook also raises the `ped_dressed` [event](Events-sounds-and-settings-in-a-Cpp-plugin#events) in each frame that has some. Use it to put your outfit back on a ped the game dressed again. A ped `outfitApply` dressed isn't counted for 3 seconds after.

### One piece at a time

A piece has an item (the joaat of its id) and a category (the slot it's worn in, like hair or trousers).

| Export | |
|---|---|
| `pedWorn(ped, out, cap)` | Lists the pieces a ped wears and returns how many, or -1 when it can't tell. Script only. Since 0.28.1. |
| `pedWornRemove(ped, item)` | Takes one piece off. TRUE when it's gone within a second. FALSE when the ped doesn't wear it. Own script. Since 0.28.1. |
| `pedWornRemoveCategories(ped, categories, count)` | Takes off every piece in up to 64 categories, in the same way. Own script. Since 0.28.1. |
| `pedWornKeys(ped, out, cap)` | `pedWorn` with the 12-byte key of each piece. `hasKey` is 0 for a piece with no version for this body. Script only. Since 0.29.2. |
| `pedWornEquip(ped, key)` | Puts a piece on by that key. It waits up to 6 seconds for the piece to load, then up to 1 for it to show. TRUE at once when the ped wears it already. FALSE when it has no version for this body. Own script. Since 0.29.2. |

A key belongs to the kind of body it came from. Read it from a ped with the same body.

### Clothes and items of your own

These make an item the game doesn't have, from one it does. They are all since 0.29.2 and script only.

| Export | |
|---|---|
| `itemInfoAdd(newKey, cloneKey)` | Adds an item as a copy of another item's record. It only makes the item known. It has no picture, price or place in the wardrobe yet. |
| `itemInfoRemove(key)` | Takes out an item you added. |
| `itemInfoHas(key)` | Whether the game finds an item by that key. |
| `awardAdd(newKey, item, like)` | Adds an award that gives `item`. FALSE when the game has `newKey` already, or doesn't know `item` or `like`. `like` is a piece of the same kind that one of the game's awards gives. The new item goes in the same place in the wardrobe. |
| `awardRemove(key)` | Takes out an award you added. |
| `awardHas(key)` | Whether the game finds an award by that key. |
| `itemPriceAdd(item, like)` | Gives an item the same price as `like`. FALSE when it has a price already. |
| `itemPriceRemove(item)` | Takes out a price you added. |
| `itemPriceHas(item)` | Whether the game finds a price for an item. |
| `shopItemAdd(shop, item, category)` | Puts an item in a shop's list, under a category key. `shop` is the shop's joaat key: the gun counter is `0x15812A9B`. Since 0.19.0. |
| `shopItemRemove(shop, item, category)` | Takes an item out of a shop's list. Category 0 is any. Since 0.19.0. |
| `shopItems(shop, out, cap)` | Copies a shop's list as pairs of item and category. `cap` counts pairs. Returns how many, or -1 for no such shop. Since 0.19.0. |

`giveItem` does not work for an item you made. Give it with an award:

```cpp
const uint32_t kStockJacket = 0x12345678;    // put the key of a piece the game has here
const uint32_t kJacket = 0x5A1B0001;         // the joaat of your item's name
const uint32_t kJacketAward = 0x5A1B0002;    // the joaat of your award's name
const Ped me = PLAYER::PLAYER_PED_ID();
if (itemInfoAdd(kJacket, kStockJacket) && awardAdd(kJacketAward, kJacket, kStockJacket) && itemCount(me, kJacket) == 0)
    itemAwardGrant(kJacketAward);
```

- A made item does not survive a save and a load. The game drops an item it doesn't know. Make it and grant it again each time your plugin starts.
- Each change to one of these tables makes a new copy that stays in memory until the game closes. It's about 2.8 MB for the item table. A session allows 40 for each table, so add your items once, not every frame.
- Since 0.31.0, `itemInfoAdd`, `awardAdd` and `itemPriceAdd` give FALSE while the game still loads its items, and `ViceHook.log` says so. Try again a second later.
- If the game loads its items again later, what you added is gone. The `Has` calls tell you. Add it again.
- A plugin reload puts the game's own tables and shop lists back.

## Bodies and bones

| Export | |
|---|---|
| `pedBody(ped, out, cap)` | Lists the values that shape a ped's body, like fat and muscle, each with an id. Returns how many, or -1 when it can't tell. Script only. Since 0.28.1. |
| `pedBodySet(ped, id, value)` | Sets one, from -10 to 10. TRUE when it reads back. FALSE when the ped has no value with that id. The game puts back a value its animation drives. Script only. Since 0.28.1. |
| `pedBoneRotationSet(ped, boneTag, x, y, z)` | Turns a bone on top of the animation, in degrees about its own axes: X, then Y, then Z. Script only. Since 0.20.0. |
| `pedBoneRotationClear(ped, boneTag)` | Takes the turn off. Bone 0 is all of that ped's. Script only. Since 0.20.0. |
| `pedBoneTransformSet(ped, boneTag, tx, ty, tz, sx, sy, sz)` | Moves a bone by up to 1 m each way and scales it 0.1 to 4 times. Script only. Since 0.28.1. |
| `pedBoneTransformClear(ped, boneTag)` | Takes the move and scale off. It leaves the turn. Script only. Since 0.28.1. |

A bone stays changed every frame until you clear it or the plugins reload. The bones under it follow, so a turned elbow carries the hand. Up to 64 bones can be changed at once.

A bone tag is what `GET_PED_BONE_INDEX` takes: the ElfHash of the uppercase name, modulo `0xFE8F`, plus `0x170`. Some to start with:

| Bone | Tag |
|---|---|
| `SKEL_HEAD` | 21030 (`0x5226`) |
| `SKEL_R_FOREARM` | `0xD3AB` |
| `SKEL_PELVIS` | `0xDB88` |
| `SKEL_SPINE_ROOT` | `0x2D31` |

To lift a whole ped, set the same move on `SKEL_PELVIS` and `SKEL_SPINE_ROOT`. The pelvis carries the legs and the spine root the upper body. `SKEL_ROOT` (`0xF936`) is refused. The ped's own coordinates and collision don't move.

This makes your head twice as big:

```cpp
pedBoneTransformSet(PLAYER::PLAYER_PED_ID(), 21030, 0.0f, 0.0f, 0.0f, 2.0f, 2.0f, 2.0f);
```

To use another model for the player, see [Change the player's model](How-GTA-VI-scripts-differ-from-GTA-V#change-the-players-model).

To play one of the game's animation clips on the player, see [Play an animation clip from C++](https://github.com/0x000NULL/vicehook/blob/main/docs/research/animation-clips.md).

## Anim scenes

Since 0.30.0. An anim scene is one of the game's `.zas` files. It's a set of states with animations, and peds play their part in it. A gym machine is one.

| Export | |
|---|---|
| `animSceneMake(scene, origin)` | Makes a scene by the joaat of its name, like `scripted@activities@gym@squat`. `origin` is x, y, z and heading, or null for the file's own place. Returns an id, or 0 with the reason in the log. |
| `animSceneBind(id, entry, entity)` | Puts an entity in the scene before it starts. `entry` is the joaat of the part it plays. We haven't seen a ped play a scene this way, so use `animSceneEnter` for a ped. |
| `animSceneStart(id)` | Starts the scene. |
| `animSceneEnter(id, ped, entry)` | Has a ped walk into a scene that is playing. `entry` is the joaat of the part it plays, mostly `ped`. Wait until `animSceneState` has bit 2 first. |
| `animSceneState(id, &state)` | Bit 0 is loaded, bit 1 started, bit 2 playing. -1 for no such scene. `state` gets the hash of the current state and can be null. |
| `animSceneSet(id, var, kind, value)` | Sets one of the scene's variables, by hash. |
| `animSceneGet(id, var, kind, &value)` | Reads one. |
| `animSceneList(out, cap)` | The ids of all scenes that are held, and how many. |
| `animSceneRelease(id)` | Lets the scene go. |

They are all script only. The kinds are `VH_SCENE_BOOL`, `VH_SCENE_INT`, `VH_SCENE_FLOAT` and `VH_SCENE_HASH`. Up to 16 scenes can be held by all plugins together. Yours go when your plugin unloads.

## Camera and screen look

| Export | |
|---|---|
| `cameraViewMode()` | The on-foot view: 0 third person, 2 first person. -1 when it can't tell yet, so ask again a few frames later. -2 when this build isn't supported or another mod changed the camera. Script only. Since 0.29.2. |
| `cameraViewModeSet(mode)` | Holds view 0 or 2 until you give it back with -1 or the plugins reload. Script only. Since 0.29.2. |
| `timecycleSet(modifier, strength)` | Puts one of the game's screen looks on, by the joaat of its name, like `EquipmentNightVision`. Strength 1 is full. FALSE for no such look. Script only. Since 0.14.0. |
| `timecycleClear()` | Takes it off. A plugin reload doesn't, so call this when yours unloads. Script only. Since 0.14.0. |
| `timecycleVarGet(var, &value)` | Reads one number of the look, by the joaat of its name, like `postfx_exposure`. Script only. Since 0.18.0. |
| `timecycleVarSet(var, value)` | Holds that number every frame, over the weather. A plugin reload ends it. Script only. Since 0.18.0. |
| `timecycleVarClear(var)` | Gives it back. 0 gives them all back. Script only. Since 0.18.0. |

## Next

- [You don't need to write this yourself](You-don-t-need-to-write-this-yourself)
- [Vehicles in C++](Change-vehicles-in-Cpp)
- [Map markers, the HUD and the phone](Map-markers-HUD-messages-and-phone-apps-in-Cpp)
- [Catalogues of weapons, clothes and models](Game-files-catalogues-and-textures-in-Cpp)


## Declarations

From `main.h`. Each name opens its own page.

| Export | Since | Declaration |
|---|---|---|
| [`pedBoneRotationSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneRotationSet.html) | 0.20.0 | `BOOL pedBoneRotationSet(Ped ped, int boneTag, float x, float y, float z)` |
| [`pedBoneRotationClear`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneRotationClear.html) | 0.20.0 | `void pedBoneRotationClear(Ped ped, int boneTag)` |
| [`pedBoneTransformSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneTransformSet.html) | 0.28.1 | `BOOL pedBoneTransformSet(Ped ped, int boneTag, float tx, float ty, float tz, float sx, float sy, float sz)` |
| [`pedBoneTransformClear`](https://projects.ethanaldrich.net/vicehook/api/c/pedBoneTransformClear.html) | 0.28.1 | `void pedBoneTransformClear(Ped ped, int boneTag)` |
| [`cameraViewMode`](https://projects.ethanaldrich.net/vicehook/api/c/cameraViewMode.html) | 0.29.2 | `int cameraViewMode()` |
| [`cameraViewModeSet`](https://projects.ethanaldrich.net/vicehook/api/c/cameraViewModeSet.html) | 0.29.2 | `BOOL cameraViewModeSet(int mode)` |
| [`weaponStatGet`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatGet.html) | 0.29.2 | `BOOL weaponStatGet(uint32_t weapon, const char* stat, float* value)` |
| [`weaponStatSet`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatSet.html) | 0.29.2 | `BOOL weaponStatSet(uint32_t weapon, const char* stat, float value)` |
| [`weaponStatClear`](https://projects.ethanaldrich.net/vicehook/api/c/weaponStatClear.html) | 0.29.2 | `BOOL weaponStatClear(uint32_t weapon, const char* stat)` |
| [`pedAmmo`](https://projects.ethanaldrich.net/vicehook/api/c/pedAmmo.html) | 0.29.2 | `int pedAmmo(Ped ped, VhAmmo* out, int cap)` |
| [`pedAmmoSet`](https://projects.ethanaldrich.net/vicehook/api/c/pedAmmoSet.html) | 0.29.2 | `BOOL pedAmmoSet(Ped ped, uint32_t weapon, int rounds, int total)` |
| [`itemInfoAdd`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoAdd.html) | 0.29.2 | `BOOL itemInfoAdd(uint32_t newKey, uint32_t cloneKey)` |
| [`itemInfoRemove`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoRemove.html) | 0.29.2 | `BOOL itemInfoRemove(uint32_t key)` |
| [`itemInfoHas`](https://projects.ethanaldrich.net/vicehook/api/c/itemInfoHas.html) | 0.29.2 | `BOOL itemInfoHas(uint32_t key)` |
| [`awardAdd`](https://projects.ethanaldrich.net/vicehook/api/c/awardAdd.html) | 0.29.2 | `BOOL awardAdd(uint32_t newKey, uint32_t item, uint32_t like)` |
| [`awardRemove`](https://projects.ethanaldrich.net/vicehook/api/c/awardRemove.html) | 0.29.2 | `BOOL awardRemove(uint32_t key)` |
| [`awardHas`](https://projects.ethanaldrich.net/vicehook/api/c/awardHas.html) | 0.29.2 | `BOOL awardHas(uint32_t key)` |
| [`itemPriceAdd`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceAdd.html) | 0.29.2 | `BOOL itemPriceAdd(uint32_t item, uint32_t like)` |
| [`itemPriceRemove`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceRemove.html) | 0.29.2 | `BOOL itemPriceRemove(uint32_t item)` |
| [`itemPriceHas`](https://projects.ethanaldrich.net/vicehook/api/c/itemPriceHas.html) | 0.29.2 | `BOOL itemPriceHas(uint32_t item)` |
| [`spawnObject`](https://projects.ethanaldrich.net/vicehook/api/c/spawnObject.html) | 0.3.0 | `BOOL spawnObject(uint64_t modelKey, Vector3 pos, Object* out)` |
| [`spawnVehicle`](https://projects.ethanaldrich.net/vicehook/api/c/spawnVehicle.html) | 0.3.0 | `BOOL spawnVehicle(uint64_t modelKey, Vector3 pos, float heading, Vehicle* out)` |
| [`spawnPed`](https://projects.ethanaldrich.net/vicehook/api/c/spawnPed.html) | 0.3.0 | `BOOL spawnPed(uint64_t modelKey, Vector3 pos, float heading, Ped* out)` |
| [`giveWeapon`](https://projects.ethanaldrich.net/vicehook/api/c/giveWeapon.html) | 0.6.0 | `BOOL giveWeapon(Ped ped, uint32_t weaponKey)` |
| [`giveItem`](https://projects.ethanaldrich.net/vicehook/api/c/giveItem.html) | 0.14.0 | `BOOL giveItem(Ped ped, uint32_t itemKey, int count)` |
| [`itemCount`](https://projects.ethanaldrich.net/vicehook/api/c/itemCount.html) | 0.19.0 | `int itemCount(Ped ped, uint32_t itemKey)` |
| [`wardrobeItems`](https://projects.ethanaldrich.net/vicehook/api/c/wardrobeItems.html) | 0.29.2 | `int wardrobeItems(Ped ped, uint32_t* out, int cap)` |
| [`itemAwardGrant`](https://projects.ethanaldrich.net/vicehook/api/c/itemAwardGrant.html) | 0.19.0 | `uint32_t itemAwardGrant(uint32_t award)` |
| [`shopItemAdd`](https://projects.ethanaldrich.net/vicehook/api/c/shopItemAdd.html) | 0.19.0 | `BOOL shopItemAdd(uint32_t shop, uint32_t item, uint32_t category)` |
| [`shopItemRemove`](https://projects.ethanaldrich.net/vicehook/api/c/shopItemRemove.html) | 0.19.0 | `BOOL shopItemRemove(uint32_t shop, uint32_t item, uint32_t category)` |
| [`shopItems`](https://projects.ethanaldrich.net/vicehook/api/c/shopItems.html) | 0.19.0 | `int shopItems(uint32_t shop, uint32_t* out, int cap)` |
| [`wheelItemAdd`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemAdd.html) | 0.29.2 | `BOOL wheelItemAdd(uint32_t key)` |
| [`wheelItemRemove`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemRemove.html) | 0.29.2 | `BOOL wheelItemRemove(uint32_t key)` |
| [`wheelItemHas`](https://projects.ethanaldrich.net/vicehook/api/c/wheelItemHas.html) | 0.29.2 | `BOOL wheelItemHas(uint32_t key)` |
| [`worldGetAll`](https://projects.ethanaldrich.net/vicehook/api/c/worldGetAll.html) | 0.14.0 | `int worldGetAll(int kind, Entity* out, int cap)` |
| [`poolCapacity`](https://projects.ethanaldrich.net/vicehook/api/c/poolCapacity.html) | 0.21.0 | `BOOL poolCapacity(int kind, int* used, int* max)` |
| [`scriptSpawnCount`](https://projects.ethanaldrich.net/vicehook/api/c/scriptSpawnCount.html) | 0.22.0 | `BOOL scriptSpawnCount(int kind, int* count, int* limit)` |
| [`scriptSpawnCounts`](https://projects.ethanaldrich.net/vicehook/api/c/scriptSpawnCounts.html) | 0.22.0 | `int scriptSpawnCounts(VhScriptSpawns* out, int cap)` |
| [`spawnPedOutfit`](https://projects.ethanaldrich.net/vicehook/api/c/spawnPedOutfit.html) | 0.14.0 | `BOOL spawnPedOutfit(uint64_t modelKey, Vector3 pos, float heading, uint32_t outfit, Ped* out)` |
| [`animSceneMake`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneMake.html) | 0.30.0 | `int animSceneMake(uint32_t scene, const float* origin)` |
| [`animSceneRelease`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneRelease.html) | 0.30.0 | `BOOL animSceneRelease(int id)` |
| [`animSceneBind`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneBind.html) | 0.30.0 | `BOOL animSceneBind(int id, uint32_t entry, Entity entity)` |
| [`animSceneStart`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneStart.html) | 0.30.0 | `BOOL animSceneStart(int id)` |
| [`animSceneEnter`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneEnter.html) | 0.30.0 | `BOOL animSceneEnter(int id, Ped ped, uint32_t entry)` |
| [`animSceneState`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneState.html) | 0.30.0 | `int animSceneState(int id, uint32_t* state)` |
| [`animSceneSet`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneSet.html) | 0.30.0 | `BOOL animSceneSet(int id, uint32_t var, int kind, double value)` |
| [`animSceneGet`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneGet.html) | 0.30.0 | `BOOL animSceneGet(int id, uint32_t var, int kind, double* out)` |
| [`animSceneList`](https://projects.ethanaldrich.net/vicehook/api/c/animSceneList.html) | 0.30.0 | `int animSceneList(int* out, int cap)` |
| [`outfitSave`](https://projects.ethanaldrich.net/vicehook/api/c/outfitSave.html) | 0.14.0 | `uint32_t outfitSave(Ped ped)` |
| [`outfitApply`](https://projects.ethanaldrich.net/vicehook/api/c/outfitApply.html) | 0.14.0 | `BOOL outfitApply(Ped ped, uint32_t outfit)` |
| [`outfitRelease`](https://projects.ethanaldrich.net/vicehook/api/c/outfitRelease.html) | 0.14.0 | `void outfitRelease(uint32_t outfit)` |
| [`pedsDressed`](https://projects.ethanaldrich.net/vicehook/api/c/pedsDressed.html) | 0.23.0 | `int pedsDressed(Ped* out, int cap)` |
| [`pedWorn`](https://projects.ethanaldrich.net/vicehook/api/c/pedWorn.html) | 0.28.1 | `int pedWorn(Ped ped, VhWornPiece* out, int cap)` |
| [`pedWornRemove`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornRemove.html) | 0.28.1 | `BOOL pedWornRemove(Ped ped, uint32_t item)` |
| [`pedWornRemoveCategories`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornRemoveCategories.html) | 0.28.1 | `BOOL pedWornRemoveCategories(Ped ped, const uint32_t* categories, int count)` |
| [`pedWornKeys`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornKeys.html) | 0.29.2 | `int pedWornKeys(Ped ped, VhWornKey* out, int cap)` |
| [`pedWornEquip`](https://projects.ethanaldrich.net/vicehook/api/c/pedWornEquip.html) | 0.29.2 | `BOOL pedWornEquip(Ped ped, const uint8_t* key)` |
| [`pedBody`](https://projects.ethanaldrich.net/vicehook/api/c/pedBody.html) | 0.28.1 | `int pedBody(Ped ped, VhBodyControl* out, int cap)` |
| [`pedBodySet`](https://projects.ethanaldrich.net/vicehook/api/c/pedBodySet.html) | 0.28.1 | `BOOL pedBodySet(Ped ped, uint32_t id, float value)` |
| [`timecycleSet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleSet.html) | 0.14.0 | `BOOL timecycleSet(uint32_t modifier, float strength)` |
| [`timecycleClear`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleClear.html) | 0.14.0 | `void timecycleClear()` |
| [`timecycleVarGet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarGet.html) | 0.18.0 | `BOOL timecycleVarGet(uint32_t var, float* value)` |
| [`timecycleVarSet`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarSet.html) | 0.18.0 | `BOOL timecycleVarSet(uint32_t var, float value)` |
| [`timecycleVarClear`](https://projects.ethanaldrich.net/vicehook/api/c/timecycleVarClear.html) | 0.18.0 | `void timecycleVarClear(uint32_t var)` |
| [`moneyGet`](https://projects.ethanaldrich.net/vicehook/api/c/moneyGet.html) | 0.14.0 | `int64_t moneyGet(int which)` |
| [`moneyAdd`](https://projects.ethanaldrich.net/vicehook/api/c/moneyAdd.html) | 0.14.0 | `BOOL moneyAdd(int which, int64_t amount)` |
| [`entityOwnerSet`](https://projects.ethanaldrich.net/vicehook/api/c/entityOwnerSet.html) | 0.21.0 | `BOOL entityOwnerSet(Entity entity, const char* owner)` |
| [`entityOwnerGet`](https://projects.ethanaldrich.net/vicehook/api/c/entityOwnerGet.html) | 0.21.0 | `int entityOwnerGet(Entity entity, char* out, int cap)` |
| [`entitiesOwnedBy`](https://projects.ethanaldrich.net/vicehook/api/c/entitiesOwnedBy.html) | 0.21.0 | `int entitiesOwnedBy(const char* owner, Entity* out, int cap)` |
