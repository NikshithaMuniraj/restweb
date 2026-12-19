# Ex.05 Complex Problem: Restaurant Website
## Date: 25.11.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
    <head>
        <title>HOME</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="nav">
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </div>
        </div>
        <div class="shopname">IVORY ESTATE</div>
        <div class="lilcontent">
        <div><h2>Gather here for comfort and good company</h2></div>
        <div>Experience authentic flavours made from locally sourced ingredients, right in the heart of the city</div>
        </div>
        <div class="order"><a href="menu.html">ORDER NOW</a></div>
        <div class="footer">&copy; Nikshitha Gowda 26009747</div>
    </body>
</html>

home.css
html{
    width:100%;
    height:100%;
    background-image:url("Cafe.jpg");
    background-size: cover;
    background-repeat: no-repeat;
}
.header{
    width:100%;
    height:80px;
    border: 2px dotted rgba(0, 0, 0, 0);
}
.nav{
    position: fixed;
    width: 800px;
    height: 60px;
    border: 1px solid rgba(0, 0, 0, 0);
    margin-top: 10px;
    margin-left: 360px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    display: flex;
}
.nav a{
    margin: 20px;
    font-size: 20px;
    margin-left: 85px;
    color: rgb(47, 8, 23);
}
.shopname{
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 85px;
    margin-top: 130px;
    background-color: rgba(0, 0, 0, 0.366);
    color: rgb(204, 208, 212);
}
.lilcontent{
    width:100%;
    height:100px;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-size: 25px;
    background-color: rgba(0, 0, 0, 0.366);
    color: rgb(221, 219, 226);
}
.order{
    margin-top: 100px;
    text-align: center;
    font-size: 35px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    border: 1px solid rgba(78, 7, 7, 0);
    width:250px;
    margin-left: 635px;
}
.order a{
    color: rgb(234, 229, 224);
}
.footer{
    position: fixed;
    bottom: 0;
    left: 0;
    height: 20px;
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 20px;
    margin: 5px;
    text-align: center;
    background-color: rgba(38, 38, 9, 0.493);
}

menu.html
<html>
<head>
    <link href="menu.css" rel="stylesheet">
    <title>MENU</title>
</head>
<body>
    <div class="header">
        <div class="nav">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
        </div>
    </div>
    <div class="title"><i>Our Specialities</i></div>

    <div class="items">
    <div class="item1">
        <div class="img1">
        <img src="C:\Users\acer\Pictures\CC.jpg" alt="">
        </div>
        <div class="name">Cheese Cake</div>
    </div>  

    <div class="item2">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\TR.jpg" alt="">
        </div>
        <div class="name">Tiramisu</div>
    </div> 

    <div class="item3">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\TC.jpg" alt="">
        </div>
        <div class="name">Truffle Cakes</div>
    </div>

    <div class="item4">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\CuC.jpg" alt="">
        </div>
        <div class="name">Cup cakes</div>
    </div> 

    <div class="item5">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\HC.jpg" alt="">
        </div>
        <div class="name">Hot Chocolate</div>
    </div> 

    <div class="item6"> 
        <div class="img1">
        <img src="C:\Users\acer\Pictures\MC.jpg" alt="">
        </div>
        <div class="name">Macaroons</div>
    </div>

    </div>
    <div class="footer">&copy; Nikshitha Gowda 26009747</div>
</body>
</html>

menu.css
body{
    height: 100%;
    width:100%;
    background-size: cover ;
    background-image:url("Cafe.jpg");
}
.header{
    width:100%;
    height:80px;
    border: 1px solid rgba(0, 0, 0, 0);
}
.nav{
    position: fixed;
    width: 800px;
    height: 60px;
    border: 1px solid rgba(0, 0, 0, 0);
    margin-top: 10px;
    margin-left: 360px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    display: flex;
}
.nav a{
    margin:20px;
    font-size: 20px;
    margin-left: 85px;
    text-decoration: none;
    color: rgb(47, 8, 23);

}
.item1,.item2,.item3,.item4,.item5,.item6{

    height: 250px;
    width: 220px;
    border: 1px rgba(0, 0, 0, 0) solid;
    margin-left: 27px;
    background-color: rgba(250, 235, 215, 0.167);
}
.items{
    height: 100px;
    width:1500px;
    margin-top: 100px;
    display: flex;
}
.title{
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif cursive;
    font-weight: 300;
    font-size: 85px;
    margin-top: 110px;
    background-color: rgba(0, 0, 0, 0.366);
    color: aliceblue;
}

