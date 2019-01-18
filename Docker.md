#### Helpful Links

- [Docker Overview](https://docs.docker.com/engine/docker-overview/#docker-architecture)
- [** AUFS file system](https://docs.docker.com/v17.09/engine/userguide/storagedriver/aufs-driver/)
- [Docker Container's Filesystem demystified](https://medium.com/@nagarwal/docker-containers-filesystem-demystified-b6ed8112a04a)
- [Volumes and Mounting Host Directories](https://www.digitalocean.com/community/tutorials/how-to-work-with-docker-data-volumes-on-ubuntu-14-04)

#### CLI

https://docs.docker.com/engine/reference/commandline/cli/

```shell
docker --help
Commands:
    attach    Attach to a running container
    build     Build an image from a Dockerfile
    commit    Create a new image from a containers changes
    cp        Copy files/folders between a container and the local filesystem
    create    Create a new container
    diff      Inspect changes on a containers filesystem
    events    Get real time events from the server
    exec      Run a command in a running container
    export    Export a containers filesystem as a tar archive
    history   Show the history of an image
    images    List images
    import    Import the contents from a tarball to create a filesystem image
    info      Display system-wide information
    inspect   Return low-level information on a container, image or task
    kill      Kill one or more running containers
    load      Load an image from a tar archive or STDIN
    login     Log in to a Docker registry.
    logout    Log out from a Docker registry.
    logs      Fetch the logs of a container
    network   Manage Docker networks
    node      Manage Docker Swarm nodes
    pause     Pause all processes within one or more containers
    port      List port mappings or a specific mapping for the container
    ps        List containers
    pull      Pull an image or a repository from a registry
    push      Push an image or a repository to a registry
    rename    Rename a container
    restart   Restart a container
    rm        Remove one or more containers
    rmi       Remove one or more images
    run       Run a command in a new container
    save      Save one or more images to a tar archive (streamed to STDOUT by default)
    search    Search the Docker Hub for images
    service   Manage Docker services
    start     Start one or more stopped containers
    stats     Display a live stream of container(s) resource usage statistics
    stop      Stop one or more running containers
    swarm     Manage Docker Swarm
    tag       Tag an image into a repository
    top       Display the running processes of a container
    unpause   Unpause all processes within one or more containers
    update    Update configuration of one or more containers
    version   Show the Docker version information
    volume    Manage Docker volumes
    wait      Block until a container stops, then print its exit code
```

#### Basic Commands

```shell
# Show all images.
docker images -a

# Show containers
docker ps # running
docker ps -a   # all containers
docker ps -a  -q  # all containers, (q = quite) only show numeric IDs

# Docker interactive shell in a running container
docker exec -it <container> /bin/bash

# Inspect a container that's not running.
docker run --rm -it --entrypoint=/bin/bash <name of image>

# Stats
docker stats --no-stream

# i.e.
CONTAINER           CPU %               MEM USAGE / LIMIT       MEM %               NET I/O               BLOCK I/O             PIDS
d807fae98e92        0.00%               159.7 MiB / 1.955 GiB   7.98%               40.18 kB / 174.4 kB   86.84 MB / 688.1 kB   0
e889858938d5        0.11%               8.812 MiB / 1.955 GiB   0.44%               11.77 kB / 648 B      2.712 MB / 0 B        0
8d78d4f84b82        0.00%               41.22 MiB / 1.955 GiB   2.06%               17.67 kB / 13.55 kB   27.69 MB / 1.028 MB   0

# Show top processes in container
docker top <container>

# i.e.
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                4735                4728                0                   Feb02               ?                   00:00:00            Passenger watchdog
root                4739                4735                0                   Feb02               ?                   00:00:00            Passenger core
nobody              4745                4735                0                   Feb02               ?                   00:00:00            Passenger ust-router
www-data            4756                4728                0                   Feb02               ?                   00:00:00            nginx: worker process
9999                5164                4670                0                   Feb02               ?                   00:00:00            Passenger RubyApp: /home/app/myapp/public

# Docker logs
docker logs <container name>
docker logs -f --tail <number of lines to show> <container name>

# Docker networks
docker network ls # list all on host
docker network inspect <network> # details on a specific network

# Diff a running container - new/modified files since started
docker diff <container>

# Docker volumes
docker volume inspect <name>  # inspect a volume

# i.e.
[
    {
        "Name": "testrailsdocker_postgres-db-volume",
        "Driver": "local",
        "Mountpoint": "/var/lib/docker/volumes/testrailsdocker_postgres-db-volume/_data",
        "Labels": null,
        "Scope": "local"
    }
]
# Stop all running containers
docker stop $(docker ps -q)
```

#### Debug

 - Good article about tools and limitations in containers: https://sysdig.com/blog/let-light-sysdig-adds-container-visibility/

```shell
# Copy any file from container onto your local machine
docker cp <container_id>:/path/to/useful/file /local-path

# Good for running or stopped container - do 'ps -a' to see the stopped container
docker logs <container name>

# Docker interactive shell for running container
docker exec -it <container> /bin/bash
docker exec -it --privileged <container> /bin/bash # to install strace and run strike -p

# Failed docker initialization
docker events  # Run the failed container, get the ID and inspect the logs
```

#### Creation

```shell
# VOLUMES

# create volume named datacontainer based off ubuntu image in the hosts /tmp directory
docker create -v /tmp --name datacontainer ubuntu
# Create ubuntu image and mount container in image,  anything written to /tmp directory in ubuntu container
# will get saved to the /tmp volume of our datacontainer
container.docker run --volumes-from datacontainer ubuntu

```

#### Cleanup Containers

```shell
# flags -q = --quiet (return only id) -f = --filter

# man docker ps
-f, --filter=[]
          Filter output based on these conditions:
          - exited=<int> an exit code of <int>
          - label=<key> or label=<key>=<value>
          - status=(created|restarting|running|paused|exited|dead)
          - name=<string> a containers name
          - id=<ID> a containers ID
          - before=(<container-name>|<container-id>)
          - since=(<container-name>|<container-id>)
          - ancestor=(<image-name>[:tag]|<image-id>| ⟨image@digest⟩) - containers created from an image or a descendant.
          - volume=(<volume-name>|<mount-point-destination>)
          - network=(<network-name>|<network-id>) - containers connected to the provided network

# Delete all stopped containers
docker rm $(docker ps -a -q)

# Delete stopped containers and filter by name (even partial name)
docker rm $(docker ps -a -q -f "name=<name here>")

i.e,
docker rm $(docker ps -a -q -f "name=reactexamples_web_run")
# it can be wildcarded...
docker rm $(docker ps -a -q -f "name=reactexamples_web_run* ")
# many partial names with or piped
docker rm $(docker ps -a -q -f "name=small|sleepy|cranky|suspicious|stoic|admiring")

# Delete exited containers
docker rm $(docker ps -q -f "status=exited")
```
#### Cleanup images

``` shell
# Delete dangling (unused/untagged <none>) images
docker rmi $(docker images -q -f "dangling=true")

# CAREFUL remove all images
docker rmi $(docker images -q)
```
#### Cleanup Volumes

``` shell
# Delete all dangling volumes
docker volume rm $(docker volume ls -qf dangling=true)

#### Truncate Logs

# Truncate all docker logs
sudo -i
truncate -s 0 /var/lib/docker/containers/*/*-json.log
```