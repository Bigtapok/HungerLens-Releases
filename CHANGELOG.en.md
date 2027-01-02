## Stable 1.74.0

- Open Item Stash → Weapon Storage. Lens automatically counts weapons on the left. Scroll longer lists with pauses. Hover over “?” to confirm a name.
- In a raid, In stash shows the number of copies of that weapon. Loaded rounds and weapons you carry are excluded.
- Weapon Storage and General Storage have separate progress and scan times for each character.

## Stable 1.73.1

- Stash scanning includes temporary slots for trader rewards even when occupancy exceeds the regular limit.
- Items with the eye icon and non-stackable keys count as skipped slots and no longer block completion. Hover over any other item marked “?” until its name appears.
- Lens checks the details on similar bottles and retries incomplete capacity readings.

## Stable 1.73.0

- Open Item Stash → General Storage and scroll the left pane with short pauses. The counter shows how many occupied slots Lens has recognized.
- Hover over an item or use the price hotkey to see In stash for this character on this PC. ≥ means at least. Scan again after sorting or moving items.
- Links in Lens now open lensfor.games.

## Stable 1.72.0

- Open Raid history in your GameLens account to see your best raid, total losses, average entry gear value and net per hour. Filters apply to all metrics.
- Compare maps and characters, choose a friend or enter a player ID. Comparisons load all available pages and respect each player's sharing settings.
- Fixed the sync queue. If the server rejects one character’s result, Lens can still upload eligible raids from other characters.

## Stable 1.71.2

- Fixed weapons being counted in both the backpack and weapon row after scrolling. Each occupied weapon slot counts once. Two identical weapons in separate slots count separately.
- Older raid cards exclude weapons assigned to invalid backpack slots from the estimate. Recorded prices are preserved. If the slot cannot be recovered, the result stays approximate.
- A “?” on a single item means it was seen earlier and needs verification. Open Inventory after extraction before unloading to verify the result.

## Stable 1.71.1

- In Settings, select “Sync raids with GameLens” and click Save. Past and new raids from this PC will sync to your account. Older records without cards are uploaded as summaries when available. GameLens sharing settings apply.
- Updating keeps your previous choice. Open By day → Raids on all PCs to see your history and upload status.
- If the server rejects a raid card, Lens sends the others and retries that card later.

## Stable 1.71.0

Older raids and version selection

- For automatic color, open storage or a shop in town and close the menu. Hunger Lens checks the full name and color three times.
- Team HUD confirms knockouts across multiple frames. An expired heart changes to “No signal”.
- The post-raid reminder closes when you open Inventory. The result remains provisional until all items are visible.
- While scrolling, Hunger Lens skips repeated frames and looks for incoming rows sooner. Loot labels follow the observed speed of items.

- Press Alt+F11 to search all published GitHub releases by version and filter by Stable or Test.
- Save a verified ZIP or confirm installation of another version. Back up your profile before downgrading. Update still offers the latest builds.

- Open By day, choose a date and select an older raid. Its summary shows the character, finish time, outcome and any recorded profit or loss.
- Raids without a recorded result do not affect average earnings. The ≈ symbol still marks an estimate.
- To transfer summaries, open Raids on all PCs, enable sync and select Add older raids. GameLens uses your existing sharing settings. Raid counts stay the same.

## Stable 1.70.2

Quest bars for similar items

- Hunger Lens also checks the center of the icon. Spoiled Rum gets a blue daily quest bar and Thin Mead gets a red story quest bar.
- At a merchant, the selected slot is checked even if a tooltip covers its left edge. If several items still match, only their shared quest colors appear. Hover and wait for the English name to identify the item.
- A bar can appear without a price. The bar alone does not affect inventory value or raid earnings.

## Stable 1.70.1

Scrolling fix

- Fixed a “Bitmap region is already locked” error when scrolling while looting, in the stash or at a merchant.
- If a frame is locked, Hunger Lens skips it and tries again on the next scan. No settings changes are needed.

## Stable 1.70.0

Raid history and earnings

- Loot and Inventory update coins and items separately. After extraction, open Inventory before unloading. Automatically deposited coins use the last wallet seen during the raid.
- In By day, choose a date and select View. Compare gear and value at entry and exit. On death, review the last observed items and losses from starting gear.
- In Raids on all PCs, enable optional card sync with GameLens. No screenshots are uploaded. Filter raids, compare earnings, share with friends or revoke a link to a single raid in My account.
- Cards are private by default. Review the updated agreement at launch. Card sync requires a separate choice.

## Stable 1.69.4

Scrolling and bug reports

- In the stash and shops, Lens uses wheel direction and speed to keep prices and favorite frames aligned with items. It retries capture if a frame becomes unavailable.
- Labels can still lag or jump during fast scrolling. After stopping, wait for the label to line up with its item.
- Click Bug in the main window or the tray menu to mark the time, save a ZIP locally or send a report. Close and Esc dismiss the window.

