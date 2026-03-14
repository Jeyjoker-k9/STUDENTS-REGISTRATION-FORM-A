<!DOCTYPE html>
<html>
<head>
<title>Student Registration Form</title>

<style>
label{
border:2px solid black;
padding:5px;
font-weight:bold;
}
</style>

</head>

<body>

<img src="https://cdn-icons-png.flaticon.com/512/3135/3135755.png" width="100">

<h2>Student Registration Form</h2>

<form>

<label>Name:</label><br>
<input type="text" name="name"><br><br>

<label>Email Address:</label><br>
<input type="email" name="email"><br><br>

<label>Date of Birth:</label><br>
<input type="date" name="dob"><br><br>

<label>Gender:</label><br>
<input type="radio" name="gender"> Male
<input type="radio" name="gender"> Female<br><br>

<label>Hobbies:</label><br>
<input type="checkbox" name="hobby"> Reading
<input type="checkbox" name="hobby"> Sports
<input type="checkbox" name="hobby"> Music<br><br>

<label>Main Course/Subject:</label><br>
<select name="course">
<option>Information Technology</option>
<option>Computer Science</option>
<option>Business IT</option>
</select><br><br>

<input type="submit" value="Submit">
<input type="reset" value="Reset">

</form>

</body>
</html>
