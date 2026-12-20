# Ex08 Event Registration Web Application
## Date:12/12/26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Homepage:
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="image" src="img/image-1.png" />
<div class="white-strip" ></div>
<img class="banner" src="img/banner.png" />
<img class="logo" src="img/logo.png" />
<div class="login-button" ><div class="text-wrapper" >Login</div></div>
<div class="register-button" ><div class="text-wrapper" >Register</div></div>
</div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css
.iphone-pro-max {
  background-color: #ffffff;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 440px;
  height: 956px;
  object-fit: cover;
}

.iphone-pro-max .white-strip {
  position: absolute;
  top: 140px;
  left: 0;
  width: 440px;
  height: 80px;
  background-color: #ffffff;
}

.iphone-pro-max .banner {
  position: absolute;
  top: 150px;
  left: 10px;
  width: 420px;
  height: 60px;
  object-fit: contain;
}

.iphone-pro-max .logo {
  position: absolute;
  top: 255px;
  left: 110px;
  width: 220px;
  height: 220px;
  object-fit: contain;
}

.iphone-pro-max .login-button {
  position: absolute;
  top: 520px;
  left: 70px;
  width: 300px;
  height: 56px;
  background-color: #ff0000;
}

.iphone-pro-max .register-button {
  position: absolute;
  top: 610px;
  left: 70px;
  width: 300px;
  height: 56px;
  background-color: #ff0000;
}

.iphone-pro-max .text-wrapper {
  width: 100%;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  line-height: 56px;
}

Eventpage:
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="text-wrapper" >Sports Day Event</div>
<div class="text-wrapper-2" >Cricket</div>
<div class="text-wrapper-3" >Kabaddi</div>
<div class="text-wrapper-4" >Basketball</div>
<div class="text-wrapper-5" >Table Tennis</div>
<div class="text-wrapper-6" >Throwball</div>
<div class="text-wrapper-7" >Chess</div>
</div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css
.iphone-pro-max {
  background-color: #e3f2fd;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 90px;
  left: 0;
  width: 440px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #0d47a1;
  font-size: 34px;
  text-align: center;
  line-height: 44px;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 200px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 290px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 380px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

.iphone-pro-max .text-wrapper-5 {
  position: absolute;
  top: 470px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

.iphone-pro-max .text-wrapper-6 {
  position: absolute;
  top: 560px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

.iphone-pro-max .text-wrapper-7 {
  position: absolute;
  top: 650px;
  left: 90px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #1b5e20;
  font-size: 26px;
  line-height: 34px;
}

Registration:
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="text-wrapper" >Event Registration Form</div>
<div class="label-1" >Full name</div>
<div class="rectangle-1" ></div>
<div class="label-2" >Reference Number</div>
<div class="rectangle-2" ></div>
<div class="label-3" >Gender</div>
<div class="rectangle-3" ></div>
<div class="label-4" >Age</div>
<div class="rectangle-4" ></div>
<div class="label-5" >Department</div>
<div class="rectangle-5" ></div>
<div class="label-6" >Events to be registered</div>
<div class="rectangle-6" ></div>
<div class="label-7" >Mobile number</div>
<div class="rectangle-7" ></div>
<div class="label-8" >Email id</div>
<div class="rectangle-8" ></div>
</div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css
.iphone-pro-max {
  background-color: #fff8e1;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 60px;
  left: 0;
  width: 440px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #4a148c;
  font-size: 28px;
  text-align: center;
  line-height: 36px;
}

.iphone-pro-max .label-1 {
  position: absolute;
  top: 130px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-1 {
  position: absolute;
  top: 158px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-2 {
  position: absolute;
  top: 218px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-2 {
  position: absolute;
  top: 246px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-3 {
  position: absolute;
  top: 306px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-3 {
  position: absolute;
  top: 334px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-4 {
  position: absolute;
  top: 394px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-4 {
  position: absolute;
  top: 422px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-5 {
  position: absolute;
  top: 482px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-5 {
  position: absolute;
  top: 510px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-6 {
  position: absolute;
  top: 570px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-6 {
  position: absolute;
  top: 598px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-7 {
  position: absolute;
  top: 658px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-7 {
  position: absolute;
  top: 686px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

.iphone-pro-max .label-8 {
  position: absolute;
  top: 746px;
  left: 40px;
  font-family: "Arial", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 18px;
  line-height: 24px;
}

.iphone-pro-max .rectangle-8 {
  position: absolute;
  top: 774px;
  left: 40px;
  width: 360px;
  height: 44px;
  background-color: #e0e0e0;
}

```

## OUTPUT:
<img width="1266" height="879" alt="Screenshot 2026-12-20 185935" src="https://github.com/user-attachments/assets/9040228a-a438-438f-b9fe-08d9b6d2d21e" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
