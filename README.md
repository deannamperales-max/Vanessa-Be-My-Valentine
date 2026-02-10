<!DOCTYPE html>
<html>
<head>
    <title>For Vanessa 💖</title>
    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background: linear-gradient(to bottom right, #ffe6f0, #ffd6e7);
            margin-top: 50px;
        }

        h1 {
            color: #ff2e63;
            font-size: 40px;
        }

        .gif {
            width: 250px;
            border-radius: 15px;
            margin: 20px;
        }

        button {
            padding: 15px 30px;
            font-size: 20px;
            margin: 15px;
            border: none;
            border-radius: 12px;
            cursor: pointer;
        }

        #yes {
            background-color: #ff4d88;
            color: white;
        }

        #no {
            background-color: #999;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

    <h1>Vanessa, will you be my Valentine? 💕</h1>

    <img class="gif" src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif">
    <img class="gif" src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif">

    <div>
        <button id="yes" onclick="yesClicked()">Yes 💖</button>
        <button id="no" onmouseover="moveButton()">No 😢</button>
    </div>

    <script>
        function yesClicked() {
            document.body.innerHTML = `
                <h1>Yay!! 💕</h1>
                <img class="gif" src="https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif">
                <p>Best decision ever.</p>
            `;
        }

        function moveButton() {
            const button = document.getElementById("no");
            const x = Math.random() * window.innerWidth;
            const y = Math.random() * window.innerHeight;
            button.style.left = x + "px";
            button.style.top = y + "px";
        }
    </script>

</body>
</html>
