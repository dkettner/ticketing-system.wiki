###
## Requirements
###

* Before starting the installation, make sure that you have [Docker](https://www.docker.com/) with [Docker Compose](https://docs.docker.com/compose/install/) installed on your hosting machine.
* It is recommended that you already know how to use Docker.
* You also should not be afraid to use a terminal.

<br>

###
## Quickstart guide
###

1. Download *docker-compose.yaml* from the [latest release](https://github.com/dkettner/ticketing-system/releases/tag/v0.2.0).
1. __CHANGE THE PASSWORDS__ in the downloaded compose file.
1. Open a terminal and navigate to the file.
1. Start the Ticketing System by running: `docker compose up -d`
1. After a few seconds the Ticketing System will be reachable in your browser: http://localhost:10000

<br>

###
## Customizing the installation
###

- changing the ports
- changing passwords
- make it accessible in the local network