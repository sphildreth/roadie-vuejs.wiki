Welcome to the roadie-vuejs wiki!

roadie-vuejs is a web application to run against the [roadie-dotnetcore](https://github.com/sphildreth/roadie-dotnetcore) API. 

Simple steps to getting roadie-vuejs up and running:
* Install Nginx or some other web server.
* Clone this repository.
* Modify .env.production file
* * VUE_APP_API_URL is the URL to your [roadie-dotnetcore](https://github.com/sphildreth/roadie-dotnetcore) instance (see [here](https://github.com/sphildreth/roadie-dotnetcore/wiki) for setup directions).
* * VUE_APP_APP_NAME is the name of your Roadie instance.
* Run npm install and build
* * npm install 
* * npm run build
* Copy "dist" folder to the web server.
* Ensure you have roadie-dotnetcore running and connecting to your database.
* Connect via web browser and Register, first user setup becomes administrator for the instance.

