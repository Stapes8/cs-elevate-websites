  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>CS Elevate | Renovate. Build. Elevate.</title>  
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&display=swap" rel="stylesheet">  
  
<style>  
:root {  
    --purple: #6a0dad;  
    --purple-dark: #4b0082;  
    --black: #0a0a0a;  
    --white: #ffffff;  
    --grey: #999;  
}  
  
* {  
    margin: 0;  
    padding: 0;  
    box-sizing: border-box;  
}  
  
body {  
    font-family: 'Montserrat', sans-serif;  
    background-color: var(--black);  
    color: var(--white);  
    line-height: 1.6;  
}  
  
header {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    padding: 20px 10%;  
    background: rgba(0,0,0,0.9);  
    border-bottom: 1px solid rgba(255,255,255,0.1);  
}  
  
.logo {  
    font-size: 24px;  
    font-weight: 800;  
    letter-spacing: 2px;  
}  
  
.logo span {  
    color: var(--purple);  
}  
  
nav a {  
    color: var(--white);  
    text-decoration: none;  
    margin-left: 30px;  
    font-weight: 500;  
    transition: 0.3s;  
}  
  
nav a:hover {  
    color: var(--purple);  
}  
  
.hero {  
    height: 90vh;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    text-align: center;  
    padding: 0 10%;  
    background: linear-gradient(to bottom, #0a0a0a 60%, #111);  
}  
  
.hero h1 {  
    font-size: 3rem;  
    font-weight: 800;  
}  
  
.hero h1 span {  
    color: var(--purple);  
}  
  
.hero p {  
    margin-top: 20px;  
    color: var(--grey);  
    font-size: 1.1rem;  
}  
  
.btn {  
    display: inline-block;  
    margin-top: 30px;  
    padding: 14px 35px;  
    background: var(--purple);  
    color: var(--white);  
    text-decoration: none;  
    font-weight: 600;  
    border-radius: 4px;  
    transition: 0.3s;  
}  
  
.btn:hover {  
    background: var(--purple-dark);  
}  
  
section {  
    padding: 80px 10%;  
}  
  
.section-title {  
    font-size: 2rem;  
    font-weight: 700;  
    margin-bottom: 40px;  
    border-left: 4px solid var(--purple);  
    padding-left: 15px;  
}  
  
.services {  
    display: grid;  
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));  
    gap: 30px;  
}  
  
.service-box {  
    background: #111;  
    padding: 30px;  
    border: 1px solid rgba(255,255,255,0.05);  
    transition: 0.3s;  
}  
  
.service-box:hover {  
    border-color: var(--purple);  
    transform: translateY(-5px);  
}  
  
.service-box h3 {  
    margin-bottom: 15px;  
    color: var(--purple);  
}  
  
.about p {  
    max-width: 800px;  
    color: var(--grey);  
}  
  
.cta {  
    text-align: center;  
    background: linear-gradient(135deg, #1a1a1a, #0a0a0a);  
}  
  
footer {  
    text-align: center;  
    padding: 30px;  
    border-top: 1px solid rgba(255,255,255,0.1);  
    font-size: 0.9rem;  
    color: var(--grey);  
}  
  
/* Responsive */  
@media(max-width:768px){  
    .hero h1 {  
        font-size: 2.2rem;  
    }  
}  
</style>  
</head>  
  
<body>  
  
<header>  
    <div class="logo">CS <span>ELEVATE</span></div>  
    <nav>  
        <a href="#services">Services</a>  
        <a href="#about">About</a>  
        <a href="#contact">Contact</a>  
    </nav>  
</header>  
  
<section class="hero">  
    <div>  
        <h1>Renovate. Build. <span>Elevate.</span></h1>  
        <p>Premium construction and renovation services focused on transformation, precision, and lasting quality.</p>  
        <a href="#contact" class="btn">Request a Quote</a>  
    </div>  
</section>  
  
<section id="services">  
    <h2 class="section-title">Our Services</h2>  
    <div class="services">  
        <div class="service-box">  
            <h3>Home Renovations</h3>  
            <p>Modern upgrades, structural improvements, and full interior transformations built to elevate your space.</p>  
        </div>  
        <div class="service-box">  
            <h3>Home Elevations</h3>  
            <p>Professional lifting and structural enhancements designed for durability and long-term value.</p>  
        </div>  
        <div class="service-box">  
            <h3>Rebuilds & Extensions</h3>  
            <p>From partial rebuilds to complete expansions, we bring strength and precision to every project.</p>  
        </div>  
    </div>  
</section>  
  
<section id="about" class="about">  
    <h2 class="section-title">About CS Elevate</h2>  
    <p>  
        CS Elevate is built on craftsmanship, reliability, and bold transformation.   
        We specialize in high-quality renovations, structural elevation projects,   
        and rebuilds that increase both value and longevity.   
        Our mission is simple — elevate homes with precision and confidence.  
    </p>  
</section>  
  
<section id="contact" class="cta">  
    <h2 class="section-title">Let’s Elevate Your Project</h2>  
    <p style="color: var(--grey); margin-top: 20px;">  
        Ready to transform your space? Get in touch for a consultation.  
    </p>  
    <a href="mailto:info@cselevate.com" class="btn">Contact Us</a>  
</section>  
  
<footer>  
    © 2026 CS Elevate. All Rights Reserved.  
</footer>  
  
</body>  
</html>  