.img1 img{
    height: 200px;
    width: 200px;
    margin-top:10px;
    margin-left: 10px;
    margin-right: 10px;
}
.name{
    border: 1px rgba(0, 0, 0, 0) solid;
    height: 20px;
    margin-top:5px;
    text-align: center;
    font-size: 23px;
    color: rgb(26, 16, 4);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;;
}
.footer{
    position: fixed;
    bottom: 0;
     left: 0;
    height: 20px;
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 20px;
    margin: 5px;
    text-align: center;
    background-color: rgba(245, 245, 220, 0.493);
}

admin.html
<html>
<head>
    <link href="admin.css" rel="stylesheet">
    <title>ADMINISTRATION</title>
</head>
<body>
    <div class="header">
        <div class="nav">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
        </div>
    </div>
    <div class="title"><i>ADMINISTRATION</i></div>

    <div class="items">
    <div class="item1">
        <div class="img1">
        <img src="C:\Users\acer\Pictures\me.jpeg" alt="">
        </div>
        <div class="name"><h3>Nikshitha Gowda M</h3>
        <p>OWNER</p></div>
    </div>  

    <div class="item2">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\YASH.jpg" alt="">
        </div>
        <div class="name"><h3>YASH</h3>
        <p>GENERAL MANAGER</p></div>
    </div> 

    <div class="item3">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\VIJAY.jpg" alt="">
        </div>
        <div class="name"><h3>THALAPATHY</h3>
        <p>ASSISSTANT MANAGER</p></div>
    </div>

    <div class="item4">        
        <div class="img1">
        <img src="C:\Users\acer\Pictures\GARRETT.jpg" alt="">
        </div>
        <div class="name"><h3>GARRETT GRAHAM</h3>
        <p>CHEIF CHEF</p></div>
    </div> 
    </div>
    <div class="footer">&copy; Nikshitha Gowda 26009747</div>
</body>
</html>

admin.css
body{
    height: 100%;
    width:100%;
    background-size: cover ;
    background-image: url("Cafe.jpg");
}
.header{
    width:100%;
    height:80px;
    border: 1px solid rgba(0, 0, 0, 0);
}
.nav{
    position: fixed;
    width: 800px;
    height: 60px;
    border: 1px solid rgba(0, 0, 0, 0);
    margin-top: 10px;
    margin-left: 360px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    display: flex;
}
.nav a{
    margin:20px;
    font-size: 20px;
    margin-left: 85px;
    text-decoration: none;
    color: rgb(47, 8, 23);
}
.item1,.item2,.item3,.item4,.item5,.item6{
    height: 250px;
    width: 220px;
    border: 1px rgba(0, 0, 0, 0) solid;
    margin-left: 27px;
    background-color: rgba(250, 235, 215, 0.167);

}
.items{
    height: 100px;
    width:1500px;
    margin-top: 100px;
    display: flex;
}
.title{
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif cursive;
    font-weight: 300;
    font-size: 85px;
    margin-top: 110px;
    background-color: rgba(0, 0, 0, 0.366);
    color: aliceblue;
}

.img1 img{
    height: 200px;
    width: 200px;
    margin-top:10px;
    margin-left: 10px;
    margin-right: 10px;
}
.name{
    border: 1px rgba(0, 0, 0, 0) solid;
    height: 20px;
    margin-top:5px;
    text-align: center;
    font-size: 23px;
    color: rgb(26, 16, 4);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;

}
.footer{
    position: fixed;
    bottom: 0;
     left: 0;
    height: 20px;
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 20px;
    margin: 5px;
    text-align: center;
    background-color: rgba(245, 245, 220, 0.493);
}

