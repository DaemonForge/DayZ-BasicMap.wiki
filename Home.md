Welcome to the BasicMap wiki!

## Server Settings [ServerSettings.json]

```js
{
    "ConfigVersion": "1",
    "Icons": [ //A lit of icons that the players will have access to when setting the marker icons
        "BasicMap\\gui\\images\\marker.paa",
        "BasicMap\\gui\\images\\location.paa",
        "BasicMap\\gui\\images\\info.paa",
        "BasicMap\\gui\\images\\guns.paa",
        "BasicMap\\gui\\images\\pin.paa",
        "BasicMap\\gui\\images\\shop.paa",
        "BasicMap\\gui\\images\\atm.paa",
        "BasicMap\\gui\\images\\cart.paa",
        "BasicMap\\gui\\images\\tent.paa",
        "BasicMap\\gui\\images\\house.paa",
        "BasicMap\\gui\\images\\warn.paa",
        "BasicMap\\gui\\images\\heli.paa",
        "BasicMap\\gui\\images\\car.paa",
        "BasicMap\\gui\\images\\flag.paa",
        "BasicMap\\gui\\images\\watertower.paa",
        "BasicMap\\gui\\images\\police.paa",
        "BasicMap\\gui\\images\\hospital.paa",
        "BasicMap\\gui\\images\\well.paa",
        "DZ\\gear\\navigation\\data\\map_border_cross_ca.paa",
        "DZ\\gear\\navigation\\data\\map_chapel_ca.paa",
        "DZ\\gear\\navigation\\data\\map_church_ca.paa",
        "DZ\\gear\\navigation\\data\\map_cross_ca.paa",
        "DZ\\gear\\navigation\\data\\map_factory_ca.paa",
        "DZ\\gear\\navigation\\data\\map_fir_ca.paa",
        "DZ\\gear\\navigation\\data\\map_firedep_ca.paa",
        "DZ\\gear\\navigation\\data\\map_fortress_ca.paa",
        "DZ\\gear\\navigation\\data\\map_fountain_ca.paa",
        "DZ\\gear\\navigation\\data\\map_fuelstation_ca.paa",
        "DZ\\gear\\navigation\\data\\map_govoffice_ca.paa",
        "DZ\\gear\\navigation\\data\\map_hill_ca.paa",
        "DZ\\gear\\navigation\\data\\map_hospital_ca.paa",
        "DZ\\gear\\navigation\\data\\map_lighthouse_ca.paa",
        "DZ\\gear\\navigation\\data\\map_monument_ca.paa",
        "DZ\\gear\\navigation\\data\\map_palm_ca.paa",
        "DZ\\gear\\navigation\\data\\map_police_ca.paa",
        "DZ\\gear\\navigation\\data\\map_quay_ca.paa",
        "DZ\\gear\\navigation\\data\\map_rock_ca.paa",
        "DZ\\gear\\navigation\\data\\map_ruin_ca.paa",
        "DZ\\gear\\navigation\\data\\map_shipwreck_ca.paa",
        "DZ\\gear\\navigation\\data\\map_stack_ca.paa",
        "DZ\\gear\\navigation\\data\\map_station_ca.paa",
        "DZ\\gear\\navigation\\data\\map_store_ca.paa",
        "DZ\\gear\\navigation\\data\\map_tourism_ca.paa",
        "DZ\\gear\\navigation\\data\\map_transmitter_ca.paa",
        "DZ\\gear\\navigation\\data\\map_tshelter_ca.paa",
        "DZ\\gear\\navigation\\data\\map_tsign_ca.paa",
        "DZ\\gear\\navigation\\data\\map_viewpoint_ca.paa",
        "DZ\\gear\\navigation\\data\\map_viewtower_ca.paa",
        "DZ\\gear\\navigation\\data\\map_vineyard_ca.paa",
        "DZ\\gear\\navigation\\data\\map_waterpump_ca.paa",
        "DZ\\gear\\navigation\\data\\map_watertower_ca.paa"
    ],
    "AllowPlayerMarkers": 1,  // 1 Enabled/0 Disabled If enabled This will allow players to make marks on the map
    "Allow3dMarkers": 1,  // 1 Enabled/0 Disabled If enabled This will allow players to make 3d/HUD markers
    "ShowSelfOnMap": 1,  // 1 Enabled/0 Disabled If enabled This will show the players own position on the map
    "RequireMapItemInInventory": 0,  // 1 Enabled/0 Disabled If enabled This will require the player to have a map in their inventory to use a map
    "OnlyOnOpenAction": 0,   // 1 Enabled/0 Disabled If enabled This will only allow the map to be open by using the open action when the map is in the player's hand
    "RequirePenToMark": 0,   // 1 Enabled/0 Disabled If enabled This will require the player to have a pen to make marks on the map
    "SaveMarkersToMapItem": 0,  // 1 Enabled/0 Disabled If enabled This will have the markers save to the map object instead of in the client's settings
    "RequireCompassToSeeSelf": 0,  // 1 Enabled/0 Disabled If enabled This will require the player to have a compass to see where they are on the map
    "RequireCompassToSee3d": 0   // 1 Enabled/0 Disabled If enabled This will require the player to have a compass to see 3d markers
}
```

