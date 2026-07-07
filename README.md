<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Framework Design Sketch</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f2f2f2;
padding:30px;
}

h1{
text-align:center;
margin-bottom:30px;
}

.container{
display:flex;
justify-content:center;
gap:60px;
flex-wrap:wrap;
}

/* Desktop */

.desktop{
width:800px;
background:#fff;
border:3px dashed #444;
padding:20px;
border-radius:10px;
}

.mobile{
width:280px;
background:#fff;
border:3px dashed #444;
padding:15px;
border-radius:25px;
}

.title{
text-align:center;
font-size:22px;
margin-bottom:20px;
font-weight:bold;
}

.section{
border:2px dashed #666;
padding:15px;
margin-bottom:15px;
}

/* Header */

.header{
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
width:120px;
height:40px;
border:2px dashed #666;
display:flex;
justify-content:center;
align-items:center;
font-size:14px;
font-weight:bold;
}

.nav{
display:flex;
gap:10px;
}

.nav div{
border:2px dashed #666;
padding:8px 12px;
font-size:12px;
}

/* Hero */

.hero{
display:flex;
justify-content:space-between;
align-items:center;
gap:20px;
}

.left{
flex:1;
}

.right{
width:220px;
height:180px;
border:2px dashed #666;
display:flex;
justify-content:center;
align-items:center;
}

.button{
margin-top:15px;
width:130px;
height:40px;
border:2px dashed #666;
display:flex;
justify-content:center;
align-items:center;
}

/* Cards */

.cards{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:15px;
}

.card{
height:120px;
border:2px dashed #666;
display:flex;
justify-content:center;
align-items:center;
}

/* Footer */

.footer{
text-align:center;
font-weight:bold;
}

/* Mobile */

.mobile .header{
display:block;
}

.mobile .logo{
margin:auto;
margin-bottom:15px;
}

.mobile .nav{
display:flex;
flex-direction:column;
}

.mobile .nav div{
text-align:center;
}

.mobile .hero{
display:block;
}

.mobile .right{
width:100%;
margin-top:20px;
}

.mobile .cards{
grid-template-columns:1fr;
}

</style>

</head>
<body>

<h1>Design Sketch Demo - Framework Website</h1>

<div class="container">

<!-- Desktop -->

<div class="desktop">

<div class="title">
Desktop View
</div>

<div class="section header">

<div class="logo">
Framework Logo
</div>

<div class="nav">
<div>Home</div>
<div>About</div>
<div>Services</div>
<div>Contact</div>
</div>

</div>

<div class="section hero">

<div class="left">

<h2>Hero Section</h2>

<p style="margin-top:10px;">
Responsive layout built using a framework.
</p>

<div class="button">
Button
</div>

</div>

<div class="right">
Hero Image
</div>

</div>

<div class="section">

<h3>Features</h3>

<br>

<div class="cards">

<div class="card">
Card 1
</div>

<div class="card">
Card 2
</div>

<div class="card">
Card 3
</div>

</div>

</div>

<div class="section">

<h3>Projects</h3>

<br>

<div class="cards">

<div class="card">
Project
</div>

<div class="card">
Project
</div>

<div class="card">
Project
</div>

</div>

</div>

<div class="section footer">
Footer
</div>

</div>

<!-- Mobile -->

<div class="mobile">

<div class="title">
Mobile View
</div>

<div class="section header">

<div class="logo">
Logo
</div>

<div class="nav">
<div>Menu</div>
<div>Menu</div>
<div>Menu</div>
</div>

</div>

<div class="section hero">

<h3>Hero</h3>

<div class="button">
Button
</div>

<div class="right">
Image
</div>

</div>

<div class="section">

<div class="cards">

<div class="card">
Card
</div>

<div class="card">
Card
</div>

<div class="card">
Card
</div>

</div>

</div>

<div class="section footer">
Footer
</div>

</div>

</div>

</body>
</html>
