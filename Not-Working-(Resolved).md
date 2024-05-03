.https://youtu.be/hpkDvZtat9Y
Not deploying to google cloud run


The website on the server has trouble on account creation and shopping cart viewing. The links are not working however the code and the demos shows that it works fine locally. And overall had issues deploying to google cloud run. However after receving some feedback the issue was that I was not specifying the file location where the server should start from in the package.json file. After I added that path, it worked and deployed to gcloud successfully. 

It was noted that we shouldn't store the session in the mongodb database here was the code responsible for it:
```
//const MongoDBStore = require("connect-mongodb-session")(session);
// Set up MongoDB session store
/* this  code displays the session in the database, removing it does not affect the functionalities 
of the sessions / website, all it is doing is just displaying the session in the database
const store = new MongoDBStore({
    uri: process.env.MONGODB_URI,
    collection: 'sessions'
});*/
app.use(session({
    secret:process.env.SESSION_SECRET,
    saveUninitialized: false, // reducing memory set to false
    resave: false,
    //store: store,
    cookie: {// determines how long a cookie lives, a user is logged in max 24 hrs
        maxAge: 60000 * 60 * 60 * 24
    }
}));
```
 however, by removing it does not change any functionalities. The website, sessions, storing orders will all work perfectly fine and it will no longer show up in the database session as shown here, it is empty and we can just delete the session collection since it will never update again: 

![Capture321](https://github.com/xaIex/Project2/assets/141204055/9e034ea9-9549-4c47-befa-65b027d538f2)

the google cloud run deployment will not include the code above, everything works as intended with sessions without displaying it to the database. I just forgot to remove it towards the end of the project because I was testing how sessions worked at the beginning. This was referenced in the 2nd video in the references page. 





