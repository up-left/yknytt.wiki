TODOs, issues and their priority. Tasks with priority > 5 must be resolved in first beta version.

**priority (comment) TODO**
* ~~7 (should be done)        // TODO: return true for polygons which are almost convex, or their recesses are too small~~
* ~~6 (may be get rid of fade in/fade out cutscene enter, leave only one step)        // TODO: how not to blink?~~
* ~~7 (return)		// TODO: if enter an area just after respawn, objects may stay at old positions, not at starting positions~~
* 5 (return then reproduced)		// TODO: if respawn executes during save, Juni may save position, but not area coordinates (check again, hard to reproduce)
* ~~6 (do it just in case, for closed filesystem troubleshooting)        // TODO: also remove .part files which might left after an unfinished download~~
* 3 (meh)           // TODO: duplicate code with JuniValues
* 4 (too hard and rare, but can break a level)                // TODO: delete by collision shape
* **7 (ask egomassive)        // TODO: what's the purpose of this object? Why don't just set ambient track to 0?**
* 5 (server statistics isn't so important)                // TODO: it fires RateHTTPRequest which will stop if shift has a cutscene. Power update will not be sent to the server!
* 5 (not essential)       // TODO: original game doesn't overlap object area when showing sign
* 4 (return for multiplayer) // TODO: can stop work if different Junis enter different shifts
* ~~4 (not so necessary, since exit signals are sent)        // TODO: send signal to server if no cutscene is shown?~~
* 5 (when have time to polish)        // TODO: rock particles
* 3 (meh)    // TODO: refactor: make this class abstract, move implementation to derived SymbolPassword
* 5 (when have time to polish)        // TODO: not very accurate (no reappear, different speed, etc). Rewrite if required.
* 5 (works fine, but behaviour can be slightly different in hard levels) // TODO: replace this magic formula with more correct and fps-independent behaviour
* 4 (background load may be useful, but it's much of work)    // TODO: load textures in _Initialize and loadArea in a background thread, because loading may take a long time
* ~~5 (bank 7 object coloring is rare)                // TODO: make all images from bank 7 white (modulate can't be applied to black color)~~
* ~~8 (investigate how to write workaround. test on frozen mountain 2)            // TODO: some custom objects are loaded as black squares on Android. Check if it's true on every Android or not~~
* ~~4 (when have time to polish)    // TODO: original CeilingDropCrawler has different timer behavior, which shoots immediately after entering the radar area~~
* ~~5 (when have time to polish)        // TODO: play "Fire Hit" in FireBullet, not "Fire Hit Lite": for MultiShots and DropCrawlers~~
* 3 (when have time to polish)       // TODO: different FPS in the original game
* 3 (don't remember why speed should be changed)    // TODO: change speed in CloseEvent
* 5 (when have time to polish)        // TODO: more accurate value for deceleration. Make speed *= 1.2, deceleration /= 1.2 , like in DS remake?
* 5 (when have time to polish)        // TODO: push out like in KS+, to not get stuck
* **6 (tweak bullet physics)    // TODO: more accurate value when gravity != 0!**
* **6 (tweak bullet physics)        // TODO: more accurate values**
* ~~5 (when have time to polish)            // TODO: turn off collisions for Juni's soul if a bullet should go through her (like in original game)~~
* ~~4 (not a bottleneck)        // TODO: O(n^2) check, maybe replace with ObjectSelector Register/Unregister/GetSize?~~
* ~~6 (not sure if optimize button is essential or not)        // TODO: waiting animation~~
* 4 (can be optimized, but I don't know will level list be multithreaded or not) // TODO: process all found entries at once?
* 4 (same) // TODO: with multithreading local level can be added later than remote, and it won't be shown as downloaded
* 5 (when have time to polish) // TODO: increment count only on first download (use RateAdded event)
* ~~7 (map behavior is odd now)       // TODO: wrong positioning sometimes~~
* ~~7 (same)       // TODO: scale with current center of the map, not current area of the game~~
* 7 (don't know how to rearrange buttons. if player has a map, he can't walk slowly)    // TODO: temporary solution. Maybe take some space from "down" button?

**issues**
* ~~7 (why not) Implement async area loading~~
* ~~7 (should be done) Device ID for joystick + Control presets~~
* ~~6 () Hide settings per-platform~~
* ~~7 (looks raw now) Touchscreen controls icons~~
* ~~7 (rain is too heavy for old androids. may be just optimize it) "Low" graphics setting~~
* ~~7 (investigate what hitbox is suitable) Use a different collision shape for Juni's hitbox~~
* ~~7 (decide where optimization must be placed) Make "Optimize" button for a level~~
* ~~10 (contact Godot developers to fix this issue, can't release Windows version without it) Game skips pressed keys~~
* ~~10 (see a lot of examples in wiki) Tweak Juni movement~~
* ~~10 (slopes handling is just bad) Slopes are utterly broken once again~~

**not in issues**
* ~~9 make main menu buttons bigger, too small for phones~~
* ~~8 UI improvements for RatePanel~~
* **8 Credits screen**
* ~~10 complete all object banks~~
* ~~8 I'm very sceptical about relying on physics/common/physics_fps when decididing to jump or to fall~~
* ~~6 Avoid hiding text area when keyboard is shown on phones~~
* ~~6 Keyboard accessable screens~~
* ~~7 Holding umbrella key should be like holding jump key~~
* ~~6 SceneParticles: disappear slowly, set max distance, collide with water~~
* ~~7 optimize -> back -> enter again~~
* ~~7 cutscene crash in teenkidgslsgssg~~
* ~~6 disable smooth scaling when touch panel is on~~

**wiki**
* **7 some creatures can get stuck**
* ~~10 tweak Juni's hitbox to pass all thin corridors~~
* ~~7 some levels cannot be loaded~~
* **6 Automation doesn't work correctly, but it's very hard to tweak**
* ~~7 tweak tileset generation, and test it (solid tiles test.knytt.bin). get rid of new teleport bugs.~~
