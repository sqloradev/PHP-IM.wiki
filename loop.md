1)for loop

<?php

for $i=1;$i<=10;$i++)

{
echo ($i"<br>"); 
}

?>
<br> break-line tag is used in double quotes " "to break the output in readable fashion.

try to run this script after saving on ur localhost server.

2) While loop (sister loop for FOR loop)
   .dot is used in echo statement.string concatenation operator is used.
    the vale of i is added one after the otherupto infinity
<?php
$i=1;
while ($i<=10)
{
echo "the value of i is ".$i"<br>";
}
?>

now try the same script with increment(++) operator the same program

<?php
$i=1;
while ($i<=10)
{
echo "the value of i is ".$i"<br>";
$i++;
}
echo "end of while loop"
?>
check the program by changing variables

now try with do...while loop

<?php

$num=1;
$name="alex";

do
{
echo $num."<br>";
$num++;
if ($num >=10)
$name = "Garry";
}
while ($name == "Peter"

?>

3)  script using  if...else statement

<? php

if ($i<=10)
{
echo "value of i is lesser than than 10";
}
?>

step2:
now try using html tags using same script using // comment line tag

<? php
<b> // checking the value of i <b>
/* this is my first line
this is my second line
this is my third line
*/
if ($i<=10)
{
echo "value of i is lesser than than 10";
}
?>

4ths step:

<? php
// checking the if else statement

$a=1;
$b=2;

if($a>$b)
echo "a is bigger than b <br>";
esle if($b>$a)
echo "b is bigger than a<br>";
else " may be equal";
?>
save and run the script and try by changing variables.

4)  tables and PHP

  using table tag from html

<table='1'>
<tr>
<td> hello </td>
<td> we ar using tables/<td>
</tr>
<tr>
<td bgcolro="blue"> hello1 </td>
<td> we ar using tables/<td>
</tr>
<tr>
<td> hello2 </td>
<td> we ar using tables/<td>
</tr>
<tr>
<td> hello 3</td>
<td> we ar using tables/<td>
</tr>
</table>

step2:
<table border='1'>
<?php 
$oddcolor="red";
$evencolor="blue";
for($i=1;$i<=10;$i++)
{
if ($i%/2==0)
$bgcolor=$evencolor;
else
$bgcolor=$oddcolor;

echo "<tr bgcolor="$bgcolor"><td> this is our table example</td></td> check the bg color </td></tr>";

}
?>
</table>


6)GET variable and POST Variable

It takes submitted data from a form from html 

<?php

echo $_GET['myname'];
?>

save this in php and try to run the script under get.php
in address bar on internet explorer after get.php address
type ?myname=Adam and press enter, please not hear you 
can use any data type such as letters,strings and number! try it u never knw hw u can contribute to changing the 
open source code.

Now create a form in a GET method under HTML format and save, use the above created GET.php script by calling
it in action, use My name as input text and use submit 
button

use 
<html>
<form action='get.php" method="GET">
<input type='text' name='myname'><br>
<input type='submit' value='click here'>
</form>
</html>

<? php
$name= $_GET['myname'];
echo "hello, $name.";
?>

save and try to run this script

now i want to get rid of hello ,upgrade above php code

<? php
$name= $_GET['myname'];
if ($name)
echo "hello, $name.";
?>
save and run the script.

now lets with POST VARIABLE: its oppsoite of get variable

<html>
<form action='post.php" method="POST">
<input type='passowrd' name='passowrd'><br>
<input type='submit' value='click here'>
</form>
</html>

<? php
$name= $_post['password'];
echo "hello, $name.";
?>

save and run the script , NOW upgrade the codes with if statement

<? php
$password= $_post['password'];
if ($password)
echo "thanks for logging in, $password.";
?>
save and run the script.

7) HTML form input in PHP (tt)
   
Step1:

<form action="get.php" method="post">
username:<input type="text"
name="username"><br>
password:<input type="password" name="pass"> <br>
<input type="submit" name="submit" value ="click to login"
</form>

save in HTML extension
I am using SUBMIT button for posting 
step 2:

<?php 
$username = $_post['username'];
$password =$_post['pass'];
echo "your username is:".$username."<BR>";
echo "your password is:".$password."<BR>";

?>

save in PHP extension

step 3: try this !

<? php
print_r($_post);
?>