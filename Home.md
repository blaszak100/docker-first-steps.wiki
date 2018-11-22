Welcome to the docker-first-steps wiki!

Setting up to run Docker for Mac
1. Check is Toolbox DOCKER env (environment variables) are set:

`env | grep DOCKER`

If no output - you are ready to use Docker for Mac. 
In other way use unset command:

`unset DOCKER_TLS_VERIFY`  
`unset DOCKER_CERT_PATH`   
`unset DOCKER_MACHINE_NAME`   
`unset DOCKER_HOST`   

After that `env | grep DOCKER` should return no output
