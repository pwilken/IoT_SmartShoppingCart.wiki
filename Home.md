Welcome to the IoT_SmartShoppingCart wiki!

# Create image from dockerfile
docker build -t smartcart .

# Run docker image
docker run -d --name smartcart -p 1433:1433 -e ACCEPT_EULA=Y -e 'SA_PASSWORD=IoT20172018' smartcart