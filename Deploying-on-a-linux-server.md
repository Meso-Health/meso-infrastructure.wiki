# Deploying on a linux server

## Provisioning

The following provisioning procedure defines the steps for installing all the dependencies required to run the Meso platform on a base install of Ubuntu 18.04. The following steps only have to be run once during the initial provisioning of a server.

### Installing Docker

```bash
# Update package database
sudo apt update
# Install prerequisites packages for installing docker
sudo apt install apt-transport-https ca-certificates curl software-properties-common
# Add GPG key for official Docker repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
# Add Docker repository to APT sources
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
# Update package database using newly added Docker repository
sudo apt update
# Make sure docker installation is from Docker repository and not the default
# Ubuntu repository
apt-cache policy docker-ce
# Install docker
sudo apt install docker-ce
```

### Setup user permissions to run Docker

After installing docker, it can only be run by the root user or by a user in the docker group. To avoid having to run docker using sudo, add the current user to the docker group. These commands assume the user is logged into the Linux user account responsible for managing the platform on the server.

```bash
# Adds current user to the docker group
sudo usermod -aG docker ${USER}
# Apply the new group membership
sudo su - ${USER}
```

### Configure server for running the Meso platform via Docker

The step for logging into Docker hub is only required if you are using Docker hub to host the platform container images. If you do not use Docker hub, you will have to manually transfer Docker images to the production server.

```bash
# Install docker-compose 
sudo apt install docker-compose
# Install necessary packages for interacting with Docker cloud
sudo apt install gnupg2 pass
# Log into Docker hub using your credentials for https://hub.docker.com
docker login
```

### Install the Nginx web server

```bash
# Install nginx from the Ubuntu repository
sudo apt-get install nginx
```

## Deployment

### Configuring Docker compose

```bash
# Configuring Docker compose only requires downloading the config file
# Download the file by cloning the meso-infrastructure repository
git clone https://github.com/Meso-Health/meso-infrastructure
```

### Serving the web application static assets

The Meso web application is served as static HTML, CSS and javascript files. The static web assets are served directly by the Nginx web server. Deploying and updating the web application only requires updating the web assets as described in the web application deployment document.

### Nginx web server configuration

The Nginx web server configuration is defined in a single file located in /etc/nginx/sites-enabled.

```bash
# Copy the Nginx configuration from the meso-infrastructure repo to an Nginx config file.
cp /config/production.conf /etc/nginx/sites-enabled/nginx.conf

# Reload the web server to reflect the updated settings
# This command should be run anytime the configuration file is updated
sudo systemctl reload nginx
```

### Running the platform

```bash
# Change directory to where docker-compose.yml file is located
cd ./path/to/docker-compose.yml
# Starts the containers using docker-compose
docker-compose up -d
```

### Deploying platform updates

```bash
# Stop the Rails application
docker-compose stop app

# Update the docker-compose.yml file to point to the new release version
# This can be done by updating the yml file directly, or pulling the
# updated version from the git repository

# Run migrations (only required if the release includes new migrations)
docker-compose exec app rake db:migrate

# Restart the Rails application
docker-compose up -d app
```

## Monitoring and logging

### View which Docker processes that are currently running
```bash
docker ps
```

### View logs for a specific Docker container

```bash
# Output the logs for a given container
# Replace <container-id> with the container ID returned in the previous step
docker logs -f <container-id>
```

### View Nginx logs

```bash
# Tails the Nginx access logs
tail -f /var/log/nginx/access.log

# Tails the Nginx error logs
tail -f /var/log/nginx/error.log
```
