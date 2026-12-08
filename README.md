# Ex07 Smiley Drawing using HTML5 Canvas
## Date:8.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Drawing Application</title>
    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color: lightyellow;
        }

        canvas {
            border: 2px solid black;
            background-color: white;
            cursor: crosshair;
        }

        button, input {
            margin: 10px;
            padding: 8px;
        }
    </style>
</head>
<body>

    <h1>Drawing Application</h1>

    <input type="color" id="color">
    <button onclick="clearCanvas()">Clear</button>

    <br><br>

    <canvas id="myCanvas" width="400" height="300"></canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        let drawing = false;

        // Draw a smiling face
        ctx.beginPath();
        ctx.arc(200, 150, 80, 0, Math.PI * 2);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Eyes
        ctx.beginPath();
        ctx.arc(170, 125, 8, 0, Math.PI * 2);
        ctx.arc(230, 125, 8, 0, Math.PI * 2);
        ctx.fillStyle = "black";
        ctx.fill();

        // Smile
        ctx.beginPath();
        ctx.arc(200, 155, 40, 0, Math.PI);
        ctx.stroke();

        // Drawing function
        canvas.addEventListener("mousedown", () => drawing = true);
        canvas.addEventListener("mouseup", () => drawing = false);
        canvas.addEventListener("mousemove", draw);

        function draw(e) {
            if (!drawing) return;

            const rect = canvas.getBoundingClientRect();

            ctx.lineWidth = 3;
            ctx.lineCap = "round";
            ctx.strokeStyle = document.getElementById("color").value;

            ctx.lineTo(e.clientX - rect.left,
                       e.clientY - rect.top);

            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(e.clientX - rect.left,
                       e.clientY - rect.top);
        }

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-12-08 183644.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
