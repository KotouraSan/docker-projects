docker build --network=host -t frontend-app .

docker build --network=host -t backend-app .

docker run --name mongodb -v data:/data/db -d --network full-app -e MONGO_INITDB_ROOT_USERNAME=1133 -e MONGO_INITDB_ROOT_PASSWORD=1133 --rm mongo

docker run --name backend-app -d --rm -p 80:80 --network full-app backend-app

docker run --name frontend-app -d --rm -p 3000:3000 --network full-app frontend-app:latest