## Test 1.69.4-test.4

Stash and shop scrolling

- During a fast scroll, Lens keeps price labels and favorite frames in motion across repeated images and matching changes of reference.
- At 2560×1440 the left stash pane can start moving labels earlier when the scrollbar shows room in that direction.
- Try five quick notches, a reversal and a stop at the edge. If a frame trails its item or jumps, mark the time in Bug.

## Test 1.69.4-test.3

Scrolling prices and favorites

- In shops and the stash, Lens now uses wheel direction and timing to move price labels and favorite frames between captures once item movement is visible.
- Each new image anchors the labels. Prediction stays off for standalone Inventory, scrollbar drags and stationary panes.
- If prices jump or keep moving after a stop, choose Bug → Mark time and mention the affected pane.

## Test 1.69.4-test.2

Bug reports

- Click Bug next to Account or choose Bug · Report an issue from the tray menu. Alt+F12 no longer opens diagnostics.
- Click Bug again to return to your draft. Close and Esc dismiss the window. Only Send report uploads the log.
- Scroll measurements continue with the same price and favorite rendering.

## Test 1.69.4-test.1

Scroll diagnostics: signed wheel deltas, timestamps, image-based pane displacement and fixed Inventory control observations. Price and favorite rendering are unchanged. Save or send your report via Alt+F12; no stable release.

## Stable 1.69.3

Scrolling your inventory in shops and stashes

While scrolling, Hunger Lens reads only part of the image when a few columns are enough to track your items. After repeated delays, it briefly tries the other capture method. New rows are recognized from a full image.

If prices or favorite corners lag behind items, click Bug and mark the moment. The log now shows how long it took to wait for a frame, read it from the GPU and draw the labels.

## Stable 1.69.2

Recovering labels while scrolling

In stashes, shops and loot windows, Hunger Lens selects the graphics adapter driving the game display. If a frame cannot be read, it temporarily uses a fallback and retries without requiring you to reopen the menu.

If prices or favorite corners lag behind items, click Bug and mark the moment. The log now records why capture switched and when the fast method resumed.

## Stable 1.69.1

Scrolling prices and rank IV sell rates

Scroll a loot window, stash or shop with the wheel or drag its scrollbar. Prices, favorite corners and quest markers follow their items. If an item gets obscured, its label returns once recognized. After a large jump, allow a moment for new rows to load.

Each pane moves independently. Using the wheel over the fixed Inventory grid keeps prices visible. Allow the total to refresh after moving or splitting a stack.

Fixed missed rank IV readings at Louis and other merchants. If F5 still shows a dash, reopen the shop with three different items to sell. Hunger Lens checks the rate across two frames and converts it to rank I.

## Stable 1.69.0

New markers on all three maps

Open World in F6 to choose exits, player spawns, traps, noise triggers or possible enemy spawns. New groups start off. These markers are static and do not show live player positions.

Added 49 lootable corpses, 30 loose key locations and 67 quest markers. Nearby gathering nodes now have separate coordinates. Under All loot, enable Old Cartridge Case in Ammunition and Physician’s Cabinet in Medical supplies. Scroll chances have been updated. Existing character filters and screenshot galleries are preserved.

## Stable 1.68.3

The merchant list stays hidden throughout a raid

The F5 list could appear mid-raid when a bright sky washed out the compass. Hunger Lens now hides the list as soon as it detects a raid. If you leave F5 on, the list returns in town. If Hunger Lens missed the results screen, open your stash or a merchant’s shop in town, then close the menu.

## Stable 1.68.2

Quest item colors

The bar on the left of an item slot is red for story quests, blue for daily, purple for weekly and orange for monthly. If several groups need the same item, the bar splits into equal sections in that order from top to bottom. Quests in one group share a section.

The price card marks each quest with its color. Turn groups on or off in F6 → Quests → Item highlights. Completing a story quest keeps the other colors visible.

## Stable 1.68.1

Coin icons in raid results

The Net column and summary in By day now show a coin next to each amount. Look for a diamond on gold, two strokes on silver and a ring on copper. Carried, Loadout, Entry, Raid and result notifications use the same coins.

A plus sign means profit and a minus sign means loss. Empty denominations are omitted. If you break even, you see 0 with a copper coin. An ≈ marks an estimate. A dash means there is not enough data. Saved raids use the new format automatically.

## Stable 1.68.0

Raid earnings and losses

After extraction, Hunger Lens subtracts your starting value from the items and coins you brought back. On death, only missing starting items and coins count as losses. Loot found on the map cannot increase your loss.

