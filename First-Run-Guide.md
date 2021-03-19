## How to get LogUI Server Up and Running <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

This is a step-by-step guide on how to start LogUI.

### 1. Required Software

As LogUI server is containerised, you'll need Docker installed on the computer you wish to host LogUI server on. Docker version `19` or higher is preferable; versions below this have not been tested with LogUI server.

In addition to this, you'll need `docker-compose` to deal with orchestration and management of the containers that LogUI server is comprised of. Version `1.18.0` or greater is recommended for LogUI server; any version supporting compose file version `3.0` is fine.

You'll also need `git` to be installed on your system to clone the repository (unless you use a browser).

### 2. Cloning the Repository

`git clone https://github.com/logui-framework/server`

### 3. Preparing the Environment

`cd scripts`
`./create_env.sh`
`cd ..`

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