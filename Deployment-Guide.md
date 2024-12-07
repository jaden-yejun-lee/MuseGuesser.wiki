This is the deployment guide for MuseGuesser.

Starting the application is simple for MuseGuesser.

Once you have cloned / installed the repository:

Make two terminal instances
In the first:
- run `cd frontend/`
- run `npm i`


In the second:
- run `cd backend/`
- run `npm i`

Before starting the application, we must initialize `.env` files to provide crucial information.

In the `./backend/` , create a `.env` file, and add these variables to it:

```
MONGODB_URI= <INSERT MONGO ATLAS DATABASE URL>
REACT_APP_SPOTIFY_CLIENT_ID= <INSERT SPOTIFY DEV CLIENT ID> // NOW DEPRECATED
REACT_APP_SPOTIFY_CLIENT_SECRET= <INSERT SPOTIFY DEV CLIENT ID> // NOW DEPRECATED
```

In the `./frontend/` , create a `.env` file, and add these variables to it:
```
REACT_APP_SERVER= <INSERT DOMAIN WHERE SERVER IS HOSTED>
```

In both terminals, now:
- run `npm start`

Your frontend will now most likely be displayed at `http://localhost:3000/`, if locally hosted.