Open Inventory before you leave and again as soon as you return to town. Wait for the reading before unloading. Select a date in By day to see each raid's net result in copper. An ≈ marks an estimate. Amounts stay on this PC.

## Stable 1.67.0

Starting loadout value

In town, open Inventory, Item Stash or the Inventory tab at a merchant. The Loadout total follows your gear changes. It excludes storage and merchant stock. An ≈ marks an estimate. Open full Inventory with tooltips out of the way for a better reading.

When the compass and both skills appear on the map, Hunger Lens locks in your starting value. Check Entry in Inventory. A complete reading starts the Raid counter automatically. If Hunger Lens missed your preparations, you can still select Start manually.

## Stable 1.66.1

Automatic color from your account name

Auto color is on by default in Room. Hunger Lens uses your account name, which must match your name in HUNGER. You only need to enter your name once in Account.

Hunger Lens picks up name and color changes in town and keeps your color during the raid. If you have no account name, select a color manually. Manual selection turns auto color off. Team HUD sharing remains a separate choice.

## Stable 1.66.0

Automatic flag and Team HUD color

Join a room, enter your in-game name and enable Auto color by name. When Hunger Lens reads your name with the same color twice in the team roster, it updates your flag, compass bar and future pings. Color tracking and hero detection run only in town. Your color and profile stay in place during the raid. Team HUD uses the same color when you enable sharing.

The name used for recognition stays on this PC. If the color is taken, Hunger Lens releases the previous one and waits. Selecting any color button turns automatic matching off. White pauses HUD sharing.

## Stable 1.65.0

Item highlights for future quests

A turquoise bar on the left of a slot marks items you can collect ahead of time. The price card lists the quests and quantities. The list covers 88 items for 46 quests and excludes unique items tied to specific steps.

In F6 → Quests, choose Story, Daily, Weekly and Monthly for each character. All four are on by default. Marking a story quest Completed removes its requirement. Repeatable quests stay highlighted for future cycles.

## Stable 1.64.5

Merchant list in town

Moved the F5 list to the upper left. Branches and other sharp edges against the sky are less likely to trigger compass detection. The list still hides in menus and during raids.

When prices are missing as a shop opens, Hunger Lens checks the next frames right away. It can confirm the rate while individual item labels are still appearing. Sharing a rate requires two matching readings and sell prices for at least three different items.

## Stable 1.64.4

Sell rates after a quick shop visit

Fixed missing F5 rates when leaving a shop quickly. Hunger Lens keeps the second reading while it processes the first. Once both frames are captured, the checks can finish after you leave.

Sharing a rate still requires two matching readings. If you see a dash, open the shop for a couple of seconds with at least three different items to sell.

## Stable 1.64.3

Filthy François in the merchant list

Fixed a missing F5 entry for Filthy François. Hunger Lens could show your personal sell rate in the shop but leave a dash in the list if it misread the letter Ç.

After updating, reopen the shop and leave it visible for a couple of seconds. Hunger Lens checks the name, rank, prices and timer across two frames. If the first timer reading fails, it tries again at a different scale.

## Stable 1.64.2

Four colors for merchant sell rates

The F5 list now colors each percentage by its rank I sell rate. Rates from −20% to 0% appear in red, +1% to +10% in yellow, +11% to +15% in white and +16% to +20% in green.

The highest known rates still appear first. Even a single known rate uses its own color range. A dash means there is no current report.

## Stable 1.64.1

The merchant list returns in town

Press F5 in town to turn on the merchant list. It hides when you open a shop, your stash or another menu that hides the skill icons. Close the menu to see the list again.

When Hunger Lens detects the raid compass, it hides the list. Give it a few seconds to return when you get back to town. You do not need to press F5 again. The list also works during skill cooldowns and with skill timers turned off.

## Stable 1.64.0

Merchant sell rates on F5

Press F5 in game to show all 19 merchants on the left. Press it again to hide the list. It hides temporarily when you open a shop, your inventory or the map. You can change the key under Settings → Merchant list.

Hunger Lens converts sell rates to reputation rank I for comparison. Gold marks the best known rate. Your own rank still affects the price in the shop. The timer shows how long the rate lasts. A dash means there is no current report. Open a shop long enough for Hunger Lens to read several sell prices to share the rate and its expiry with other players.

## Stable 1.63.3

Fewer background screen captures

Hunger Lens pauses automatic map discovery while you loot, check your inventory, use the stash or trade. During gameplay it checks a narrow strip first and only takes a full screenshot for automatic discovery when it detects signs of a map.

On 16:10 screens, Hunger Lens checks less often whether the loot window has closed. F6, F7 and Shift+F7 work as before.

## Stable 1.63.2

Inventory prices and carried value on 16:10

On 16:10 screens, Hunger Lens now shows stack prices and marks favorites in the standalone Inventory window. The Carried total below your wallet includes recognized items in your bag, equipment, weapons, toolbelt items and coins.

