# Welcome to the Piparr wiki!

## Intro
Piparr is a stream ingress server that stands in the middle of your media server (Plex/Jellyfin) and your live TV service providers. 


## Setup Guide
The recommended way to setup is to use Docker, however it is possible to also run by using Node.js (18+) directly.

1. [Install Docker on your system: https://docs.docker.com/get-started/get-docker/](https://docs.docker.com/get-started/get-docker/)
2. Pull the Docker image: `docker pull ghcr.io/domkalan/piparr:latest`
3. Runt the Docker image: `docker run -d --name piparr --restart always -v /opt/piparr-data:/app/data -p 34400:34400 ghcr.io/domkalan/piparr:latest`
4. From a web browser, open and configure Piparr running at port `:34400` on your docker machine.
5. Input your stream provider information into the streams page.
6. Input your epg provider information into the epg page.
7. Allow time to pass for the next sync event or restart the docker container by running: `docker restart piparr`
8. Create your first channel on the channels page.
9. Click edit on the newly created channel, select a stream provider and stream source for the channel and click save.
10. Provide Plex/Jellyfin with the address to your server, should look something like: `192.168.x.x:34400`

