Make sure you have `docker` and `docker compose` installed
clone the repo.
`git clone https://github.com/Trshant/tika_docker`  

then `cd` inside the cloned folder and run the command `docker --debug build -t tikka_learn . --no-cache`  

once the entire thing finishes building, use the command `docker run -p 9998:9998 -d tikka_learn /bin/bash -c "sleep infinity"`

