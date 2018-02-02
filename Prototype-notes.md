# IA terminology

- **PLACE** is a known location on the base Google Map and/or a location the user adds content to on the map
- A **RECORD** is one instance of content added by a user
- A **LAYER** is an image overlaid onto the base map
– A **COLLECTION** is a themed group of records
- A **TEAM** is a group of users who are associated together (likely working on the same collection(s)

# Lo-fi paper prototype notes

## MAP PAGE
- AirBnb style map layout
- Left hand column results are exclusively records and collections
- Right hand column is the map
- Places without a record only represented on the map as a place pin (records appear on the map as some other icon pin)
- When clicking a collection result in the list, the user is presented with all records (as a list) for that collection
- We need a way for users to 'come back out' of the collection records
- We should clearly label the list as a collection list when it is one
- 3 modes to the results pane:
	- SHOW ALL RECORDS AND COLLECTIONS
	- SHOW RECORDS FROM A SPECIFIC COLLECTION (Collection view)
	- SHOW ALL RECORDS ASSIGNED TO ONE PLACE (needs a come back out button)

## CONTENT VIEW
- Content will be viewed in a large overlay page
- Title first
- Official Google place name always stated as location
- User can click forwards or backwards to next or previous record if it's within a collection or if there are multiple records in one place

## LAYERS
- Selecting the layer button would remove the records list and enact a full screen map and a content-style full page overlay presenting a thumbnail list of layers. 
- The user would select one or many layers to overlay on the map. The layers selected would also populate a layers 'basket', much like the current alpha release. 
- From the 'basket' they can then navigate and select layers to turn on and off, again, similar to the alpha release.
- The user could choose, from the basket, to enact the larger layers selection screen again, to remove and add new layers.

## SEARCH
- Spyglass icon opens a overlay search input
- User's search term is displayed back on main records-map page
- Search engine searches for term in place names (Google Maps) and records database
- Search term used is displayed above list of records, inc. number of records and collections found
- The map has a button (title to be determined) allowing the user to show an overlay list of places on the map (the list would overlay the map area and grey the map out)
- Clicking a place name in the place list would show the pin for the place on the map (no other pins presents)
- Search overlay has two filters:
	- Find records including: (images; video/audio; documents)
	- Search visible map area only

## FILTERS
- Era filter will be a range to-from for:
	- 21st Century (2000-)
	- Post World War II (1945-1999)
	- Interwar (1918-1939)
	- World War I (1914-1918)
	- Edwardian (1901-1914)
	- Victorian (1837-1901)
	- Stuart (1603-1714)
	- Elizabethan (1558-1603)
	- Tudor (1485-1603)
	- Hanoverian (1714-1837)
	- Late Medieval (1398-1485)
	- High Medieval (1216-1398)
	- Early Medieval (AD410-1216) 
- Era filter will be omnipresent within the map and results area, enacted from the left-hand icons panel. Filters will appear in the overlay.