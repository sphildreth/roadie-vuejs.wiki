Welcome to the roadie-vuejs wiki!

roadie-vuejs is a web application to run against the [roadie-dotnetcore](https://github.com/sphildreth/roadie-dotnetcore) API. 

Simple steps to getting roadie-vuejs up and running:
* Clone this repository.
* Modify .env.production file
* * VUE_APP_ROADIE_API_URLis the URL to your [roadie-dotnetcore](https://github.com/sphildreth/roadie-dotnetcore) instance (see [here](https://github.com/sphildreth/roadie-dotnetcore/wiki) for setup directions).
* * VUE_APP_ROADIE_APP_NAME is the name of your Roadie instance.
* Run npm install and build
* * npm install 
* * npm run build
* Install Nginx (or some other web server).
* Copy "dist" folder to the web server.
* Ensure you have [roadie-dotnetcore](https://github.com/sphildreth/roadie-dotnetcore) running and connecting to your database.
* Connect via web browser and Register, first user setup becomes administrator for the instance.

Good reference links:
* [Deploying a Node.js app on a Linux/Unix production server](https://www.phusionpassenger.com/library/walkthroughs/deploy/nodejs/ownserver/nginx/oss/el7/deploy_app.html)
* [How to create a VueJS PWA on a high performance, secure NGINX infrastructure](https://medium.freecodecamp.org/vuejs-pwa-on-nginx-22360ee7a7bf)