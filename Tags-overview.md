## Current tags and commands

### HTML-like tags

#### Color tags: {W, {r, {x
Source: `<c c='fgbg'>ярко-зеленое сообщение</c>`

Result: `<span class='fgbg'>ярко-зеленое сообщение</span>`


#### Execute command: {hc ... {hx
Source: `<hc>look plaque</hc>`

Result: `<span class="manip-cmd" data-action="look plaque" data-echo="look plaque">look plaque</span>`

#### Show help article: {hh ... {hx
Source: `<hh>квестор</hh>`

Result: `<span class="manip-cmd" data-action="help квестор" data-echo="справка квестор">квестор</span>`


#### HTML hyper-link: {hl ... {hx
Source: `<hl>https://ya.ru</hl>`

Result: `<a target="_blank" class="manip-link" href="https://ya.ru">https://ya.ru</a>`

#### List skill group: {hg ... {hx
Source: `<hg>defensive</hg>`

Result: `<span class="manip-cmd" data-action="glist defensive" data-echo="группаумен defensive">defensive</span>`

#### Item drop-down menu
Source: `<m c='бросить $, надеть $' l='чинить $' id='5573732900'>хитрость лаеркаи</m>`

Result: 
```html
<span class="dropdown-norelative">
    <span class="dropdown-toggle" data-toggle="dropdown">хитрость лаеркаи</span>
    <span class="dropdown-menu">
        <a class="dropdown-item manip-item" data-action="бросить 5573732900" href="#">бросить </a>      
        <a class="dropdown-item manip-item" data-action="надеть 5573732900" href="#">надеть </a>      
        <div class="dropdown-divider"></div>
        <a class="dropdown-item manip-item" data-action="чинить 5573732900" href="#">чинить </a>      
   </span>
</span>
```
### Square-bracketed commands