The ≥ symbol means some values are still unknown. If you see an eye above an item, hover over it so Hunger Lens can read its name.

## Stable 1.63.1

Item Stash prices and favorites on 16:10

Hunger Lens now shows stack values and favorite corners in both panes of Item Stash on 16:10. Prices update when the quantity changes. After scrolling stops, labels return to the visible slots.

The window aspect ratio is detected automatically. The standalone Inventory screen still requires 16:9.

## Stable 1.63.0

HUD on 16:10 screens

Hunger Lens detects the game window’s aspect ratio automatically. On 16:10, the marker direction follows the compass, cooldowns stay on the skill icons and the countdown to the final exit appears in the upper right.

Profile auto-select checks both skills. The red artwork on Gabriel’s ready skill no longer interferes with detection. Team HUD reads health and armor from the bars at the bottom.

The exact position of the in-game clock on 16:10 still needs a raid check. Inventory and stash prices still require 16:9.

## Stable 1.62.0

Hero profiles

Open F6, select the profile name and choose Hero and name. Pick a hero, save and select Enable auto-select by hero. Your existing profiles, favorites and raid history stay intact.

Hunger Lens checks both ready skills every five seconds. Two matches select a linked profile or create a new one. Switching manually turns auto-select off.

Favorites, filters, quests, personal flags and routes switch together. Once Hunger Lens detects a raid in progress, it keeps that profile for the result.

## Stable 1.61.0

Personal map routes

On the open map, point at a location and press Shift+F7. A dotted line leads from your character to the nearest red triangle, then to the nearest unvisited waypoint. The numbers show the order of stops.

Left-click a triangle to skip or restore a stop. Skipped waypoints stay on the map in gray. Press Shift+F7 over a waypoint to delete it. You can change the shortcut in Settings.

Only you can see your routes. Each map keeps its own route until you exit Hunger Lens. The lines show straight directions without accounting for roads or obstacles. F7 flags and the compass work independently.

## Stable 1.60.0

Item uses and crafting recipes

Right-click an item and choose View uses, or find it in F6 and select View uses in its row. See what you can make with it and how much you need per craft.

Select a result to see all its ingredients. Follow materials through the crafting chain and press Esc to go back one step. The built-in catalog includes 159 regular recipes and 103 cosmetic designs.

## Stable 1.59.1

Account next to the language menu

Select the person icon to the left of the globe to open your account. Select it again to return to the previous tab. Your room code stays in the input field.

## Stable 1.59.0

Rooms, profiles and raid history

Join with a room code like K7MP-4XTD-9RWH. Hunger Lens tries Realtime first when creating a room and switches to Cloudflare after a 10-second wait. If the code service is unavailable, copy the longer backup code in full.

Select By day and click a date to see local finish times and outcomes. Older raids with no recorded time stay in the summary.

Find recovery options and character backups in Account → Access and data. Raid sync remains automatic.

## Stable 1.58.0

Guest profiles and IDs

After you accept the updated agreement, Hunger Lens assigns a guest ID and saves new raids. Sync retries automatically after connection issues.

In Account, enter a name and select Set up profile to keep your ID and raids. Save your private key or link Steam or Discord. Signing in to an existing account offers a separate transfer with confirmation.

Anyone can find combined totals by name or ID on GameLens once you set up your profile. Only you can see your UTC finish times.

## Stable 1.57.0

User agreement and first launch

The agreement opens in English. Choose Русский to read it in Russian. Accept to use Hunger Lens. Declining or closing the window exits the app. Your Windows profile remembers the accepted revision. Read it again in Settings.

After acceptance, Hunger Lens automatically reports launches, including guest launches. Signed-in raid sync resumes for all characters, even if it was previously disabled. Combined totals are public by nickname. Only you can see your UTC finish times.

## Stable 1.56.0

Map markers, player profiles and raid times

Nearby items separate sooner as you zoom in. Lines point to the original locations. The extraction timer adds 8 minutes after the first 20 minutes.

New raids sync automatically when signed in. Click the status below the counter to manage sync or add past raids before the first upload. Anyone can look up combined totals by nickname on GameLens. Select Stats in the friends list. Only the owner sees characters, dates and UTC finish times for new raids.

## Stable 1.55.0

Poison in the team HUD

A poisoned teammate’s health bar, cross and HP number turn green. The bar returns to red after an antidote or when the effect wears off. Hunger Lens follows the in-game indicators. Update everyone in the room to 1.55.0 to see each other’s poison status.

T stands for tactical and U for ultimate. The HUD hides sooner when you open the inventory, open the map or switch windows.

## Stable 1.54.1

Steadier team HUD

