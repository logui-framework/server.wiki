## How to get LogUI Server Up and Running <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

Are you interested in creating your own instance of LogUI server for your experiments and other interaction logging tasks? Great, we're thrilled that you are! This page will present to you everything you need to know to get an instance of LogUI server up and running.

### 1. Preamble and Required Software

One of the most important motivations behind designing LogUI server the way we did is *portability*. Setting up your environment by installing all kinds of software can be a nightmare, so by developing LogUI server in a *containerised environment*, we have taken 99% of the hassle of setting up out of the equation for you. You can thank us later.

As we're using a containerised architecture, you'll need to make sure that you have [*Docker*](https://www.docker.com/) installed on the computer you're going to host LogUI server on. You'll also need to make sure you have a TCP port exposed on that computer to your private network (if you are running things internally at your institution) or to the wider Internet if you are going to be crowdsourcing participants, for example. Ideally, you'll have TCP port 80 free *(we haven't implemented HTTPS/WSS functionality yet)* &mdash; but any port will do.

We developed LogUI server using version `19.03` of Docker. This version or greater should work fine; any version of Docker below `19.03` may not have all the required functionality. These have not been tested by us; use any older version of Docker at your own risk and expect issues. If you don't have Docker, you can [follow the instructions on the Docker website](https://docs.docker.com/get-docker/) to download and install it for your platform.

In addition to Docker, you'll also need `docker-compose`. `docker-compose` is a helper that deals with the orchestration and management of the containers that LogUI server is comprised of. Instead of you having to create a proxy container and worker container, `docker-compose` handles all of this for you in one go. If you have Docker Desktop for Windows or macOS, you'll already have `docker-compose` installed. On a Linux distribution, you may need to install it separately &mdash; again, [look at the Docker website](https://docs.docker.com/compose/install/) for instructions on how to do this. We require that you have at least version `1.18.0` of `docker-compose` installed; any version that supports a compile file of version `3.0` should work fine.

You'll also require `git` to be installed on your system to clone the LogUI server repository, unless you download the code directly from the GitHub website.

To summarise, make sure you have the following software installed.

* Docker, at least version `19.03`.
* `docker-compose`, at least version `1.18.0`.
* Git (if cloning the repository).

### 2. Cloning the Repository

Once you've confirmed that everything is installed, you can download the code for LogUI server. Find somewhere on your filesystem where you'd like the code to live, and then use `git` to clone the repository.

`git clone https://github.com/logui-framework/server`

This creates a `server` directory with the LogUI server code. If you want something a bit more descriptive for a directory name, try the following `git clone` command instead.

`git clone https://github.com/logui-framework/server logui-server`

This clones the LogUI server code into a `logui-server` directory. It doesn't matter what name you provide for this directory.

Alternatively, if you don't want to use `git`, then just go to GitHub and download the code at [`https://github.com/logui-framework/server/`](https://github.com/logui-framework/server/). Click the green `Code` button, and then the `Download ZIP` link. Extract the ZIP file and place the `server-main` directory wherever you want it to live. Of course, you can also rename this directory to something more descriptive if you like.




### 3. Preparing the Environment

Once cloned, you can then change into the `server` directory. If you cloned it to a different directory, change to that instead. This directory is hereafter referred to as the *root directory*.

From there, you should first run the `create_env.sh` script. This takes the template `.env.example` file in the root directory, and creates a `.env` file in the root directory, containing a secret key (a pseudo-randomly generated string), amongst other settings that LogUI server uses.

`cd scripts`

`./create_env.sh`

`cd ..`

You can then open the `.env` file to check the contents are correct. You may not see it in your file browser &mdash; try `nano .env`.

There's a number of settings you can tweak in this file. The first is `PROXY_LISTEN_ON`, which specifies the port number that the LogUI server proxy should be listening on. This is essentially the TCP port that is exposed by Docker that allows access to the LogUI HTTP and WebSocket servers. The standard port for this would be `80`; port `8000` is used by default in this file. Next, check that the `DOCKER_HOSTNAME` setting is correct. It should be set to the hostname of your system. If this setting is wrong, you'll get an error message when you try to connect to the LogUI server application. The `SECRET_KEY` is generated automatically for you, and is used for encryption of authentication tokens, for example. This should be unique to your deployment, and you **should not share this key with others, nor should you commit this key to a public repository.** Finally, the `DATABASE_PASSWORD` is used as the password for the Postgres and MongoDB instances. You can change this password to whatever you wish. The eight-character password is again randomly generated by the `create_env.sh` script.

> Run this script only when you are setting up LogUI server. If you run this script again after starting up LogUI server, the secret key won't match, and you'll find that authentication will never succeed. **This key must not change.**

### 4. Building and Pulling the Docker Images

`$ docker-compose -p logui build`

This builds all of the containers necessary for LogUI server to function.
Depending on your computer, it should take somewhere between 5 and 10 minutes to do this.

You then should pull prebuilt Docker images from the Docker registry (for services like MongoDB and Postgres). Do this with the command

`$ docker-compose -p logui pull`

In total, both these commands will download around 400MB of images to your disk.

### 5. Run LogUI Server

Start the LogUI server with the following command.

`$ docker-compose -p logui up`

This will start the images.
Note that here, the LogUI server HTTP worker will compile the control app. This will take about 10-15 seconds to do. You will see the following line in the output when this process is complete.

`LogUI HTTP server is running`

This should come from the container `http-worker_1`, which is responsible for serving the LogUI server control application.

Once you see this message, navigate to the address where you have configured LogUI to run (e.g., `http://localhost:8000`) in your favourite browser. If you see the LogUI control app, you are almost there!

### 6. Create a User Account

In another terminal, run the `create_user.sh` script. Only do this when LogUI server is running; it will fail otherwise.

`cd scripts`

`./create_user.sh david`

If you want to create an account with name `david`. Enter an e-mail address (just push ENTER to skip), and type a password. Repeat the password. If you are prompted that the password is common, you can either push `n` to try a different one, or just accept what you have typed with `y`.

### 7. Login

You can then login to the LogUI server control application with the details you supplied at step 6.

### 8. Stopping LogUI Server

When you want to bring LogUI server down, you should use `docker-compose` to do so.

`docker-compose -p logui down`

This will shut down all containers, but it will not remove your data in the database volumes, nor will it remove built images. You can start LogUI server again from this state again at a later stage, as in step 5, with the command

`docker-compose -p logui up`