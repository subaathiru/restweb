# Ex.05 Complex Problem: Restaurant Website
## Date:05.12.2026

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
        <title>MEOW'S CAFE</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html" >Home</a>
            </div>
            <div class="head-child2">
                <a  href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>
        <h2 align="center" class="font"  >Meow's Cafe</h2>
        
        <center><h3>"Pawsitive vibes only at the meow's cafe.
                 At Meow's Cafe, every cup tells a story,
                     the aroma of fresh coffee fills the air,
                     delicious flavors bring people together,
                     every visit leaves a warm memory."
                </h3>
        </center>

        <center><img src="meow2.1.jpeg" width="350px" height=450px"><img src="meow2.3.avif" width="350px" height=450px"></center>
        
        <footer>
            <center>Subaashinee T &copy; (26011940)</center>
        </footer>
    </body>
</html>

home.css

.header
{
    display: flex;
    border: 3px solid rgb(175, 111, 33);
    padding: 18px;
    background: rgb(54, 80, 121);
    position:fixed;
    width: 100%;
    top: 0;
    justify-content: space-around;  
    left: 0;
}
a
{
    text-decoration:none;
    color: rgb(73, 211, 177);
}
.card
{
    margin: 40px;
    display: flex;
    flex-direction: column;
    border: 2px solid rgb(0, 255, 145);
    text-align: center;
    background: lavender;  
    border-radius: 20px;
    padding: 5px;
}
footer
{
    position: fixed;
    bottom: 0;
    background: wheat;
    width: 100%;
    left:0;
   
}
body
{
    background-image: url(meow1.jpg);    
    background-size:cover;   
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 35px;
}
img
{
    margin-right: 40px;
}


menu.html

<html>
    <head>
        <title>MEOW'S CAFE</title>
        <link rel="stylesheet" href="menu.css"> 
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>

        <h1 class="font" align="center">MENU</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="CAPPUCCINO.jpeg" width="150" height="150" >
            </div>
            <div class="card-child2">
                <h3><font color="black">CAPPUCCINO</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS:320</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="NACHOS.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">LOADED NACHOS</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS:300</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="BURGER.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">BURGER</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS:250</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="ICED AMERICANO.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">ICED AMERICANO</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS:460</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="CROISSANT.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">CROISSANT</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS:520</font></h4>
            </div>
        </div>
        </div>
        <footer>
            <center>Subaashinee T&copy; (26011940)</center>
        </footer>
    </body>
</html>

menu.css

.header
{
    display: flex;
    border: 3px solid rgb(175, 111,33);
    padding: 18px;
    background: rgb(54, 80, 121);
    position:fixed;
    width: 100%;
    top: 0;
    justify-content: space-around;
    left: 0;
}
a
{
    text-decoration: none;
    color: rgb(73, 221, 177);
}
.card
{
    margin: 40px;
    display: flex;
    flex-direction: column;
    border: 2px solid rgb(105, 65, 1);
    text-align: center;
    background: rgb(165, 115, 7);  
    border-radius: 20px;
    padding: 5px;   
}
footer
{
    position: fixed;
    bottom: 0;
    background: wheat;
    width: 100%;
    left: 0;
}
body
{
    background-image: url(meow1.jpg); 
    background-size: cover;  
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 60px;
}

admin.html

<html>
    <head>
        <title>MEOW'S CAFE</title>
        <link rel="stylesheet" href="admin.css">

    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>

        <h1 class="font" align="center">ADMINISTRATION TEAM</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="WhatsApp Image 2026-12-03 at 10.07.36 PM.jpeg" width="150" height="150" >
            </div>
            <div class="card-child2">
                <h3><font color="black">Subaashinee T</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">CEO</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="samantha.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">Samantha</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">MANAGER</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="ryusunjae.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">RyuSunjae</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">HEAD CHEF</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="JK.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">JK</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">SERVICE MANAGER</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="taehyungg.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">Taehyung</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">MARKETING MANAGER</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="rose blackpink.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">Rose</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">CHIEF EXECUTIVE</font></h4>
            </div>
        </div>
        </div>
        <footer>
            <center>Subaashinee T &copy; (26011940)</center>
        </footer>
    </body>
</html>

admin.css

.header
{
    display: flex;
    border: 3px solid rgb(175, 111, 33);
    padding: 18px;
    background: rgb(54, 80, 121);
    position:fixed;
    width: 100%;
    top: 0;
    justify-content: space-around;
    left: 0;
}
a
{
    text-decoration: none;
    color: rgb(73, 221, 177);
}
.card
{
    margin:40px;
    display: flex;
    flex-direction: column;
    border: 2px solid rgb(105, 65, 1);
    text-align: center;
    background: rgb(165, 115, 7);  
    border-radius: 20px;
    padding: 5px;
    width:220px;
}
footer
{
    position: fixed;
    bottom: 0;
    background: wheat;
    width: 100%;
    left: 0;
}
body
{
    background-image: url(meow1.jpg);
    background-size: cover;     
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 60px;
}

contact.html

<html>
    <head>
        <title>MEOW'S CAFE</title>
        <link rel="stylesheet" href="contact.css">
        
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>
        
        <h1 class="font" align="center">CONTACT</h1>
        <h1>Locate us on:</h1>
        <h2>67 Anna Nagar </h2>
        <h2>Chennai</h2>
       <h1>Phone NO:</h1>
        <h2>+91 9678903478</h2>
        <h1>Email ID:</h1>
        <h2>subaa38@gmail.com</h2>
        
        <footer>
           <center>Subaashinee T&copy; (26011940)</center>
        </footer>
    </body>
</html>

contact.css

.header
{
    display: flex;
    border: 3px solid rgb(175,111,33);
    padding: 18px;
    background: rgb(54, 80, 121);
    position:fixed;
    width: 100%;
    top: 0;
    justify-content: space-around;
    left: 0;
}
a
{
    text-decoration: none;
    color: rgb(73,221,177);
}
.card
{
    margin:40px;
    display: flex;
    flex-direction: column;
    border: 2px solid rgb(105,65,1);
    text-align: center;
    background: rgb(165,115,7);  
    border-radius: 20px;
    padding: 5px;
}
footer
{
    position: fixed;
    bottom: 0;
    background:wheat;
    width: 100%;
    left: 0;
}
body
{
    background-image: url(meow1.jpg);
    background-size: cover;
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 60px;
}

```

## OUTPUT:
!<img width="1920" height="1020" alt="Screenshot 2026-12-05 105724" src="https://github.com/user-attachments/assets/e1db004a-aac7-41bb-9c6a-ee6465cd6670" />
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
