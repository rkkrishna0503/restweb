# Ex.05 Complex Problem: Restaurant Website
## Date:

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

<!DOCTYPE html>
<html>
<head>
    <title>Delicious Restaurant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #fff8f0;
        }

        header {
            background-color: #8b0000;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #333;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
        }

        .home {
            text-align: center;
            padding: 40px;
            background-color: #ffe4c4;
        }

        h2 {
            color: #8b0000;
            text-align: center;
        }

        .menu {
            display: flex;
            justify-content: center;
            gap: 25px;
            padding: 20px;
            flex-wrap: wrap;
        }

        .food {
            background: white;
            width: 220px;
            padding: 15px;
            text-align: center;
            border: 1px solid #ddd;
            border-radius: 10px;
        }

        .food img {
            width: 190px;
            height: 130px;
            object-fit: cover;
        }

        .food h3 {
            color: #8b0000;
        }

        .food p {
            color: green;
            font-weight: bold;
        }

        .services {
            text-align: center;
            padding: 25px;
            background-color: #ffe4c4;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>DELICIOUS RESTAURANT</h1>
    <p>Enjoy Delicious Food With Us!</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section class="home" id="home">
    <h2>Welcome to Our Restaurant</h2>
    <p>We provide tasty and healthy food
       at affordable prices.</p>
</section>

<h2 id="menu">OUR FOOD MENU</h2>

<section class="menu">

    <div class="food">
        <img src="https://placehold.co/190x130?text=Pizza"
             alt="Pizza">
        <h3>Pizza</h3>
        <p>Price: Rs. 199</p>
    </div>

    <div class="food">
        <img src="https://placehold.co/190x130?text=Burger"
             alt="Burger">
        <h3>Burger</h3>
        <p>Price: Rs. 99</p>
    </div>

    <div class="food">
        <img src="https://placehold.co/190x130?text=Biryani"
             alt="Biryani">
        <h3>Chicken Biryani</h3>
        <p>Price: Rs. 180</p>
    </div>

    <div class="food">
        <img src="https://placehold.co/190x130?text=Dosa"
             alt="Dosa">
        <h3>Dosa</h3>
        <p>Price: Rs. 60</p>
    </div>

</section>

<section class="services" id="services">
    <h2>OUR SERVICES</h2>
    <p>Home Delivery | Online Orders | Quality Food</p>
</section>

<footer id="contact">
    <h3>Contact Us</h3>
    <p>Email: delicious@gmail.com</p>
    <p>Phone: 9876543210</p>
    <p>© 2026 Delicious Restaurant</p>
</footer>

</body>
</html>
python manage.py runserver
http://127.0.0.1:8000/


## OUTPUT:
<img width="1312" height="1199" alt="Delicious Restaurant Website Mockup" src="https://github.com/user-attachments/assets/13dd6e0e-0ecd-4ef5-a14a-467d93d0026d" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
