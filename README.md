# Ex08 CAMU Schedule using Bootstrap
## Date:066/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```

<!DOCTYPE html>
<html>
<head>
<title>My Website</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
<div class="container">
<a class="navbar-brand" href="#">My Website</a>
<button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#menu">
<span class="navbar-toggler-icon"></span>
</button>
<div class="collapse navbar-collapse" id="menu">
<ul class="navbar-nav ms-auto">
<li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
<li class="nav-item"><a class="nav-link" href="#about">About</a></li>
<li class="nav-item"><a class="nav-link" href="#services">Services</a></li>
</ul>
</div>
</div>
</nav>

<!-- Home -->
<div class="container text-center p-5" id="home">
<h1>Welcome to My Website</h1>
<p>This is a simple Bootstrap webpage.</p>
<button class="btn btn-primary">Learn More</button>
</div>

<!-- About -->
<div class="container p-4" id="about">
<h2>About Us</h2>
<p>We create simple and responsive websites using Bootstrap.</p>
</div>

<!-- Services -->
<div class="container p-4" id="services">
<h2>Our Services</h2>
<div class="row">
<div class="col-md-4"><div class="card p-3">Web Design</div></div>
<div class="col-md-4"><div class="card p-3">Web Development</div></div>
<div class="col-md-4"><div class="card p-3">Programming</div></div>
</div>
</div>

<!-- Footer -->
<footer class="bg-dark text-white text-center p-3">
<p>Created by: THOUFEEQ AHMED</p>
<p>Copyright 2026</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>




```
## OUTPUT:

![alt text](<Screenshot 2026-12-03 225901.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
