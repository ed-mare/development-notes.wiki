

# Links

- https://docs.docker.com/engine/reference/builder/.

# Best Practices

- Should be ephemeral - easy to destroy and setup a replacement.
- Use .dockerignore file to keep junk and sensitive data (i.e., git files) out of
the image. Keep the image as small as possible.
- Only install what you need to run the app and no more.
- Each container should have one concern.
- Minimize layers (and size) by running multiple RUN commands on the same line
and sort them:

```shell
RUN apt-get update && apt-get install -y \
  bzr \
  cvs \
  git \
  mercurial \
  subversion
```

- Build cache - `ADD` and `COPY` instructions, the contents of the file(s) in the image are examined and a
checksum is calculated for each file. If it finds a difference, the cache is bust from that command
on. NOTE: `RUN apt-get -y update` will not be examined to determine if a cache hit exists, just the
string itself (build with --no-cache=true to bust the cache).

# Commands

```shell
# Validate
docker-compose -f <docker compose file> config

# Shows layers and sizes
docker history <image>
# docker history rails-5-1-react-hybrid:prod
# IMAGE               CREATED              CREATED BY                                      SIZE                COMMENT
# 38019d0be4dd        49 seconds ago       /bin/sh -c apt-get clean && rm -rf /var/li...   0B                  
# 488a4dac37d1        50 seconds ago       /bin/sh -c #(nop) ADD file:143dea915023eb5...   700B                
# e54e32da1308        50 seconds ago       /bin/sh -c #(nop) ADD file:23493dda086d320...   3.3kB               
# f54b9af60290        50 seconds ago       /bin/sh -c node node_modules/webpack/bin/w...   28.8MB              
# e3c2ab384192        About a minute ago   /bin/sh -c #(nop) ADD dir:de3c7a2e7843a7a1...   25.9MB   
```

# Build

- https://docs.docker.com/engine/reference/commandline/build/

The files can be specified with PATH, URL or git URL

```shell
# Build from PATH
 docker build .

# Build from GIT, branch container
docker build https://github.com/docker/rootfs.git#container:docker

# Pass a specific Dockerfile and specify a tag rails-5-1-react-hybrid:prod
docker build -f Dockerfile.prod -t rails-5-1-react-hybrid:prod .
```

### FROM

A valid Dockerfile must start with a `FROM` instruction. The `FROM` instruction initializes a new build stage
and sets the Base Image for subsequent instructions.  

```shell
FROM <image>[@<digest>] [AS <name>]

# i.e.,
FROM ruby:2.3.3
```

### LABEL

The LABEL instruction adds metadata to an image. A LABEL is a key-value pair. To include spaces
within a LABEL value, use quotes and backslashes as you would in command-line parsing. It
shows up in docker inspect:

```shell
LABEL maintainer="foo@bar.com"
LABEL version="1.2"
LABEL description="It does nothing."
```

```json
"Labels": {
    "maintainer": "foo@bar.com",
    "version": "1.2",
    "description": "It does nothing."
}
```

### ENV

The ENV instruction sets the environment variable <key> to the value <value>. This value will be in the environment of all "descendant" Dockerfile commands and can be replaced inline in many as well. Environment variables are notated in the Dockerfile either with $variable_name or ${variable_name}.

The environment variables set using ENV will persist when a container is run from the resulting image. You can view the values using docker inspect, and **change them using docker run --env <key>=<value>**.

```shell
ENV GEM_HOME /home/gems/mygem
RUN mkdir -p $GEM_HOME
```

### USER

The USER instruction sets the user name (or UID) and optionally the user group (or GID) to use when running the image and for any RUN, CMD and ENTRYPOINT instructions that follow it in the Dockerfile.

Defaults to root. **Warning**: When the user does doesn’t have a primary group then the image (or the next instructions) will be run with the **root** group.

```shell
USER <user>[:<group>] or
USER <UID>[:<GID>]

# Used in Phusion Passenger docker images.
USER app:app
```

### ARG

The ARG instruction defines a variable that users can pass at build-time to the builder with the docker build command using the --build-arg <varname>=<value> flag.

```shell
ARG <name>[=<default value>]
```

### RUN

