# Personal website

This repo contains all of the code used to set up my website.

## Infrastructure

The server this website runs on is provisioned with Terraform, which now lives in its own repo: [cloud-infra](https://github.com/dominik-matic/cloud-infra) (`aws/`). That repo owns the instance, network, security group and Elastic IP; this repo only configures and deploys onto it.

## Configuration

I'm using Ansible for server configuration (and deployment). Even though there is currently only one type of server and only one instance of it running, I have laid the groundwork for my ansible configuration files to be easily scalable. All of those files can be found in the `ansible` folder.

The `ansible` folder contains code for three types of use cases. First one is for initializing the servers. Running `init.sh` runs ansible-playbook with `init.yml` configuration file, it initializes Amazon EC2 instances by logging into them using the private key of the AWS key pair provisioned with terraform, it installs updates, and creates and sets up the _ansible_ user which will be used for all future ansible logins. This may not be necessary, I could keep using the default AWS ec2-user, but were I to somehow acquire servers that weren't from AWS, things would get complicated, so I always like to create the _ansible_ user on every single machine I plan to configure with ansible. Creating the user also means creating an ssh key for this user; again, I did this with ssh-keygen.

The second use case is configuration. Running `ansible-playbook configure.yml` configures all servers to a desired configuration. All servers have a specific role, and all roles have their own configuration files. `configure.yml` updates the repository index of every server and then configures every role with its configuration file. So far, there is only one role, which is the `web_servers` role, and its configuration file is in the `ansible/roles/web_servers/tasks` folder. Currently, `web_servers` are configured to have cron, Docker, and certbot installed and running.

The third use case is deployment! Running `ansible-playbook deploy.yml` logs into all machines of the `web_servers` role, updates the docker-compose.yml and nginx.conf, and runs docker compose up (after downloading the latest images). I usually don't run this by itself, since it is automatically ran as a part of my little CI/CD pipeline I set up here with GitHub actions.

## CI/CD

Every time a change is made in the `app` folder of the repo and pushed, the docker image gets automatically built, pushed to my dockerhub repo and then deployed on the server by running`ansible-playbook deploy.yml`. This is all done using GitHub actions, and, of course, the workflow for this can be found in the `.github/workflows` folder.

## The website

I'm not a front-end guy, so I try to keep it as simple as I can, but then again, I don't want it looking awful. The webpage is mostly basic HTML, some Bootstrap so it looks decent, and a little bit of javascript. All served to you by a simple node.js server.

This is all contained in the `app` folder which also contains the `Dockerfile` (and `.dockerignore`) used to build the docker image that runs the server. This image is used in a `docker-compose` setup along with an `nginx` container, which acts as a reverse proxy. The `nginx` container handles HTTPS redirection, SSL termination, and routing requests to the node.js server behind it.


## TODO

### Add more features to the web server

Maybe a page/section with my projects, my CV, etc.
