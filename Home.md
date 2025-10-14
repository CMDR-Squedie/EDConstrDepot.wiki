
![image](https://github.com/user-attachments/assets/25f10d93-ccad-499b-8e47-e6a07d63d84d)

Lastest version to download: https://github.com/CMDR-Squedie/EDConstrDepot/releases/latest

## Introduction

EDConstrDepot is a standalone application to assist you with colonization in Elite: Dangerous, working as a game overlay widget (it can also be run on separate machine, see Advanced Features). 
The overlay feature only works in **Borderless/Windowed** mode in Elite.
You need to dock to construction depot to start tracking (this is how player journals work as of now), so consider hauling Steel or other popular bulk quantity commodity already on your first visit.
_For newly started constructions, you can paste initial request from in-game System view list, see Hints below._

To change font, transparency levels, click-through features, hide info you don't need or change other visuals, use the **Settings** command.

The most recent active construction depot is selected by default, regardless of the architect/owner.
Use the popup menu (right mouse button) to select specific construction depot, switch markets or use Fleet Carrier options.
You can use **Construction Info** command to set construction type and enter your own short text about each construction.

You can manage all your colonies, visited markets and constructions using the **Manage All** command. This tool lets you filter data, search for commodities, quickly set active market or construction, ignore/forget selected markets, check market economies, compare markets or their historical snapshots, track your colonies, search for colony candidates (visited systems only), measure distances etc.

_IMPORTANT: Your systems claimed pre-Trailblazers Update 2 (mid-April 2025) will not be immediately available in Colonies window (there is no colonization info in player journal prior to that Update) . To add these systems to your colonies, open Colonies window, select Other systems, find your colonies and enter Architect name for each of them. You will also need to manually add all constructions created before Update 2._

_Markets are only updated if you actually visit them, merely docking is not sufficient._

The app uses local journal files only, so it is of limited use for team effort (ie. you get no updates from other commanders until you dock to FC/construction depot). The app scans all journals since Trailblazers update 2 launch, from all game accounts (alts) used on current Windows user account. 

Some advanced options can be customized in the **EDConstrDepot.ini** file.

## Features

- construction depot commodity/progress tracking
- indicators for availability at current/recent market (available commodities sort as first)
- indicators for availablity at selected visited markets (including Fleet Carriers)
- indicators for hauling under capacity or hauling more than required (for absent-minded people like myself :)
- simulate Fleet Carrier Purchase orders as construction depot; compare orders with construction needs
- simulate Fleet Carrier Sell offers as available cargo
- group several active constructions as one (useful for FC loading or multiple low quantity requests)
- show original request for finished constructions
- suggest best markets for current request; add markets to Ignored/Favorite list
- select market to see commodity availability (double-click market name in market list)
- select commodity to see which markets supply it (double click on commodity name in overlay window)
- list of visited markets, with their economies
- list of commodities sold in market (double-click market economy)
- track colony market history with snapshots (manual or automatic)
- compare markets, or snapshots of same market (eg. after strong/weak links were added) [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#compare-markets-and-market-history)
- delivery time left, average dock-to-dock time and most recent time; delivery history with recent markets [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#delivery-times)
- manage your colonies, colony candidates and colonisation targets [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#colonies)
- attach system picture (in-game screenshot with Windows Snipping Tool)
- check construction points, free construction slots and other system statistics
- add planned constructions and check how they influence the economies [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#colony-planning-system-body-and-station-economies)
- use construction planner to get hints on what to build to achieve what you need [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#colony-planner)
- check bodies from system scan information, check inherent body economies 
- check station economies, strong links and up-links, including planned stations
- manage your colonies from 2D colony map with custom projections and info layers [details](https://github.com/CMDR-Squedie/EDConstrDepot/wiki#colony-map)
- task groups - group markets and depots by context (personal projects/location in galaxy etc.)


## Hints

_HINT 1_

Markets and Colonies lists have many "hidden" double-click options. Eg. double-clicking in a Body column opens up a System Info window, double-clicking market star system name automatically filters the list to show all stations in this system.
 
_HINT 2_

In current E:D game version, material list is available in journals for visited constructions only (ie. you need to dock to see it). For planned or newly started constructions, you can copy the materials list from another construction or use OCR on in-game list from System view (eg. with Win + Shift + T tool with copy as a table option). You can then paste the initial request with Constructions -> Paste Request command. This command can be used multiple times if needed. (Please note that you have to manually add a construction in System Info window first to use these features.)

_HINT 3_

If you wish to use Colonies management features, perform FSS scans of your colonies. It reveals extra info vs Nav Beacon/EDSM scan.

_HINT 4_

These options are either not available in menus or not active by default, but may greatly improve your experience:
- option to **directly activate the app** with Quick Menu/Apps 
![image](https://github.com/user-attachments/assets/092f34e1-93c2-47b3-97e1-dfd6d8dac33a)
key when in-game, no alt-tabbing needed (ScanMenuKey in Settings); holding Ctrl key also opens System Info
- number of **jumps there and back and exact distance** in Ly to markets indicated in overlay window (ShowDistance in Settings)
- **prioritize/select commodities**: double-click on requested quantity in overlay window to keep the commodity at the top of the list and favor the markets that supply it
- **delivery times** - displays time left, average dock-to-dock time and most recent time (ShowDelTime in Settings)
- option to put Progress and Flights Left in the Title bar (instead of below the commodity list)
- double-click system name in overlay window to copy system name to clipboard
- double-click commodity in overlay window to search for this commodity (markets previously visited with the app running only)
- option to make the app completely transparent to in-game clicks, Alt-Tab/Menu key to re-activate (ClickThrough in Settings)
- option to automatically adapt shadow intensity to game background (AutoAlphaBlend in Settings)
- option to auto-create market history on station economy change (AutoSnapshots in Settings)
- **dark color** scheme is the default, change it to light mode with the DarkMode option in Settings

## Colonies

![image](https://github.com/user-attachments/assets/53a54084-6825-4d02-ac36-fdbbad92be81)

#### Colony List


Use Manage Colonies command in main menu or Colonies toolbar button to open colony list.
The list of your colonies and other visited systems is automatic and it is based on journal files. For systems claimed pre-Update 3 (mid-April 2025) there is no colonization info in player logs. To add them to your colonies, select Other systems, find the system using the Filters and enter Architect name by double-clicking in the Architect column._

- **Colonies** list includes Architect, alternative system name, last visit, population, factions, security, comments (eg. target expansion systems)
- list of **colony candidates** and **colonisation targets**
- promote colony candidate to colonisation target with **Add To Targets** menu command
- set **Reference System** (with command or by double-clicking in Dist. column) to **measure distances** to other systems
- set Reference System, select Colonies and Colony Candidates and finally sort by Distance to quickly check **where to colonise from**
- **Add Neighbours** (EDSM) command - fetch all systems within 15 Ly of selected origin system that are missing in Colonization Candidates list (ie. not visited recently)
- manually add/remove colonization candidates to/from Colonies list (**Add System To Scan** command)
- **Current Goals** and long-term **Objectives** for colonies
- colonies with non-empty Current Goals may be highlighted on list if **HighlightGoals** option is used in Settings
- Ignored column, Toggle Ignored command and Incl. Ignored filter for colonies
- double-clicking in Distance column of Colonies window automatically puts the system on top of the list and sorts the list ascendingly
- double-clicking in Factions column of Colonies window shows both abbreviated and full faction names
- filter/search for specific bodies using **Bodies** button in Colonies window or **Find Bodies** command in map quick menu
- **Share** command for colonies: copies selected systems data to 'Shared' folder to send to a friend
   _HINT: consider creating a separate copy of the app to view other people's data; putting other people's data directly in your 'colonies' and 'markets' folders may be unsafe - create backups if in doubt_

#### Colony Summary

Use **Totals** button in Colonies window or Colony Totals command in main menu to display your colonies summary.

**Colonies Summary** includes: total score, base income, population, haul, stations, planets of interest.
Double-click on planets of interest category item to display specific bodies in this category.

#### Colony Map

![image](https://github.com/user-attachments/assets/3e36ec6c-8c63-47e0-ba89-0b75e479a74f)

You can open the star map of your colonies with **Colony Map** toolbar button or **2D Map** button in Colonies window.

- choose your horizontal and vertical projection (default is XZ)
- choose your star lanes style (links between major colonies under 30Ly from each other)
- toggle on/off elevation markers (system vertical position against colonies middle Y plane)
- zoom in/out with the mouse wheel;  pan the map with left or middle mouse button pressed
- click a system name to preview system picture (if assigned in System Picture or System Info window) 
- double-click a system label to open the System Info
- use quick menu to copy system name or apply **color highlight** to colony names with Map Key command
- choose extra info layer in Info list (active/planned Constructions, major factions, large ports etc.)
- special info layer **Colonization History** shows animated history of your colonies
- use Space key to pause animation; to start animation from specific system, select it first
- use Task Group commands in Colonies window and Task Group map filter to create colony clusters if you colonize in separate regions of the galaxy

###### Routes and distances

- measure distances and create routes: hold Shift when clicking systems in map
- click the system in route again to remove it from map route
- Routes submenu in Colony Map quick menu: start, stop, store and delete routes
- start route to have next system name automatically copied to clipboard after each jump
- save favourite route for later quick selection
- use 'Last Visited' map info layer to quickly create a route to update system data 

###### Colonization Mode

- 'Colonization Mode' option for colony map to support expansion
- all known systems within 15Ly of selected system are shown in this mode
- thick line connects to nearest colony or col. target (2 hops max.),  yellow line - to unvisited or uncommented systems, gray line - to ignored systems
- Colonization submenu in Colony Map quick menu with Add Neighbours and Add To Targets commands
- 'List Neighbours' command in Colony Map to list near systems in Colonies window
- 'Add 2-Hop Systems (EDSM)' command in Colonies list and map quick menu
 _Note: there is a very low hourly EDSM limit for such queries; re-try later if prompted_


## Colony / System Information

#### System map pictures

Capture and store **system map pictures** for your colonies or other systems.

Open the System Picture window by double-clicking in Pic. column in Colonies window (or use System Picture quick menu command).

Use Windows Snipping Tool (Win key +Shift + S) to quickly capture the system map and then paste the image in System Picture window (Ctrl + V or quick menu command).

#### System statistics, body and station information

_HINT: Perform FSS scans of your colonies (it reveals extra info vs Nav Beacon scan/EDSM scan)._

_HINT: The app tries to match constructions with their station markets whenever possible. If it fails, use "Linked Station" field to select appropriate market/station for specific construction._

Double-click system name in Colonies window to open System Info window.

- **System Info** window with system picture, system scan data, system statistics, constructions and active markets
- **system statistics** include separate figures for current, in-progress and planned constructions
- **constructions slots** info and control
- if you just need to control the slots total, double-click construction slots label and enter current free slots
- if you prefer to control all construction slots per body, double-click each body to enter construction slots, or use body labels to edit them (see Body Labels) 
- **construction points** include current and simulated figures, with T2/T3 port penalties applied
- system scan is based on player journal FSS Scan or Nav Beacon scan and can be suplemented or replaced with EDSM scan if needed
- for system claimed pre-Update 2, visit the system and scan the Nav Beacon (preferable method), or use EDSM scan button
- **Station Info** window with body assignment, construction type, construction statistics, economy influence etc.
- Set Type quick menu command to quickly **set/change construction types** based on estimated haul
- **Add Construction** quick menu command in System Info window
- add missing constructions (for construction finished pre-Update 2 or otherwise missing from journal) - use **Quick Add** Orbital/Surface construction commands for selected body to skip entering exact data
- manually link constructions to markets (construction sites and final stations are different markets and are not linked in player journal)

#### Body Labels
![image](https://github.com/user-attachments/assets/0dbd8d94-9e9e-4a5b-87ad-5fc5ac49d01a)

You can add body labels to current system picture (System Info window only). 
Body labels improve readability of the system picture. When clicked, the labels give you info about specific body and let you quickly edit body construction slots.
To enter body labelling mode, choose **Body Labels - Edit Mode** command (picture quick menu), and then:
 - click near a body to place its label, shift-click to undo
 - continue clicking - next label to place is shown right above the picture
 - use Save button to confirm, or Clear All quick menu command to restart
 - click body label to highlight its data in the list and display short info and construction slots editor
 - while in Edit Mode, click a label to select it and click again at a new position to move the label

#### Colony Planning: system, body and station economies
![image](https://github.com/user-attachments/assets/974a7f66-cbeb-4956-b072-de8b947a6e3b)

_HINT: Perform FSS scans of your colonies (it reveals extra info vs Nav Beacon/EDSM scan). Alternatively, you can manually add system features, as described below._

_Geological/biological signals info (although visible in system map after Nav Beacon scan), is only available in player journal after full FSS scan or close range planetary scan. Perform the full FSS scan to get signals, or use EDSM Scan button and Signals quick menu commands to enter them manually.
Resources reserve (pristine/depleted etc.) in journals is only available for selected bodies and may be inconsistent with the in-game map.
If the FSS/EDSM scan info shows otherwise, use Resource Reserve command for specific bodies to manually set the level. 
If the whole system has pristine reserves, use Resource Reserve command for main star only._

Select **Economies** option in System info window to apply extra layer of information before you start designing your colony and adding planned constructions.

NOTE: You can add planned constructions to any system and any body, not just your colonies.

- select **Economies** option, add **planned constructions** and observe your stations' projected economies 
- **system-wide weak links** with separate figures for current, in-progress and planned stations
- double-click on weak links info to filter station list accordingly
- inherent **body economies** (including bonus)
- **expected station economy** for ongoing and planned constructions
- **Build Order** (sequence) for stations, for T2/T3 big station CP penalties, strong link assessment, port-to-port links and planning
- station layouts for selection (no practical use at the moment) 
- **Signals** and **Resource Reserve** commands to manually add biological/geological signals and resource level to system body
- Set As Active command to set active construction depot from System Info window
- **Construction Types** command in Constructions menu: browse data on all construction types and quickly add planned constructions to System Info window

#### Colony Planner
![image](https://github.com/user-attachments/assets/fb817cbf-2a2e-4050-b399-2c0218a823d5)

_HINT: Add primary port, vital industries and station service unlocks (eg. UC) as planned constructions before using the planner._

You can manually design your colony by adding planned constructions and observing the construction points and the system stats as they change. 
You can also use the construction planner to fill in the gaps or even get a full construction plan.
You can open the construction planner with the **Colony Planner** command in System Info window quick menu.
This can be used in any system, not just your current colonies.
With Colony Planner you can:
 - check if you can build your planned constructions, if not - get hints what to build 
 - check how many big stations you can build in the system and what to build to get them
 - get suggestions how to achieve desired balance of system stats
 - include/exclude specific economy influence
 - double-click construction to see alternatives in Construction Types window
 - use **Add To System** quick menu command to add construction to current system
 - copy all sugestions to clipboard with Copy All quick menu command


## Delivery Times

![image](https://github.com/user-attachments/assets/6347cda6-30b9-4cea-93ce-39a16ea4e01d)

**Delivery Time** option lets you track dock-to-dock times for construction depots (including FC selected as simulated depot). Each depot is tracked separately.

- activated in **Settings** with ShowDelTime option (_not active by default_)
- displays time left, average dock-to-dock time (construction depot dock) and most recent time
- average calculated from up to 6 recent runs; runs longer than 2x time of best run are ignored (treated as incident or AFK)
- finished constructions show estimated construction time based on current ship capacity and average times from last 6 runs
- **Reset Dock Times** command in **Deliveries** submenu starts a new estimate with just the most recent time included (automatically restored to all data when the app is restarted)
- **Delivery History** command shows up to last 6 runs info with source markets

## Market Indicators and Market Selection

Indicators:
-  □/■ - commodity available at current (or recent) market; partial/full supply*
-  ○/● - commodity available at best market (auto-selected, see below); partial/full supply*
-  △/▲ - commodity available at secondary market (user or auto-selected); partial/full supply*
-  ✓ - commodity in cargo, exact match with construction request
-  (+) - commodity in cargo, hauling more than requested 

With ShowIndicators option set to 2, there are hollow markers only and red color indicates low supply.

(*) Full supply is either full ship capacity supply or full request supply, see Settings.

Market score for market auto-selection is generally based on how many requested commodities are available. 
There are additional score modifiers:
- bonus for market in current system
- bonus for tiny quantity depot request (quickly clearing the request list is favoured)
- bonus for favorite market
- penalty for low stock (stock below request and capacity)
- penalty for under capacity flight (total quantity)
- bonus/penalty for distance from star
- penalty for extra jumps there or back

## Compare Markets and Market History
![market_compare3](https://github.com/user-attachments/assets/14dde0ae-e30e-40d9-a03a-b72a10f4902b)

_IMPORTANT: Unfortunately, market information is NOT stored in player journals. No commodity data is available to this app before you started using it._

You can select multiple markets or snapshots and compare them side by side, using Markets -> Compare Markets command in Manage Markets window quick menu.
You can also quickly compare market with its snapshots using Markets -> Market History command.

By default, market history entries (snapshots) are not created automatically. You can use AutoSnapshots option in settings to automatically create snapshots on market economy changes. It might be a good idea to manually create snapshots once in a while to see market changes from population increase.

_Market History command is also available in System Info window._

- use Markets -> Compare Markets (or Market History for single market) pop-up menu commands in Manage All window to start comparison
- the maximum number of markets compared is limited by screen width only
- double-click on market category to set comparison to this category only; double-click again to remove the filter
- double click on commodity to select it and highlight on all markets in comparison
- synchronise commodity lists in comparison by choosing Compare Selected / Compare All from popup-menu
- display differences with Show Differences command in popup-menu

![image](https://github.com/user-attachments/assets/7eb2200c-f8b3-4d9a-9782-c25d06d00a44)
- **Market Snapshots** - save selected market info/stock for later comparison (eg. to check what changed after strong/weak links were added)
- snapshots can be created/removed in Manage All window; multiple snapshots for one market are allowed

## Advanced Features (.ini file only)

 - display multiple overlays, each with its own construction depot. Either run multiple copies of the app, or use **AllowMoreWindows** option and New Window command (this option is experimental and will not save your workspace though).
 - run the app on a PC tablet next to your main screen (old tablets with Win10 32-bit will do). You need to share your ED Saved Games folder for that and use **JournalDir** option to enter full UNC path.
 - if you are only interested in current constructions tracking, you can speed up application launch and/or skip long finished constructions, change the **JournalStart** options in the .ini file as shown in the template file.
 - if you copy system name in game's Galaxy Map, you can see your own comments about the system (if any); use **ScanClipboard** option to activate
 - the app uses player journals as its main database; to significantly speed up the app launch, create journal backup in the app's Settings window, archive (zip and move to a save location) all your journal files from ED Saved Games folder, and put the backup files instead of original journal files