RUN has 2 forms:

- RUN <command> (shell form, the command is run in a shell, which by default is /bin/sh -c on Linux)
- RUN ["executable", "param1", "param2"] (exec form - no shell processing)

Examples:

```shell
# In shell form, use a \ (backslash) to continue a single RUN instruction onto the next line

RUN /bin/bash -c 'source $HOME/.bashrc; \
echo $HOME'

# This is the same, must use double quotes! (JSON)
RUN ["/bin/bash", "-c", "source $HOME/.bashrc; echo $HOME"]
```

### ADD

The ADD instruction copies new **files**, **directories** or **remote file URLs** from <src> and adds them to the
filesystem of the image at the path <dest>.

```shell
ADD [--chown=<user>:<group>] <src>... <dest>

# add one ore more files...
ADD file1.txt file2.txt file3.txt ./home/scripts

# or wildcards can be used...
ADD file*.txt ./home/scripts

# copy contents of folder to image folder -- use trailing slash!
ADD my_folder /usr/local/

# copy folder to image folder
ADD my_folder /usr/local

# or unpack files from tar into directory... **NOTE: dir must end with a
# slash or the tar file will be copied into the directory
ADD https://github.com/dotcloud/docker/archive/master.tar.gz /root/
```
### COPY

Same as 'ADD', but without the tar and remote URL handling. Best practices recommend
using COPY when adding files from host to image. Use ADD for copying remote urls or
unpacking tar files (avoid unexepected surprises).

```shell
COPY [--chown=<user>:<group>] <src>... <dest>

# copy one ore more files...
COPY file1.txt file2.txt file3.txt ./home/scripts

# or wildcards can be used...
COPY file*.txt ./home/scripts

# copy contents of folder to image folder -- use trailing slash!
COPY my_folder /usr/local/

# copy folder to image folder
ADD my_folder /usr/local
```

### EXPOSE

The EXPOSE instruction informs Docker that the container listens on the specified network ports at runtime.

It does not actually publish the port. It acts as documentation between the person who builds the image
and the person who runs the container, about which ports are intended to be published.

```shell
# DON'T expose the private and public mapping
EXPOSE 80:8080

# DO private only - let public be specified in run command -p 80:8080
EXPOSE 8080
```

To actually publish the port when running the container, use the -p flag on docker run to publish:

```shell
docker run -p 80:80 <image> <cmd>
```

### CMD AND ENTRYPOINT

These commands appear to be the same but the first appends /bin/sh -c to your command.

```shell
# shell form - is the same as /bin/sh -c /bin/echo
CMD /bin/echo
# exec form - runs the command directly - recommended way
CMD ["/bin/echo"]
```

### ENTRYPOINT

ENTRYPOINT makes your application behave like a binary. You can pass arguments to the
ENTRYPOINT during docker run and, unlike CMD, not worry about it being overwritten.

Docker has a default entrypoint which is `/bin/sh -c` but does not have a default command. When you
run the following command, `docker run -i -t ubuntu bash`, what gets executed is `/bin/sh -c bash`.

To customize the entrypoint, you can:

