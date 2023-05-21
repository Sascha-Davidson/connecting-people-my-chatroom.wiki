In deze website heb ik allemaal leuke javascript functies toegevoegd.
- socket.io
- horizontale scroll bar
- emoji's toevoegen aan mijn text balk

## plaats icons in input
Mijn broertje [Calvin](https://github.com/Calvin-Davidson) heeft mij geholpen om deze functie mooier te schrijven. Ik had eerst een methode dat ik ze kon laten inladen. Dit werkte, maar het zouden veel regels worden en veel D.R.Y. (Dont Repeat Yourself). Toen heeft mijn broertje me `for each` laten gebruiken, deze heb ik al een keer eerder gebruikt maar dan in een `ejs` besten. Zo ziet mijn volgende functie er uit:

```js
html
<div id="horizontal-scroll-balk" class="icons">
   <button class="icon" id="icon-1">
      <p>✌️</p>
   </button>
</div>

javascript
const icons = document.querySelectorAll(`.icon`);
icons.forEach(element => {
    let icon = element.querySelector(`p`).innerHTML;
    element.addEventListener(`click`, () =>{
        text.value += icon;
    })
});
```

## horizontale scrol balk
Ik heb zelf op [stack-overflow](https://stackoverflow.com/questions/18481308/set-mouse-wheel-to-horizontal-scroll-using-css/18481534#18481534?newreg=bb30b32263644c649082bf104b14674a) (van Calvin Guillot) een code gevonden om een horizontale scrol balk te laten werken. deze heb ik toegepast in mijn website. Het eenige verschil is dat hij het over de hele website doet en ik het alleen over een bepaalde div: 

```js
var item = document.querySelector("#horizontal-scroll-balk");

item.addEventListener("wheel", function (e) {
    if (e.deltaY > 0) item.scrollLeft += 100;
    else item.scrollLeft -= 100;
  });
```

## device detect

Ik heb ook een device detect geplaatst. De icons zijn leuk voor de computer maar op mobile & tablet zijn ze een beetje overbodig. Daarom laat ik de div niet zien als ze op een mobile/tablet device zijn maar wel op een pc/laptop:

```js
window.mobileAndTabletCheck = function() {
    let check = false;
    (function(a){if(/(android|bb\d+|meego).+mobile|avantgo|bada\/|blackberry|blazer|compal|elaine|fennec|hiptop|iemobile|ip(hone|od)|iris|kindle|lge |maemo|midp|mmp|mobile.+firefox|netfront|opera m(ob|in)i|palm( os)?|phone|p(ixi|re)\/|plucker|pocket|psp|series(4|6)0|symbian|treo|up\.(browser|link)|vodafone|wap|windows ce|xda|xiino|android|ipad|playbook|silk/i.test(a)||/1207|6310|6590|3gso|4thp|50[1-6]i|770s|802s|a wa|abac|ac(er|oo|s\-)|ai(ko|rn)|al(av|ca|co)|amoi|an(ex|ny|yw)|aptu|ar(ch|go)|as(te|us)|attw|au(di|\-m|r |s )|avan|be(ck|ll|nq)|bi(lb|rd)|bl(ac|az)|br(e|v)w|bumb|bw\-(n|u)|c55\/|capi|ccwa|cdm\-|cell|chtm|cldc|cmd\-|co(mp|nd)|craw|da(it|ll|ng)|dbte|dc\-s|devi|dica|dmob|do(c|p)o|ds(12|\-d)|el(49|ai)|em(l2|ul)|er(ic|k0)|esl8|ez([4-7]0|os|wa|ze)|fetc|fly(\-|_)|g1 u|g560|gene|gf\-5|g\-mo|go(\.w|od)|gr(ad|un)|haie|hcit|hd\-(m|p|t)|hei\-|hi(pt|ta)|hp( i|ip)|hs\-c|ht(c(\-| |_|a|g|p|s|t)|tp)|hu(aw|tc)|i\-(20|go|ma)|i230|iac( |\-|\/)|ibro|idea|ig01|ikom|im1k|inno|ipaq|iris|ja(t|v)a|jbro|jemu|jigs|kddi|keji|kgt( |\/)|klon|kpt |kwc\-|kyo(c|k)|le(no|xi)|lg( g|\/(k|l|u)|50|54|\-[a-w])|libw|lynx|m1\-w|m3ga|m50\/|ma(te|ui|xo)|mc(01|21|ca)|m\-cr|me(rc|ri)|mi(o8|oa|ts)|mmef|mo(01|02|bi|de|do|t(\-| |o|v)|zz)|mt(50|p1|v )|mwbp|mywa|n10[0-2]|n20[2-3]|n30(0|2)|n50(0|2|5)|n7(0(0|1)|10)|ne((c|m)\-|on|tf|wf|wg|wt)|nok(6|i)|nzph|o2im|op(ti|wv)|oran|owg1|p800|pan(a|d|t)|pdxg|pg(13|\-([1-8]|c))|phil|pire|pl(ay|uc)|pn\-2|po(ck|rt|se)|prox|psio|pt\-g|qa\-a|qc(07|12|21|32|60|\-[2-7]|i\-)|qtek|r380|r600|raks|rim9|ro(ve|zo)|s55\/|sa(ge|ma|mm|ms|ny|va)|sc(01|h\-|oo|p\-)|sdk\/|se(c(\-|0|1)|47|mc|nd|ri)|sgh\-|shar|sie(\-|m)|sk\-0|sl(45|id)|sm(al|ar|b3|it|t5)|so(ft|ny)|sp(01|h\-|v\-|v )|sy(01|mb)|t2(18|50)|t6(00|10|18)|ta(gt|lk)|tcl\-|tdg\-|tel(i|m)|tim\-|t\-mo|to(pl|sh)|ts(70|m\-|m3|m5)|tx\-9|up(\.b|g1|si)|utst|v400|v750|veri|vi(rg|te)|vk(40|5[0-3]|\-v)|vm40|voda|vulc|vx(52|53|60|61|70|80|81|83|85|98)|w3c(\-| )|webc|whit|wi(g |nc|nw)|wmlb|wonu|x700|yas\-|your|zeto|zte\-/i.test(a.substr(0,4))) check = true;})(navigator.userAgent||navigator.vendor||window.opera);
    return check;
  };

if (window.mobileAndTabletCheck ()) {
    document.querySelector(`.icons`).style.display = "none";
}
```

Ik weet niet wat de `(function(a){if(/(.....` doet, maar mijn broertje zij dat ik het er in moest laten staan.

## socket.io
Ik heb mijn website geladen met socket.io. Dit heb ik gedaan door de presentatie van Justus terug te kijken hoe ik dit doe. Ik heb wat kleine opstart problemen met node maar dat is mij gelukt op te losen. ik wilde naar de voorbeeld van justus bekijken, maar deze kon ik niet vinden. zo ik heb alles over zitten schrijven van zijn video, blijkbaar heeft hij een eigen repo die gelinkt staat in de readme (staat onder [live code example](https://github.com/ju5tu5/barebonechat)(dit vind ik niet praktisch, omdat ik als eerst in de fork list kijk). Ik heb de video opnieuw bekeken zo ik begrijp ongeveer wat er gebeurt. Het werkt, verder is alleen de styling belangrijk (ik doe niets bijzonders met het stijlen).

### server
```js
//de dingen die je moet importeren
import * as path from "path";
import { Server } from "socket.io";
import { createServer } from "http";
import express from "express";

//dit is een vertakking om express als http server te laten werken
const app = express();
const http = createServer(app);
const ioServer = new Server(http);

//link naar mijn public map
app.use(express.static(path.resolve("public")));

//socket.io code
//wanneer iemand connect met de server/webpage
ioServer.on(`connection`, (client) => {
  //laat de message zien
  client.on(`message`, (message) => {
    //laat jou een message toevoegen/schrijven
    ioServer.emit(`message`, message);
  });
//wanneer iemand disconnect hoef het niet te doen
  client.on(`disconnect`, () => {
  });
});
```
### local javascript
```js
//connect local javascript met server
let ioServer = io()
//zoekt de ul die in mijn section zit
let messages = document.querySelector(`section ul`)
//dit in mijn text input on een zin te schrijven
let input = document.querySelector(`input`)

//laat je iets posten als je de formulier submit
document.querySelector(`form`).addEventListener(`submit`, (event) =>{
    event.preventDefault()
    
    //laat de input de value wezen dat je zelf schrijft
    if (input.value){
        ioServer.emit(`message`, input.value)
        input.value = ``
    }
})

//maak een functie aan
ioServer.on(`message`, (message) =>{
    addMessage(message)
})

//voegd de message toe aan message
function addMessage(message){
    //maak een li aan waar de massage in word geplaatst
    messages.appendChild(Object.assign(document.createElement(`li`), { textContent: message }))
    //zorgt er voor dat de message automatisch naar boven scrollen
    messages.scrolltop = messages.scrollHeight
    messages.scrollTo(0, messages.scrollHeight);
}
```