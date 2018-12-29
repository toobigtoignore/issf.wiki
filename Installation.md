## Dependencies

- git
- docker + docker-compose

## Cloning

`git clone https://github.com/toobigtoignore/issf`

## Docker

### Install Docker

Install docker using the [official docs](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce)
as well as docker-compose using the [official docs.](https://docs.docker.com/compose/install/)

### Additional Docker Configuration

On Linux you may need to issue the following commands:

`sudo groupadd docker`

`sudo usermod -aG docker $USER`

Then, you may want/need to set the Docker service to automatically run on boot.

`sudo systemctl enable docker`

Then make sure you reboot for these changes to take effect!

Also consider installing the [command completion](https://docs.docker.com/compose/completion/) for bash or zsh.

## Running the code

1. Copy the sample environment variable file by running `cp issf_prod/.env.dist issf_prod/.env`
2. Download and run the containers by running `docker-compose up -d`
3. Run `./scripts/postgres_setup.sh` to populate the database with sample data

## Troubleshooting

### Docker freezes when pulling an image

- Try restarting your machine / VM and docker
- Uninstall and reinstall docker
- **If in a VM, try changing your network adapter from NAT to Bridged Adapter**