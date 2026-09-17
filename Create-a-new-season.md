# Check list for a new season

## Cars
Cars are organized by manufacturer, model and variant. Each variant needs to be identified by a racing simulation. 
Select a car model and add the identifier for a simulation. The model variant may be used to group different sub variants, for example if you want to combine several EVO versions of the same variant.
The variant name is used for the display of cars in the application. 

## Tracks
Tracks are now quite simple. Their only purpose is to reference a certain track layout for an event.
The organization of tracks is work in progress

## Point systems
Point systems are linked to seasons and events. The goal is to define the absolute minimum of data and let the application do the rest.
A season event is usually organized like this:
- an event has 1..N race
- a race has 1..M grids

The point system is used to assign points for one grid race, this is usually the smallest unit. 
The basic unit for settings is a race. You assign different policies that are applied for each grid of that race.

### Example: 
- the season has two races per event. 
- points are awarded for the top 6: 9,6,4,3,2,1
- For each race the same amount of points should be rewarded.
- Each grid should get the amount of points.

-> You would just need to define one policy "Finish position" and add the comma separated values to the points input field

Skip results and handling for team standings are handled by the season settings.

**Hint:** Avoid modifying point systems that are used by multiple seasons or races. 

## Season
Notable settings
- Teams supported means: drivers can build a team. The "Top N Team Entries" point results build the team result for one event. 
- Team based: Enable this if this season is based on team results rather than driver results, for example: when multiple drivers share the same car during races. VRGES is such an series.
- Multiclass: enable it if you want to support multiple car classes and want separate standings for each class. 
