# Proteger une page web avec javascript

## Sommaire
- [Proteger une page web avec javascript](#proteger-une-page-web-avec-javascript)
  - [Sommaire](#sommaire)
  - [Inserer un bouton copier](#inserer-un-bouton-copier)
  - [Protection de l'accès d'une page par mot de passe](#protection-de-laccès-dune-page-par-mot-de-passe)
  - [Sommaire](#sommaire-1)

Le code javascript fonctionne lorsque le markdown est converti en HTML

## Inserer un bouton copier

Dans le document on peut inserer plusieur fois le code ci dessous.

```javascript
<p>
<textarea class="js-copytextarea" readonly="readonly" style="width:100%;background-color:black;color:white;" rows="1">
LE TEXTE QUI SERA COPIE
</textarea>
<br>
<button class="js-textareacopybtn">Copier</button>
</p>
<br>
```

Puis à la fin du document coller ce code :

```javascript
<script>
window.onload = function () {
  // Get all the elements that match the selector as arrays
  var copyTextareaBtn = Array.prototype.slice.call(document.querySelectorAll('.js-textareacopybtn'));
  var copyTextarea = Array.prototype.slice.call(document.querySelectorAll('.js-copytextarea'));

  // Loop through the button array and set up event handlers for each element
  copyTextareaBtn.forEach(function(btn, idx){
  
    btn.addEventListener("click", function(){
    
      // Get the textarea who's index matches the index of the button
      copyTextarea[idx].select();

      try {
        var msg = document.execCommand('copy') ? 'successful' : 'unsuccessful';
        console.log('Copying text command was ' + msg);
      } catch (err) {
        console.log('Whoops, unable to copy');
      } 
      
    });
    
  });
}
</script>
```

## Protection de l'accès d'une page par mot de passe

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

## Sommaire
- [Proteger une page web avec javascript](#proteger-une-page-web-avec-javascript)
  - [Sommaire](#sommaire)
  - [Inserer un bouton copier](#inserer-un-bouton-copier)
  - [Protection de l'accès d'une page par mot de passe](#protection-de-laccès-dune-page-par-mot-de-passe)
  - [Sommaire](#sommaire-1)
