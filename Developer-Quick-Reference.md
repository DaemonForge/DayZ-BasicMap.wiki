The Controller for Basic Map
```d
ref BasicMapController BasicMap()
```
```d
class BasicMapController
```

## Party Key
The plan for this is to allow party mod to override then and allow for the swapping of markers from client markers to party markers
```d
	static string PARTY_KEY = "";
```	


## Register Group for GUI
```d	
	void RegisterGroup(string id, ref BasicMapGroupMetaData metaData, ref BasicMapMarkerFactory factory)
```	
	
### GetMarkers
Return the markers for a specified group
```d
	ref array<ref BasicMapMarker> GetMarkers(string id)
```	

## Add Markers
```d		
	void AddMarker(string groupId, ref BasicMapMarker marker)
```	

```d		
	void CreateMarker(string group, string name, vector pos, bool overrideSettings = false)
```	

### Change Group 
This doesn't work yet but should allow you to move markers from one group to another once I finish
```d		
	void ChangeGroups(string from, string to, ref BasicMapMarker marker)
```	

### SetMarkers
Sets the marker array to a new array
```d		
	void SetMarkers(string groupId, ref array<ref BasicMapMarker> markers)
```	

### Remove Markers
```d		
//Remove marker with the key (can do it without the key but theoretically would be harder on performance)
void RemoveMarker(string key, ref BasicMapMarker marker)		
bool RemoveMarker(ref BasicMapMarker marker)
//If you know the index you can remove by index
void RemoveMarkerByIndex(string key, int index)
```	
### ClearMarkers
Clears the array but keeps the map entry
```d	
	void ClearMarkers(string key)
```	
### Remove All Markers
Removes the full group from the map
```d		
	void RemoveAllMarkers(string key)
```	

### Get Marker at a Vector
overrideSettings override the CanEdit Setting in the marker to allow you to hard code changes
```d	
	ref BasicMapMarker GetMarkerByVector(vector pos, float distance = 10, bool overrideSettings = false)
```	

### Removes Marker by Vector
overrideSettings override the CanEdit Setting in the marker to allow you to hard code changes
```d	
	bool RemoveMarkerByVector(vector pos, float distance = 10, bool overrideSettings = false)
```	

## Calls and Call Backs
### Init
Called on the Initizliation of the Controller
```d	
	void Init()
```	
### Server First Run
```d	
	void ServerFirstRun()
```
### On Marker Save
```d	
	//Markers are updated live this is more just on marker editor close or marker created
	void OnMarkerSave(ref BasicMapMarker marker)
```	
### On Marker Delete 
When a marker is deleted or removed
```d	
	void OnMarkerDelete(ref BasicMapMarker marker)
```	


## Stuff you might not need
```d	
	void SetMarkersOnHUD(bool onHUD)
```	

```d	
	void ToggleMarkersOnHUD()
```	

```d	
	bool ShowMarkersOnHUD()
```	

```d	
	bool ShouldShowOnHUD(string group)
```	

```d	
	bool ShouldShowOnMap(string group)
```	

# Stuff you generally don't need


```d	
	ref BasicMapGroupMetaData GetGroup(string id)
```	


```d	
	string GetGroupName(string id)
```

## Get Groups Returns the Group Map of all the Groups
```d	
	ref map< string, ref BasicMapGroupMetaData> GetGroups()
```	

## Allows for looping through all markers

```d	
	int Count()

	ref BasicMapMarker Marker(int i)
```	

```d	
	static string GetInfoText()
```	

```d	
	ref array<ref BasicMapMarker> ClientMarkers()
```	

```d	
	int AddClientMarker(ref BasicMapMarker marker)
```	

```d	
	ref BasicMapMarker ClientMarker(int i)
```	