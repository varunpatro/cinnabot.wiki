#Welcome to the cinnabot wiki!#
This page serves to document how Cinnabot processes the data and certain FAQs to Cinnabot.

##Objectives of Cinnabot##

Be a one-stop service for residents, USP Students and NUS Telegram Users.

##List of Supported Commands##
`/psi`            - get the psi and weather conditions 

`/bus`            - check bus timings for UTown and Dover road

`/bus <busstop>`  - check bus timings for `<busstop>`

`/nusbus`        - check bus timings for NUS buses

`/dining`         - tell us how the food was

`/spaces`         - view upcoming activities in USP spaces

`/events`         - view upcoming USP events

`/links`          - view useful links

`/feedback`       - send suggestions and complaints

`/stats`          - view key statistics

`/register`       - register your NUS account with Cinnabot!



##System Requirements##

Node `5.0.0`

##How do I install?##

1. git clone to project directory
2. `nom install`
3. create a folder called private
4. sign up for api-keys (Telegram,NEA,LTA)
5. store api-keys in separate json files in /projectdir/private/
6. npm start



##Where does the data come from?##

###/psi:###
1. NEA 
2. PSI

###/bus and /nusbus:###
1. Comfortdelgro Service
2. LTA

###/events###
1. NUSUSC Website

###/spaces###
1. NUSUSC Website