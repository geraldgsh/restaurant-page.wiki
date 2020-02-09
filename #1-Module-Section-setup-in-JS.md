# Writing HTML with DOM appendage, classlist.add & tag creation

```html
  <div class='foodlist content' id='menu'>
    <div class='container'>
      <div class='row'>
      </div>
  </div>
</div>
```

<br>
to
<br>

```javscript
  const foodlist = document.createElement('div');
  foodlist.id = 'menu';
  foodlist.classList.add('foodlist', 'content');
  const container = document.createElement('div');
  container.classList.add('container');
  foodlist.appendChild(container);

  const row1 = document.createElement('div');
  row1.classList.add('row');
  container.appendChild(row1);
```

