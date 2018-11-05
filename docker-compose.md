## Hosts 

### [extra_hosts](https://docs.docker.com/compose/compose-file/#extra_hosts )

Add hostname mappings.

```
extra_hosts:
 - "somehost:162.242.195.82"
 - "otherhost:50.31.209.229"
```

An entry with the ip address and hostname **is created in /etc/hosts inside containers** for this service, e.g:

```
162.242.195.82  somehost
50.31.209.229   otherhost
```

Example:

```
services:
  foo:
    image: "foo/bar"
    hostname: zalenium
    tty: true
    ports:
      - 4444:4444
    extra_hosts:
      - "admin.foo.local:127.0.0.1"
```

### [aliases](https://docs.docker.com/compose/compose-file/#aliases)

Aliases (alternative hostnames) for this service on the network. Other containers on the same network can use either the service name or this alias to connect to one of the service’s containers.


## Troubleshooting 

Getting error...

`docker-compose build <project>`
`Building <project>`
`ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?`
`If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.`

Try: 

`sudo chmod 755 <possible offending files>`

If that doesn't work, see other answers at [StackOverflow](https://github.com/docker/compose/issues/4181).