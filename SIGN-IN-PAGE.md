<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- CSS only -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-+0n0xVW2eSR5OomGNYDnhzAbDsOXxcvSN1TPprVMTNDbiYZCxYbOOl7+AMvyTG2x" crossorigin="anonymous">
<!-- JavaScript Bundle with Popper -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-gtEjrD/SeCtmISkJkNUaaKMoLD0//ElJ19smozuHV6z3Iehds+3Ulb9Bn9Plx0x4" crossorigin="anonymous"></script>
<link rel="stylesheet" href="style.css">
    <title>sign in</title>
</head>
<body>
    <div class="form">
        <h1>SIGN IN FROM</h1>
        <P>Please fill all forms to get signed in to our site</P>

        <form action="index2.html">
           <div><label for="Name">Name</label>
            <input class="inpu" type="text" required placeholder="input name">
        </div>
        <div><label for="Surname">SurName</label>
            <input class="inpu" type="text" required placeholder="Uche">
        </div>
        <div><label for="Email">Email</label>
            <input class="inpu" type="email" required placeholder="uc@gmail.com">
        </div>
        <div><label for="Password">Password</label>
            <input class="inpu" type="password" required placeholder="password">
        </div>
      <p> <input type="checkbox" required name="checkbox">I agree to terms and privacy</p>
      <input class="btn" type="submit" value="Submit">
    </form>
    </div>
   
</body>
</html>