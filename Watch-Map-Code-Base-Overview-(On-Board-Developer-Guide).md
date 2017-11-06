For the Watch map code base, All the relevant codes that contains backend and logic of watch map is in Folder applewatch_mapping and Folder "applewatch_mapping WatchKit Extension". While applewatch_mapping contains all the code for iphone part of the app and "applewatch_mapping WatchKit Extension" contains all the watch part of the app.

Below I am going to list every single file, and it's purpose, and important methods.
# applewatch_mapping
## AppDelegate
 Main application delegate that acts as an entry point for every xcode ios application.
### func application
Sets up google map service and google places api for map to use.

## ViewController
Main view controller for direction search.

## SocialController
Not in use. Was an feature I wanted to implement but currently not in use.

## RunningForController
For Play mode feature, generate random route

### @IBAction func AddARoute
Called after the running for button is pressed. Does exactly generating an randon route and adding the route to the map.

## MapController
Most important file, control the map features and contains most logic in the app.

## Main.storyboard
Storyboard UI for user to look

## LaunchScreen.stroyboard
Show user the launchscreen

## LocationManagerController
Update when user location is changed. callback into location manager delegate.

## SessionController
Communication from watch to the phone and back

## mapTasksLib
Contains logic for making API web calls to google map to get directional JSON.

# applewatch_mapping WatchKit Extension

## WatchSessionController
The only file that matters in this watch implementation, contains watch communication to iphone and code that update the view.