# Necessary Components:

* [Raspberry Pi](https://www.amazon.com/CanaKit-Raspberry-Premium-Clear-Supply/dp/B07BC7BMHY/ref=sr_1_3?keywords=Raspberry+Pi&qid=1561658757&s=gateway&sr=8-)

* [Groove Hat](https://www.amazon.com/Studio-Support-Raspberry-8-Channel-Digital/dp/B07LD8C51J/ref=sr_1_1?keywords=grove+hat&qid=1561659141&s=gateway&sr=8-1)

* [Groove Moisture sensor](https://www.amazon.com/seeed-studio-Grove-Moisture-Sensor/dp/B00OYB7ZWW/ref=sr_1_fkmr2_1?keywords=grove+moisture+sensor+2pk&qid=1561658853&s=gateway&sr=8-1-fkmr2)

* [Clone this repo onto Raspberry Pi](https://github.com/horticus-prime/Soil-sensor)

## Running the App Python:

* python grove_moisture_sensor.py __PORT ON HAT__

## Running the App JS:
* npm start

* Endpoint: /role

  * allows adding of roles through this route and postman
* Endpoint: /signup

  * route to signup a new user with a username, pwd, email and role/capabilities
* Endpoint: /signin

  * route to signin a user with username and pwd
* Endpoint: /oauth

  * route to authenticate user through oauth using their google login info