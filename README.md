# WT Skin Studio

Free editor for **War Thunder user skins** — works for any vehicle: planes, helicopters, tanks, ships, premium and marketplace vehicles.
Runs fully offline in your browser. No game files are included or uploaded anywhere.

**[RU]** Бесплатный редактор пользовательских камуфляжей War Thunder для любой техники. Работает без интернета, прямо в браузере.

## Как пользоваться (RU)
1. Скачай `index.html` (или весь архив) и открой его двойным щелчком. Лучше в Chrome или Edge.
2. В игре выбери технику → «Внешний вид» → кнопка с волшебной палочкой («Создать пример камуфляжа»). Игра создаст папку `template_...` в `War Thunder/UserSkins`.
3. В редакторе нажми **«Открыть шаблон»** и выбери эту папку (или перетащи её в окно).
4. Добавь **фон на всю текстуру**, **картинки / персонажей** или **заливку цветом**. Картинки таскай мышью, колесо мыши приближает вид, Shift+колесо меняет размер картинки, Ctrl+Z отменяет.
5. Впиши название скина и нажми **«Сохранить в папку UserSkins»** (выбери папку `UserSkins` игры) или **«Скачать ZIP»** и распакуй его в `UserSkins`.
6. В игре перезайди в «Внешний вид» и выбери свой скин в списке пользовательских камуфляжей. Его видишь только ты.

## How to use (EN)
1. Download `index.html` and open it (Chrome or Edge recommended).
2. In game: pick a vehicle → Customization → magic wand button (“Create camouflage example”). The game creates a `template_...` folder in `War Thunder/UserSkins`.
3. Click **Open template** and pick that folder (or drop it into the window).
4. Add a **background**, **pictures / characters** or a **colour fill**. Drag to move, wheel to zoom, Shift+wheel to resize, Ctrl+Z to undo.
5. Enter a skin name and click **Save into UserSkins folder**, or **Download ZIP** and unpack it into `UserSkins`.
6. Re-open Customization in game and pick your skin. User skins are visible only to you.

## Host it yourself
Push this folder to a GitHub repository → Settings → Pages → Deploy from branch `main` / root. The editor will be at `https://<user>.github.io/<repo>/`.

## Notes
- Supports TGA (8/24/32-bit, RLE), PNG and JPG templates. DDS is not supported.
- Normal maps (`*_n`) and other files are copied unchanged.
- “Keep panel lines…” multiplies your layers by the template's light/shadow, so seams and rivets stay visible.
- Projects can be saved as `.wtss.json` and opened later (open the template first).
- Use only pictures you made yourself or that are free to use.

*Not affiliated with or endorsed by Gaijin Entertainment. War Thunder is a trademark of Gaijin Entertainment. This repository contains no game files.*

License: MIT
