## Streams and Channels
The overall design of Piparr allows you to define channels that are independent of stream providers, meaning a channel can source from multiple streams. If one provider goes down or is at its max connection limit, Piparr will automatically switch to the next stream provider.

## Stream Providers
I do not make any recommendations on which TV streaming provider to use, however a quick Google search will usually provide you with some good information on who to choose. There are some important thing to note when choosing a provider:

* Simulcast/concurrent connections limit
* HLS/M3U provided access URL (direct .apk or web client TV providers are not supported)
* EPG provided access URL (optional but makes for a better experience)
* Streaming format and codec, M3U/HLS and Direct H264 (AVC) are supported