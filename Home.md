# Welcome to the RAP wiki!

## how to reach RAP

once installed
edit config/config.json to change MPD port and host.
start the server
forever bin/www
It will  listen to the 3000 port.

Point your browser to your IP and port
http://localhost:3000

you should see something like this:

![main screen](https://github.com/asnicool/RAP/blob/master/rap.png?raw=true)

On an iThing, you can bookmark the page to have it almost look like an app.

## everyday usage
You probably will guess how this works, nothing fancy.

The navbar is on top, and does not collapse on smaller devices (on purpose). You can list your albums or artists, change volume and playback order.

click on the top title to come to the random/search page.

Search:
enter a text in the search field to search for title/artist/date/genre in your db

Album details:
click on an album to see details and add it to the playlist.
Note: in the artist page, you can select individual tracks to add, click on the titles to select them in the order you want. If none is selected the full album is selected.
* Play>replaces the full playlist immediately
* Play next: inserts after the current song
* enqueue: add to the end of the playlist

To see the playlist details, click on the small caption in the lower right corner showing the current playing album.
As of today, the playlist can't be edited.
you can see the progress in the playlist at all times looking at the dashes just on top of the current album/artist in the bottom area.

That's it.