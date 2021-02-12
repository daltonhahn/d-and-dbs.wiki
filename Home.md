Welcome to the d-and-dbs wiki!

[Docker Creation](docker)

## Running App in Docker for Development
* `docker run --name <cont_name> -p 5000:5000 -it danddbs`
* Within the container, execute:
  * `cd ~/hello-world && ./run.sh`
* Display is now available on main host at `localhost:5000`
* Exit docker container to kill container and stop webapp