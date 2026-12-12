# devops-test
1  docker ps
    2  curl http://localhost:8080
    3  docker network create mynetwork
    4  docker network ls
    5  docker volume create myvolume
    6  docker volume ls
    7  sudo docker run -dit --name container1 --network mynetwork ubuntu:latest
    8  sudo docker run -dit --name container2 --network mynetwork ubuntu:latest
    9  sudo docker ps
   10  sudo docker exec container1 bash -c "apt update && apt install iputils-ping -y"
   11  docker exec container1 ping -c 4 container2
   12  docker run -dit --name volume-test -v myvolume:/data ubuntu:latest
   13  docker exec volume-test bash -c "echo 'docker volume persistence test' > /data/test.txt"
   14  docker exec volume-test cat /data/test.txt
   15  sudo docker rm -f volume-test
   16  sudo docker run --rm -v myvolume:/data ubuntu:latest cat /data/test.txt
   17  mkdir docker-3tier-project
   18  cd docker-3tier-project
   19  pwd
   20  mkdir backend frontend
   21  cd backend
   22  nano package.json
   23  nano app.js
   24  nano dockerfile
   25  cd ../frontend
   26  nano index.html
   27  nano nginx.conf
   28  cd ..
   29  nano compose.yaml
   30  sudo docker compose up -d --build
   31  docker compose up -d --build
   32  docker --version
   33  docker compose version
   34  apt update
   35  apt install docker-compose-plugin -y
   36  apt install docker-compose -y
   37  docker compose version
   38  docker compose up -d --build
   39  sudo docker compose ps
   40  sudo docker compose logs
   41  curl http://localhost:8080/api/health
   42  docker exec frontend cat /etc/nginx/conf.d/default.conf
   43  docker ps -a
   44  docker compose logs frontend
   45  docker compose logs backend
   46  docker exec frontend cat /etc/nginx/conf.d/default.conf
   47  docker ps -a
   48  docker compose logs frontend
   49  docker stop student-web
   50  docker rm student-web
   51  docker compose up -d
   52  docker ps
   53  docker compose up -d frontend
   54  docker compose logs frontend
   55  docker compose ps -a
   56  docker compose logs frontend
   57  docker network ls
   58  cat compose.yaml
   59  docker inspect backend --format '{{json .NetworkSettings.Networks}}'
   60  docker compose up -d --force-recreate frontend
   61  docker compose ps
   62  docker compose logs frontend
   63  curl http://localhost:8080/api/health
   64  docker exec -it database mysql -uroot -proot123
   65  docker compose restart backend
   66  curl http://localhost:8080/api/health
   67  cd .
   68  cd ..
   69  history
