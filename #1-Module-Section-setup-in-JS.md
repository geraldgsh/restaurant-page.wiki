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
<br><br>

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

# Using recursive JS to build a list

```html
<div class='menu-content'>
            <div class='row'>
              <div class='col-lg-3 col-md-3 col-sm-3 col-xs-12'>
                <div class='dish-img'><a href='https://thewoksoflife.com/baobing-chinese-shaved-ice/'><img src='media/shaved-ice.png' alt='' class='img-circle'></a></div>
              </div>
              <div class='col-lg-9 col-md-9 col-sm-9 col-xs-12'>
                <div class='dish-content'>
                  <h5 class='dish-title'><a href='#'>Baobing Shaved Ice</a> </h5>
                  <span class='dish-meta'>Mango / Taro / Red Bean</span>
                  <div class='dish-price'>
                    <p>$7</p>
                  </div>
                </div>                  
              </div>
            </div>
          </div>
```

<br>
to
<br><br>

```javascript
const menu = () => {
  const dessertItem = [
    {
      link: 'https://thewoksoflife.com/baobing-chinese-shaved-ice/',
      img: 'media/shaved-ice.png',
      title: 'Baobing Shaved Ice',
      meta: 'Mango / Taro / Red Bean',
      price: '$7'
    }
.
.

dessertItem.forEach((dessert) => {
    const menuContent = document.createElement('div');
    menuContent.classList.add('menu-content');
    menuBlock3.appendChild(menuContent);

    const row = document.createElement('div');
    row.classList.add('row');
    menuContent.appendChild(row);

    const col9 = document.createElement('div');
    col9.classList.add('col-lg-3', 'col-md-3', 'col-sm-3', 'col-xs-12');
    row.appendChild(col9);

    const dishImg = document.createElement('div');
    dishImg.classList.add('dish-img');
    col9.appendChild(dishImg);

    const aTag = document.createElement('a');
    aTag.setAttribute('href', dessert.link);
    dishImg.appendChild(aTag);

    const img = document.createElement('img');
    img.setAttribute('src', dessert.img);
    img.setAttribute('alt', dessert.title);
    img.classList.add('img-circle');
    aTag.appendChild(img);

    const col10 = document.createElement('div');
    col10.classList.add('col-lg-9', 'col-md-9', 'col-sm-9', 'col-xs-12');
    row.appendChild(col10);

    const dishContent = document.createElement('div');
    dishContent.classList.add('dish-content');
    col10.appendChild(dishContent);

    const dishTitle = document.createElement('h5');
    dishTitle.classList.add('dish-title');
    dishTitle.innerHTML = `<a href='#'>${dessert.title}</a>`;
    dishContent.appendChild(dishTitle);

    const dishLink = document.createElement('a');
    dishLink.setAttribute('href', '#');
    dishLink.inner = dessert.title;
    dishTitle.appendChild(dishLink);

    const dishMeta = document.createElement('span');
    dishMeta.classList.add('dish-meta');
    dishMeta.innerHTML = dessert.meta;
    dishContent.appendChild(dishMeta);

    const dishPrice = document.createElement('div');
    dishPrice.classList.add('dish-price');
    dishContent.appendChild(dishPrice);

    const priceTag = document.createElement('p');
    priceTag.innerHTML = dessert.price;
    dishPrice.appendChild(priceTag);
  });
  return foodlist;
};
export default menu;
}
```