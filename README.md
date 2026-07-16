<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script>
        function restrict() {
        let age = Number(document.getElementById("age").value)
        if(age < 10){
           alert("NO!")}
        else {
           alert("OK")
           }
        }  
    </script>
</head>
<body>
    <label for="age">10+</label>
    <input type="number" name="age" id="age">
    <button onclick="restrict()">chek</button>
</body>
</html>