## Server Markers Settings [ServerMarkers.json]

```js
[
    {
        "Name": "GREEN MOUNTAIN", //Marker name
        "Pos": [ 3703.5, 404.712, 5985.11 ], // Markers position X, Y, Z
        "Icon": "BasicMap\\gui\\images\\marker.paa", // File location for the markers
        "Is3DMarker": 1, // 1 Enabled/0 Disabled If enabled will allow players to see the marker in 3d/on their HUD
        "Colour": [ 212, 138, 251 ], // the markers Colour R, G, B
        "Alpha": 240, //This it the alpha (0-255) it is how transparent the marker is
        "HideOnPanel": 0,  // 1 Enabled/0 Disabled If enabled will hide the marker from the side panel
        "HideOnMap": 0, // 1 Enabled/0 Disabled If enabled will hide the marker on the map (AKA if Is3DMarker Enabled will be a 3d only marker)
        "MaxRenderDistance": -1.0, //-1 disableds/unlimited  this is the max distance at which you will see the marker on the HUD or Map aka player farther than this number the marker will be hidden
        "MinRenderDistance": 60 //-1 disableds/unlimited  this is the min distance at which you will see the marker on the HUD or Map aka player closer than this number the marker will be hidden
    },
    {
        "Name": "Weapon Trader",
        "Pos": [ 3708.71, 404.853, 5974.79 ],
        "Icon": "BasicMap\\gui\\images\\guns.paa",
        "Is3DMarker": 1,
        "Colour": [ 212, 138, 251 ],
        "Alpha": 240,
        "HideOnPanel": 0,
        "HideOnMap": 0,
        "MaxRenderDistance": 55,
        "MinRenderDistance": -1
    }
]
```
## Server Circle Markers(Optional Config) [ServerCircleMarkers.json]
```js
[
    {  //See above ServerMarkers.json for other parts of this just see Radius, ShowCenterMarker, HideIntersects 
        "Name": "KUMYRNA SAMPLE",
	"Radius": 220,  // This is the Radius of the circle
	"ShowCenterMarker": 0, // 1 Enabled/0 Disabled if enabled this will show the center icon/name
	"HideIntersects": 1, // 1 Enabled/0 Disabled  if enabled will hide all the intercecting circle dots
        "Pos": [ 8345.6, 292.3, 5985.9 ],
        "Icon": "BasicMap\\gui\\images\\marker.paa",
        "Is3DMarker": 0,
        "Colour": [ 212, 138, 251 ],
        "Alpha": 180,
	"HideOnPanel": 0,
        "HideOnMap": 0,
        "MaxRenderDistance": -1.0,
        "MinRenderDistance": -1.0
    }
]
```
