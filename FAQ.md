# FAQ
* Can I watch streams directly from Piparr?
  * No, Plex or Jellyfin must be installed to view the streams.


# Known Limitations
* Plex can't play a certain stream! What's going on?
  * Plex currently only supports H264 (AVC) streams. Trying to pass in a segmented mpeg-ts HLS/M3U stream will fail, this is on Plex's side. Eventually, I plan on trying to tackle this issue by implementing a mpeg-ts to H264 (AVC) converter.
* EPG does not show up on the WebUI at all, how come?
  * EPG files can get very large, mine is 600mb. Imagine having to send a 600mb payload to the client every time you load the EPG page.