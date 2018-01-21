Welcome to the IoT_SmartShoppingCart wiki!

# Create image from dockerfile
docker build -t wpfiot .

# Run docker image
docker run -d --name wpfiot -p 1433:1433 -e ACCEPT_EULA=Y -e MYSQL_ROOT_PASSWORD=IoT20172018 wpfiot