contact.html
<html>
<head>
    <link href="contact.css" rel="stylesheet">
    <title>CONTACT</title>
</head>
<body>
    <div class="header">
        <div class="nav">
        <a href="html.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
        </div>
        <div class="mainbox">
            <div class="box1">
                <div class="title"><i><b>How Can We HelP?</b></i></div>
                <div class="content">Have a question about our menu, want to book a group table, or planning a special celebration?</div>
            </div>
            <div class="box2">
                <div class="detail">
                    <div class="head2"><b>Call us @</b></div>
                    <div class="content2">+91 9876543210</div>
                </div>
                <div class="detail">
                    <div class="head2"><b>Email us @</b></div>
                    <div class="content2">ivoryestate@gmail.com</div>
                </div>
                <div class="detail">
                    <div class="head2"><b>Visit us @</b></div>
                    <div class="content2">Jai Street, Chennai</div>
                </div>
            </div>
        </div>
    </div>
    <div class="footer">&copy; Nikshitha Gowda 26009747</div>
</body>
</html>

contact.css
body{
    height: 100%;
    width:100%;
    background-size: cover ;
    background-image: url("Cafe.jpg"); 
}
.header{
    width:100%;
    height:80px;
    border: 1px solid rgba(0, 0, 0, 0);
}
.nav{
    position: fixed;
    width: 800px;
    height: 60px;
    border: 1px solid rgba(0, 0, 0, 0);
    margin-top: 10px;
    margin-left: 360px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    display: flex;
}
.nav a{
    margin:20px; 
    font-size: 20px;
    margin-left: 85px;
    text-decoration: none;
    color: rgb(221, 209, 214);
}
.mainbox{
    border: 1px rgba(0, 0, 0, 0) solid;
    height: 454px;
    width: 952px;
    margin-top: 40px;
    margin-left: 285px;
    display: flex;
}
.box1,.box2{
    border: 1px rgba(0, 0, 0, 0) solid;
    height: 432px;
    width: 462px;
    margin-left: 10px;
    margin-top: 10px;
}
.box1{
    background-color: rgba(0, 0, 0, 0.321);
}
.box2{
    display: flex;
    flex-direction: column;
}
.detail{
    border: 1px rgba(0, 0, 0, 0) solid;
    height: 136px;
    width: 450px;
    margin-top: 5px;
    margin-left: 5px;
    background-color: rgba(0, 0, 0, 0.321);

}
.title{
    border: 1px rgba(0, 0, 0, 0) solid;
    text-align: left;
    padding: 20px;
    font-size: 40px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    margin-top: 130px;
    color: aliceblue;
}
.content{
    border: 1px rgba(0, 0, 0, 0) solid;
    padding: 20px;
    margin-top: 20px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-size: 20px;
    color: antiquewhite;
}
.head2{
    border: 1px rgba(0, 0, 0, 0) solid;
    text-align: left;
    padding: 10px;
    font-size: 20px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    color: rgb(224, 220, 216);
}
.content2{
    border: 1px rgba(0, 0, 0, 0) solid;
    text-align: center;
    margin-top: 15px;
    padding: 10px;
    font-size: 17px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    color: rgb(232, 227, 221);
}
.footer{
    position: fixed;
    bottom: 0;
    left: 0;
    height: 20px;
    width:100%;
    border: 1px solid rgba(0, 0, 0, 0);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 20px;
    margin: 5px;
    text-align: center;
    background-color: rgba(245, 245, 220, 0.493);
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-19 074611.png>)
![alt text](<Screenshot 2026-12-19 074718.png>)
![alt text](<Screenshot 2026-12-19 080246.png>)
![alt text](<Screenshot 2026-12-19 074753.png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
