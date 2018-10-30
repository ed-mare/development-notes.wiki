## Troubleshooting 

Getting error...

`docker-compose build <project>`
`Building <project>`
`ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?`
`If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.`

Try: 

`Running sudo chmod 755 -R . fixed my issue.`

If that doesn't work, see other answers at [StackOverflow](https://github.com/docker/compose/issues/4181).