The background under teammates’ names is now 50% transparent. Numbers, bars and icons stay bright. Brief gaps in recognition no longer hide the panel.

If a teammate’s data is more than 8.5 seconds old, an amber pause icon appears beside their last known values. Skill timers keep counting down. The icon clears when fresh data arrives.

## Stable 1.54.0

Team HUD · test

See health, armor and two skill timers under teammates’ names on the left. A red heart means downed. A green heart shows revive progress as a percentage. If the revive stops, the heart turns red again.

Everyone needs Hunger Lens 1.54.0. Join the same room, match your flag to your in-game name color and check Team HUD. Sharing is off by default. A white flag pauses it. Hunger Lens sends encrypted values. Screen captures stay on your PC.

## Stable 1.53.1

Item pings in Inventory and Item Stash

Prices and favorite markers stay visible during a ping. You can hover over another stack or right-click an item again right away. Up to three notifications appear side by side at the top of the game.

## Stable 1.53.0

Five extra minutes before the second extraction

After the initial 20 minutes, Hunger Lens counts down from +05:00. The estimate disappears when the game clock appears, the raid ends or 25 minutes have passed since the first announcement.

Item pings

An item icon and name appear in the upper left for five seconds. You see your own ping immediately. When alone in a room or playing without one, right-click an item and choose Ping for myself.

Raids by day

Select By day in the main window or under HUNGER raids in GameLens. See raids, extractions and failures for the selected character by local PC date. Older results stay in your totals without dates. When sync is enabled, new results include their date.

## Stable 1.52.0

Raids by character

Choose your profile in F6 before a raid. The main window shows the character’s name, raids, extractions and failures. Each profile starts at zero. Renaming a character preserves its results. Previous combined totals stay separate.

To see results in GameLens, enable sync for that character under Account → HUNGER raids. Sync sends the character’s name and counts to your account. It starts off for each profile. Select a character from the list in your account.

Merchant sell rate

If one item type has an unusual offer, Hunger Lens can estimate the sell rate from the others. At least four other item types must agree on a single rate. If several rates fit, you still see a range. Hover over an item to check its individual offer.

## Stable 1.51.0

Rooms via Supabase Realtime

To try Supabase Realtime, update every player to Hunger Lens 1.51.0 or later. In Room, keep Supabase Realtime · trial checked, select Create internet room and share the code privately or invite a friend. Joining by code works without a Hunger Lens account. The room closes when the host leaves.

To return to Cloudflare, leave the room, uncheck the box and create a new room. Hunger Lens remembers your choice. When joining, the invitation determines how to connect.

For the first 48 hours of the trial we count requests, response codes, response sizes and notifications. These totals exclude nicknames, room codes and ping contents. Players’ devices encrypt flag coordinates, nicknames and item IDs.

## Stable 1.50.1

Starting an internet room

If the Cloudflare address is missing from DNS, Hunger Lens waits up to six minutes and shows the current status. Leave it running or select Cancel. The invitation appears once the connection is verified.

## Stable 1.50.0

Ping items to teammates

In a room, right-click an item, check its name in the HUNGER LENS panel and choose Ping teammates. For five seconds, teammates with ping support will see the item and your nickname in your flag color in the upper-right corner of the game. Guests without an account appear by player number. Your F7 flags stay in place.

Update Hunger Lens to 1.50.0 or later and create a new room. If you run a separate server, update it to a version with ping support too.

## Stable 1.49.2

Keep the menu open on hover

Move the pointer onto the HUNGER LENS panel. You can choose a category, edit favorites or hide a subscription mark even if the game closes its own menu. When you move the pointer off the panel, it closes if the game menu is gone.

Before saving, Hunger Lens checks that the original slot still holds the same item. Press Esc or click outside the panel to close it.

## Stable 1.49.1

Favorites menu in Item Stash

Hunger Lens remembers a right-click while the stash opens. It recognizes more highlighted slots and keeps the panel open through brief border changes as you move the pointer. The item is checked again before saving. For icons shared by several items, wait for the game's name tooltip and right-click again.

Subscribed items now show the list name and color. Choose Hide for me or Restore mark to change the highlight for this item on your current character. Your personal category and the owner's list stay intact.

## Stable 1.49.0

Right-click favorites

Right-click an item in Inventory or Item Stash. Look for HUNGER LENS next to the game menu. Check the item name and select Add to favorites. If you have more than one personal category, choose one.

You can change the personal category or remove the item from favorites. Your subscriptions stay intact. Use F6 to create categories and pick colors. If Hunger Lens cannot identify the item, wait for the name tooltip and right-click again or use F6.

## Stable 1.48.1

Scarlet Return price

Hunger Lens now recognizes Scarlet Return even though its slot has no quantity label. Its value of 1 gold, 16 silver and 83 copper appears above the item and counts toward the Carried total.

