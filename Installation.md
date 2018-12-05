## Dependencies
- git
- docker + docker-compose

## Cloning:
`git clone https://github.com/toobigtoignore/issf`

## Configuring docker:

For linux, make sure you add yourself to the docker group:

`sudo groupadd docker`

`sudo usermod -aG docker $USER`

Then, set the Docker service to automatically run on boot.

`sudo systemctl enable docker`

Then make sure you reboot for these changes to take effect!

## Running the code:

Do this by running `./first_run.sh` followed by `docker-compose up`