(1) specify [ENTRYPOINT](https://docs.docker.com/engine/reference/builder/#entrypoint) in a
Dockerfile:

```shell
ENTRYPOINT ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
```

(2) specify `--entrypoint` flag in docker run command:

```shell
docker run -it --entrypoint /bin/bash example/redis -c ls -l
```

**NOTE** Only the last ENTRYPOINT instruction in the Dockerfile will have an effect.

##### Use Exec Form

Use the exec form because:

1. The shell form prevents any CMD or run command line arguments from being used.

2. Shell form starts as a subcommand of /bin/sh -c which does not pass signals. This means that the
executable will not be the container’s PID 1 - and will not receive Unix signals - so your
executable will not receive a SIGTERM from docker stop <container>.

3. You can use the exec form of ENTRYPOINT to set default commands and arguments
and then use either form of CMD to set additional defaults that are more likely to
be changed. Some use --help as the argument which forces users to specify args for
starting, say, the apache server.

```shell
FROM ubuntu
ENTRYPOINT ["ls", "-l"]
CMD ["-h"]

# docker run entrypoint-test
# ls -l -h is called if no args specified"
# total 64K
# drwxr-xr-x   2 root root 4.0K Dec  1 21:53 bin
# drwxr-xr-x   2 root root 4.0K Apr 12  2016 boot
# drwxr-xr-x   5 root root  340 Jan 15 21:38 dev

# overriding args with CMD...

# docker run entrypoint-test -H
# ls -l -H is called
# total 64
# drwxr-xr-x   2 root root 4096 Dec  1 21:53 bin
# drwxr-xr-x   2 root root 4096 Apr 12  2016 boot
# drwxr-xr-x   5 root root  340 Jan 15 21:38 dev
```

If the image is managing multiple executables that need to be shutdown, then you may need
to ensure that the ENTRYPOINT script receives the Unix signals and passes them on to the other
processes.

```shell
# script foo.sh
trap "echo TRAPed signal" HUP INT QUIT TERM

# start service in background here
/usr/sbin/apachectl start

echo "[hit enter key to exit] or run 'docker stop <container>'"
read

# stop service and clean up here
echo "stopping apache"
/usr/sbin/apachectl stop

echo "exited $0"
```

### CMD

There can only be one CMD instruction in a Dockerfile. If you list more than one CMD then
only the last CMD will take effect.

The main purpose of a CMD is to provide defaults for an executing container. These
defaults can include an executable, or they can omit the executable, in which case you must
specify an `ENTRYPOINT` instruction as well.

```shell
FROM ubuntu
CMD ["ls", "-l"]

# docker run entrypoint-test
# ls -l is called if no args specified
# total 64
# drwxr-xr-x   2 root root 4096 Dec  1 21:53 bin
# drwxr-xr-x   2 root root 4096 Apr 12  2016 boot
# drwxr-xr-x   5 root root  340 Jan 15 22:04 dev


# overriding args means you specify everything, so
# you could technically replace even the executable
# ...docker run entrypointex df -h

# docker run entrypoint-test ls -lh
# total 64
# drwxr-xr-x   2 root root 4096 Dec  1 21:53 bin
# drwxr-xr-x   2 root root 4096 Apr 12  2016 boot
# drwxr-xr-x   5 root root  340 Jan 15 21:38 dev
```

### .dockerignore

Be sure to ignore un-needed files or files with secrets.

```shell
{ term }
term:
'*' matches any sequence of non-Separator characters
'?' matches any single non-Separator character
'[' [ '^' ] { character-range } ']'
character class (must be non-empty)
c matches character c (c != '*', '?', '\\', '[')
'\\' c matches character c

character-range:
c matches character c (c != '\\', '-', ']')
'\\' c matches character c
lo '-' hi matches character c for lo &lt;= c &lt;= hi

additions:
'**' matches any number of directories (including zero)
'!' lines starting with ! (exclamation mark) can be used to make exceptions to exclusions
'#' lines starting with this character are ignored: use it for comments
```

Example:

```shell
.git*
log/*
tmp/*
doc/*
Dockerfile*
docker-compose*
README.rdoc
.env

# Ignore these only in development.
node_modules/*
public/assets/**/*

tags
gems.tags
erl_crash.dump
public/erl_crash.dump
# reports/*
rails_best_practices_output.html
```

# Troubleshooting

#### RUN, ADD, COPY Each Start New Shell

Each RUN, ADD, COPY instruction essentially starts a new shell in a new container and executes a command.

```shell
1 RUN /bin/bash -c "source /usr/local/rvm/scripts/rvm"
2 RUN gem install rails
```
So instead of the above:

```shell
RUN /bin/bash -c "source /usr/local/rvm/scripts/rvm" && gem install rails
```

#### Nginx is using the wrong version of a gem (in development Dockerfile)

Recreate the Gemfile.lock. Also do this each time you add a new gem to Gemfile.

```shell
# i.e.,
mv Gemfile.lock Gemfile.lock.old

# make the new Gemfile on the host machine so it can be checked in
docker-compose -f docker-compose-dev.yml run --rm web /bin/bash
bundle install

# let the image install the gems so the server can see it
docker-compose -f docker-compose-dev.yml build
```