## Stable 1.48.0

Raids in your GameLens account

Sign in to Hunger Lens and open Account → HUNGER raids → Enable sync. Your account shows raids, successful extractions, failures and the extraction rate across your connected PCs.

The first time you enable sync, you can include previous results on this PC, including guest raids. Leave this option unchecked to sync only new raids while sync is on. Hunger Lens saves results offline and retries automatically.

## Stable 1.47.0

Sign in with GameLens

Open Account → Sign in. Create an account on the website or sign in to your existing one. Check the name and ID, then confirm this PC. Hunger Lens receives a one-time code. Local characters stay on your PC. Guest mode and the previous sign-in options remain available.

Optional launch statistics are off by default. Enable them in Account to share launch days, version, language and sign-in status. This excludes game data and screenshots.

## Stable 1.46.0

Raid results and extraction timer

The main window shows total raids, successful extractions and failures. Keep the game in focus until the result appears. Hunger Lens counts each result once, even if you stay on the XP screen. Totals are saved on this PC and shared across characters.

Hunger Lens clears its countdown as soon as it detects success or failure, even before the second airship arrives. The first airship announcement starts a fresh countdown in the next raid.

## Stable 1.45.1

Language menu in the main window

Click the globe in the top right corner of any tab. The menu lists Русский and English. A check mark shows the current language. Select it again or dismiss the menu to keep it. Save your edits and leave your room before switching languages. Hunger Lens restarts once you confirm.

## Stable 1.45.0

English and Russian

Select Русский next to Update to switch to Russian. Select English to switch back. Save your edits and leave any room first. After confirmation, Hunger Lens restarts and remembers your choice on this PC.

The installer, main window, F6 menus, quest steps, tooltips, notifications, diagnostics and patch notes are available in both languages. Character names, categories and progress stay intact. Screen recognition still requires HUNGER’s English interface.

## Stable 1.44.1

Right-click a player in Friends to invite them to a room, send a category, remove them or block them. Check the name and ID at the top. Shift+F10 opens the menu for the selected friend. Removal and blocking require confirmation. Reply to room invitations below the list.

## Stable 1.44.0

Open Account → Cloud backup to save all character profiles manually. Backups include map filters, quest progress, favorites, subscriptions and colors. Each account stores one backup, replaced only on confirmation.

On a second PC, sign in and choose Restore. Select the characters to add. Existing profiles stay intact. Identical profiles are skipped and duplicate names get a suffix. Your current character stays selected. Keep private keys and category ownership keys separately.

## Stable 1.43.0

Choose a friend and select Send category. Review the items before sending. Updating an existing list publishes changes to all subscribers under the same code.

Recipients can preview the list in Friends → Categories, subscribe in their current profile or dismiss the offer within seven days. The owner manages items. Each subscriber controls color and visibility in F6. Changes appear in the subscription history for this session.

## Stable 1.42.0

Open Friends and choose Invite to room. If you have no room yet, Hunger Lens can create one. Accept or decline the invitation over the game or choose Later and respond from Friends within ten minutes. Invitations do not reserve a slot.

## Stable 1.41.0

Use My ID in Friends to share your number. Enter a player’s ID or name and number to send a request. Accept, decline, cancel, remove or block from the list.

Invisible is the default. Choose Online, Looking for group, In a match or Busy to share your status. Last seen is optional. Only friends can see it.

## Stable 1.40.1

Confirm Discord or Steam sign-in in a browser on the same PC. Hunger Lens receives confirmation and returns from the tray. If the browser blocks the return, use manual code entry.

## Stable 1.40.0

Choose a display name in Account to get a permanent ID across characters. Changing your name keeps your number. Guest mode remains available.

Save the private recovery key or link Discord or Steam before signing out. Never share your key. Signing out leaves local profiles on the PC.

## Stable 1.39.0

After you use a skill, a timer on its icon shows the estimated cooldown. The left timer counts down from 2:30 and the right from 10:00, regardless of key bindings. Toggle Skill timers in Settings.

## Stable 1.38.0

Open Favorites in F6 and select a personal category. Choose Share → Publish → Copy code. Anyone with the code can preview the list and subscribe via Add by code.

The owner can publish changes under the same code. Subscribers choose a color and visibility for each profile. Items can show multiple colored corners and category names under the price. Keep the owner backup key private.

## Stable 1.37.0

Map filters, quest progress and favorites now belong to character profiles. Your existing settings become the first profile. Open Profiles in F6 to switch, create, rename, copy or delete. You can copy a profile with or without quest progress.

## Stable 1.36.0

Faster room creation in Settings prepares a Cloudflare tunnel at startup. Hosts can invite friends sooner. The option starts off in the public build.

## Stable 1.35.0

