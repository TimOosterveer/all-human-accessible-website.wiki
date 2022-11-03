## Intro

Tijdens het bouwen heb ik eigenlijk meer functies toegevoegd om mijn website toegankelijker te maken, dit was ook een vraag van Vervoerregio Amsterdam.

### Button to-top

Een van de problemen waar Vervoerregio Amsterdam tegen aan liep is dat er geen knop was waarmee je snel naar het begin van de pagina kon, zodat je niet helemaal omhoog hoeft te scrollen als je onderaan de pagina bent.

Daarom heb ik een button gebruikt zodat je snel naar boven kan als je onderaan de pagina bent.

Hierbij heb ik een icon gebruikt gemaakt van https://fontawesome.com/

```html
<script
src="https://kit.fontawesome.com/cadd5161ca.js"
crossorigin="anonymous"
></script>
```

``` html
<a href="#" class="to-top">
<i class="fa-solid fa-circle-arrow-up fa-4x"></i>
</a>
```

### Dark mode

Op mijn pagina kan je switchen van een lichte pagina naar een donkere pagina. Dit is gedaan met html, css en js. Omdat ik nog niet veel van javascript af weet heb ik gebruikt gemaakt van een website die dit uitlegt. De code is hetzelfde maar ik heb wel zelf het getypt om zo toch te begrijpen wat er gebeurd. 

https://dev.to/ananyaneogi/create-a-dark-light-mode-switch-with-css-variables-34l8


***


```js
const toggleSwitch = document.querySelector('.theme-switch input[type="checkbox"]');
const currentTheme = localStorage.getItem("theme");

if (currentTheme) {
  document.documentElement.setAttribute("data-theme", currentTheme);

  if (currentTheme === "dark") {
    toggleSwitch.checked = true;
  }
}

function switchTheme(e) {
  if (e.target.checked) {
    document.documentElement.setAttribute("data-theme", "dark");
    localStorage.setItem("theme", "dark");
  } else {
    document.documentElement.setAttribute("data-theme", "light");
    localStorage.setItem("theme", "light");
  }
}

toggleSwitch.addEventListener("change", switchTheme, false);


```

