# Happy Places

An Android app in Kotlin for saving the places you have been: a photo, a description and the spot on the map.

## What it does

- Add a place: pick the location on a map, give it a title, a description and a date, and attach a photo from the camera or the gallery.
- See every saved place in a list with its photo.
- Open a place to read the details, update it or delete it.
- Everything is stored on the device, so it works offline.

## How it is built

- Kotlin, one activity per screen: MainActivity, AddHappyPlaceActivity, HappyPlaceDetailActivity and MapActivity.
- Storage is a local SQLite database through `DatabaseHandler`, a `SQLiteOpenHelper` with add, list, update and delete.
- Location comes from the fused location provider, and `GetAddressFromLatLng` turns coordinates into an address for the record.
- Photos are copied into the app's own storage with a `ContextWrapper`, so the list still loads them if the original file moves.
- Camera, storage and location permissions are requested at runtime, with a dialog explaining why.

## Running it

Open the project in Android Studio, let Gradle sync, and run on a device or emulator. The map screen needs Google Play services, so use an image that has them.