The Bullion Box on the northern cliff of Jacques Bridge remains visible with underground containers hidden. Select F6 → All loot → Valuables → Bullion Box. Updated container locations on all three maps.

## Stable 1.34.0

Hover over a shop item. The Buy / ea. row shows how its price compares with the usual price for your reputation rank. A colored dot and percentage indicate the difference. Selling prices are unchanged.

## Stable 1.33.1

Fixed missing stack prices and favorite corners at merchants when the grid shifts by a pixel. Checked at Henriette’s shop at 2560×1440. Hover to identify keys with matching icons.

## Stable 1.33.0

Press Alt+F12 and choose Send report. Add an optional comment and copy the report ID after delivery. If offline, retry or save a ZIP. Logs now include map capture and recognition timings.

## Stable 1.32.0

A compact estimate of about 20 minutes appears at the upper right when the first airship opens. It disappears when the final extraction hourglass appears.

## Stable 1.31.3

Loot prices return in shifted or cropped 16:9 menus, even if a timer covers the Inventory title or Take All is off screen.

## Stable 1.31.2

On 16:10 displays, the loot overlay locates slots from the divider and item borders, even with a timer over Inventory.

## Stable 1.31.1

Opening Favorites from the map keeps the same F6 window and display mode. On 16:10 displays the catalog adjusts to resizing.

## Stable 1.31.0

After an update, see changes since your previous version, newest first. The notice appears once. Select All patch notes for the complete history.

## Stable 1.30.1

HUNGER keeps focus while you search, select items and edit favorite categories in F6.

## Stable 1.30.0

The main window, settings, map and favorites share a warm color palette. Drop-down lists have bronze borders and gold arrows. Selected rows and colors are highlighted.

## Stable 1.29.1

Search, assign items and edit categories directly in the left F6 panel. Pick a color or enter a HEX value. Map returns to the previous filters. In the stash, F6 opens the catalog and Esc closes it.

## Stable 1.29.0

Manage favorites in-game. Press F6 and select Favorites on the map, or press F6 in the stash or inventory. Find an item by name and thumbnail. Existing categories and items are available immediately.

## Stable 1.28.1

Iron Holdfast now shows its favorite category color and stack price as soon as it is recognized.

## Stable 1.28.0

Search for items by English name and group them into personal categories. Pick a color for each category. Colored corners mark recognized items in the inventory, stash, loot and shop. Move or remove items as needed. Lists persist across restarts.

## Stable 1.27.1

The estimated second extraction timer hides when the game shows the final hourglass, including when you return during the final countdown.

## Stable 1.27.0

An English announcement of the first airship starts a 20-minute estimate for the second extraction. It continues when you switch windows. Results, stash and shop screens prepare it for a new raid. Reset it manually from the tray if needed.

## Stable 1.26.1

Read patch notes offline. Opening the history keeps your room invitation intact. Use Update or Alt+F11 to see available versions.

## Stable 1.26.0

Hunger Lens opens on the Room tab. Create a room, join by invitation or open settings from the main window.

## Stable 1.25.10

Fixed wallet totals in Carried. Improved recognition of the digit 2 in coin amounts.

## Stable 1.25.9

Updated the Windows build. The You sell rate appears next to reputation. Hover over goods for details.

## Stable 1.24.1

Faster hover prices, better placement near screen edges and quicker prices when reopening inventory or loot. Added recognition timings to diagnostics.

## Stable 1.24.0

Faster map, tooltip and loot recognition. Reused matching results to reduce repeated work.

## Stable 1.23.1

Hover over a shop item for a purchase price comparison. Check the stack total and the price per item.

## Stable 1.23.0

Merchant comparisons next to reputation show how the current offer compares with the reference value. Hover over individual items to see their rates.

## Stable 1.22.2

F6 → Quests now groups repeatable quests into Daily, Weekly and Monthly lists. Entries include the quest giver and region.

## Stable 1.22.1

The overlay waits for loot slots to settle before displaying prices to avoid a flash when opening containers.

## Stable 1.22.0

F6 → Quests groups story quests by five quest givers in unlock order. Switch between On this map and All quests. Click the status to cycle through Not started, Accepted and Completed. Track individual steps separately.

## Stable 1.21.4

Stack prices appear in inventory, stash and loot. The catalog contains 851 items with 834 known base prices. Hover over an eye symbol to identify a letter, recipe or cosmetic schema.

Carried includes your gear and wallet. Choose Start before a raid to track the change. Loot windows show prices for loot and your own items, including the backpack and equipment in Item Bag.

## Stable 1.20.5

Select individual objects in a map cluster.

## Stable 1.20.4

Recipe spawn points.

## Stable 1.20.3

Map markers and tooltips.

## Stable 1.20.2

Press Alt+F11 to choose a version.

## Stable 1.20.1

