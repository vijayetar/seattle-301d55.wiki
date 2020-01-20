# For applications that need quick templating, there are many options that we can use. EJS is one of them
# these are the [docs](https://ejs.co/)

Use [this](https://scotch.io/tutorials/use-ejs-to-template-your-node-application) to get more information on EJS template.

var expressLayouts = require('express-ejs-layouts');
app.use(expressLayouts);

install Cors, express, body parser, path (joins two paths)
npm install --S express-ejs-layouts

npm install -S express body-parser cors ejs  

> app.use(express.urlencoded({extended:true})); CAN BE USED INSTEAD


app.use(bodyParser());
app.use('cors');

app.set('views', path.join(_dir_name,'views'));
app.set('view engine','ejs)

app.get('/', function (request,response) {
response.render('index');});   

> response.render ===> takes in string of the file name, object of the local variables, which could include arrays, and then the call back

> in index.ejs use ejs tags to create html type page.   
So to create a loop, use ejs tags to make a for loop in the index.ejs file, and then make <li> tags with ejs injected variable just once, and the for loop with interate over the object with the arrays in it as key[value] pair and then render it on the front page.

> the layouts.ejs is your wrapper and stays consistent.

> create partials in the server.js and then iinject it into the layout.ejs by saying include('partials(folder)/file path').  

app.listen(8000....)
