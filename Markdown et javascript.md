# Proteger une page web avec javascript

```javascript

<div class="myDIV">
html content
</div>


<script type="text/javascript">

var pwd = ['0000', '1111'];
var ze_doc = document.getElementById("myDIV");
ze_doc.style.display == "block";

var s ="";

while (pwd.indexOf(s) == -1)
///while (s!= "mypassword")
{
s=prompt("please enter your password");
if (pwd.indexOf(s) !== -1)
//if (s=="mypassword")
{
ze_doc.style.display = "none";
//window.location.href="correct.html"; //page to redirect if password entered is correct

}
else
{
alert("Incorrect password-Try again");
ze_doc.style.display == "block";
}
}

</script>
```