View screenshots in the game.

## Stable 1.20.0

Screenshots for map objects.

## Stable 1.19.0

Location screenshots.

## Stable 1.18.1

Underground containers on the map.

## Stable 1.18.0

Quests on the in-game map.

## Stable 1.17.1

Multiple possible keys at one location.

## Stable 1.17.0

Chests and keys on the in-game map.

## Stable 1.16.2

Resource icons near the player.

## Stable 1.16.1

Press Alt+F12 for a diagnostic report.

## Stable 1.16.0

Automatic 48-hour diagnostics.

## Stable 1.15.0

Stable markers and overlay diagnostics.

## Stable 1.14.1

Full resource list on the map.

## Stable 1.14.0

Gathering filters on the map.

## Stable 1.13.0

All three professions and 32 resources.

## Stable 1.12.0

Personal flag and compass without a room.

## Stable 1.11.2

Round gathering icons and stable clusters.

## Stable 1.11.1

Resource images on the map.

## Stable 1.11.0

Interactive gathering map.

## Stable 1.10.1

Compass bar opacity.

## Stable 1.10.0

Three flags on the compass.

## Stable 1.9.0

Compass directions on all three maps.

## Stable 1.8.0

Flag direction on Jacques Bridge.

## Stable 1.7.1

Side mouse buttons.

## Stable 1.7.0

Three-player rooms and flag colors.

## Stable 1.6.0

Two-player internet rooms.

## Stable 1.2.0

Minimize to the system tray.

## Stable 1.1.2

Restart after updating.

## Stable 1.1.1

Automatic updates on Windows.

## Stable 1.1.0

Automatic updates.

## Stable 1.0.0

First public release.

## Test 1.21.3-test.1

All visible personal inventory slots on the right are checked while looting.

## Test 1.21.2-test.9

Fixed missing backpack prices on blue and purple items with glare.

## Test 1.21.2-test.8

Added prices in loot windows with a scrollbar.

## Test 1.21.2-test.7

Left-click to choose a map object or recipe in a cluster and mark its position.

## Test 1.21.2-test.6

Fixed Start and Reset button flicker in a stationary inventory.

## Test 1.21.2-test.5

Start and reset raid totals with letters present. The label lists excluded categories.

## Test 1.21.2-test.4

Added 26 possible recipe scroll locations to F6, with chances in tooltips.

## Test 1.21.2-test.3

Hover over an envelope with an eye icon to see the value of a letter or note.

## Test 1.21.2-test.2

Hover over a recipe or schema with an eye icon to identify it by name.

## Test 1.21.2-test.1

Republished the test.10 map so Alt+F11 can offer the latest build.

## Test 1.21.1-test.10

Added 39 chicken coops, Silver Key requirements for three doors and gathering requirements for 32 materials.

## Test 1.21.1-test.9

Full names identify recipes and cosmetic schemas for pricing.

## Test 1.21.1-test.8

Brown Betty is included at 1 silver and 51 copper when starting a raid.

## Test 1.21.1-test.7

Restored backpack and equipment prices during looting with a full backpack.

## Test 1.21.1-test.6

Fixed resetting raid totals with a stack of 17 rounds.

## Test 1.21.1-test.5

Longsword and Short Sword are distinguished when calculating raid totals.

## Test 1.21.1-test.4

Inventory, stash and loot prices omit zero denominations.

## Test 1.21.1-test.3

Start or reset the raid counter with an empty lockbox slot on a new character.

## Test 1.21.1-test.2

Choose Start by the wallet in a full inventory to track value changes during the raid.

## Test 1.21.1-test.1

Alt+F11 now compares build numbers in numeric order.

## Test 1.21.0-test.10

Recognized Lockbox items show individual prices and count toward the total.

## Test 1.21.0-test.9

Carried adds wallet, backpack, equipment and belt values. A lower bound appears for incomplete readings. Improved Volant recognition.

## Test 1.21.0-test.8

Restored prices on the first opening of a loot window against a bright background.

## Test 1.21.0-test.7

Restored the Crude Bloodbag price of 1 silver and 30 copper. Improved Sealed Bloodbag recognition at 720p.

## Test 1.21.0-test.6

An empty bag slot no longer counts as a Foraging Basket worth 90 copper.

## Test 1.21.0-test.5

Prices appear over loot on the left and personal items on the right, and hide when the menu closes.

## Test 1.21.0-test.4

Prices hide while scrolling and return after the grid settles. Improved stack counts.

## Test 1.21.0-test.3

Stack values use quantity times unit price. Hover for names when icons are missing or identical.

## Test 1.21.0-test.2

The first 22 item prices appear in the stash and inventory panels.

## Test 1.21.0-test.1

The first 22 base prices appear in inventory slots, with gold, silver and copper from left to right.
