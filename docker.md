### Process
* Create a base container
* Modify base container
* Create image from container
  * `docker commit <container_name>`
* Add tags
  * `docker tag <image_ID> <docker_tags>`

***
***
### Install
* `docker run --name danddbs -it ubuntu:latest`
* `apt-get update`
* `apt-get install vim python3 wget curl python3-distutils python3-apt git mysql-server -y`
* `curl -fsSL https://deb.nodesource.com/setup_15.x | bash -`
* `apt-get install nodejs -y`
* `wget https://bootstrap.pypa.io/get-pip.py`
* `python3 get-pip.py`
* `rm get-pip.py`
* `pip install flask python-dotenv requests`
* `npm install -g yarn`
* `yarn add @material-ui/core`
* `yarn add react-markdown`
* `yarn add remark-gfm`
* `cd ~ && git clone https://github.com/daltonhahn/d-and-dbs.git`
* `cd d-and-dbs/webapp && rm package-lock.json`
* `npm install`
* `mysql -u root`
  * `CREATE DATABASE danddbs;`
  * `USE DATABASE danddbs;`
* Run setup script
* Populate tables with scraped info from CSV files

* Create clean script to dump all tables and go back to original MySQL install



