# 素材來源與授權

| 檔案 | 原始素材 | 作者／來源 | 授權 | 修改 |
| --- | --- | --- | --- | --- |
| public/img/concrete.webp | free concrete texture, seamless libeskind | seier+seier（Flickr） | CC BY 2.0 | 調色（沿用時間總局網站處理過的版本） |
| public/img/paper.webp | Old Paper Texture | Sarai \| Fotography（Flickr） | CC BY 2.0 | 無（畫面上用半透明紙色蓋過） |

字型透過 npm 的 Fontsource 套件載入，都是 SIL Open Font License 1.1：

- Noto Serif TC、Noto Sans TC（Google）
- Big Shoulders Display（Patric King）

# 素材授權

## 敵人圖示：game-icons.net

戰鬥畫面的敵人立牌用的是 [game-icons.net](https://game-icons.net) 的圖示，授權是 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)，可以商用、可以修改，條件是署名。原型裡只改了顏色（改成米白剪影），沒有改形狀。

取得方式：npm 套件 `@iconify-json/game-icons` 1.2.4（Iconify 整理的同一套圖示），用 `scripts/gi_extract.py` 只挑出用得到的 35 個，存成 `src/ui/enemy-icons.ts`；作者對照 game-icons 的 GitHub 原始檔（`game-icons/icons`）。要換圖示就改腳本裡的 `PICK` 再跑一次。

標題畫面底下有署名。正式版要在製作人員名單也列上。

| 敵人 id | 圖示 | 作者 |
| --- | --- | --- |
| massTester | [robot-golem](https://game-icons.net/1x1/lorc/robot-golem.html) | Lorc |
| probe | [beam-satellite](https://game-icons.net/1x1/delapouite/beam-satellite.html) | Delapouite |
| drone | [delivery-drone](https://game-icons.net/1x1/delapouite/delivery-drone.html) | Delapouite |
| welder | [flamethrower](https://game-icons.net/1x1/delapouite/flamethrower.html) | Delapouite |
| lockTower | [radio-tower](https://game-icons.net/1x1/delapouite/radio-tower.html) | Delapouite |
| twinA | [robot-antennas](https://game-icons.net/1x1/delapouite/robot-antennas.html) | Delapouite |
| twinB | [robot-grab](https://game-icons.net/1x1/delapouite/robot-grab.html) | Delapouite |
| rogueProto | [battle-mech](https://game-icons.net/1x1/delapouite/battle-mech.html) | Delapouite |
| chipWaiter | [two-coins](https://game-icons.net/1x1/delapouite/two-coins.html) | Delapouite |
| monk | [monk-face](https://game-icons.net/1x1/delapouite/monk-face.html) | Delapouite |
| reveler | [carnival-mask](https://game-icons.net/1x1/delapouite/carnival-mask.html) | Delapouite |
| puppet | [puppet](https://game-icons.net/1x1/lorc/puppet.html) | Lorc |
| dealer | [poker-hand](https://game-icons.net/1x1/lorc/poker-hand.html) | Lorc |
| elder | [cowled](https://game-icons.net/1x1/lorc/cowled.html) | Lorc |
| pilgrim | [duality-mask](https://game-icons.net/1x1/lorc/duality-mask.html) | Lorc |
| scout | [spy](https://game-icons.net/1x1/delapouite/spy.html) | Delapouite |
| starPriest | [cultist](https://game-icons.net/1x1/lorc/cultist.html) | Lorc |
| bridgeEcho | [echo-ripples](https://game-icons.net/1x1/lorc/echo-ripples.html) | Lorc |
| sweeper | [broom](https://game-icons.net/1x1/delapouite/broom.html) | Delapouite |
| heavyGuard | [riot-shield](https://game-icons.net/1x1/lorc/riot-shield.html) | Lorc |
| chanter | [star-formation](https://game-icons.net/1x1/delapouite/star-formation.html) | Delapouite |
| lance | [sun-spear](https://game-icons.net/1x1/delapouite/sun-spear.html) | Delapouite |
| executor | [executioner-hood](https://game-icons.net/1x1/delapouite/executioner-hood.html) | Delapouite |
| timeBug | [centipede](https://game-icons.net/1x1/lorc/centipede.html) | Lorc |
| blindMirror | [mirror-mirror](https://game-icons.net/1x1/lorc/mirror-mirror.html) | Lorc |
| vine | [curling-vines](https://game-icons.net/1x1/lorc/curling-vines.html) | Lorc |
| polluter | [gooey-daemon](https://game-icons.net/1x1/lorc/gooey-daemon.html) | Lorc |
| assimilator | [tentacles-skull](https://game-icons.net/1x1/lorc/tentacles-skull.html) | Lorc |
| garden | [carnivorous-plant](https://game-icons.net/1x1/delapouite/carnivorous-plant.html) | Delapouite |
| reflection | [two-shadows](https://game-icons.net/1x1/lorc/two-shadows.html) | Lorc |
| abyss | [floating-tentacles](https://game-icons.net/1x1/delapouite/floating-tentacles.html) | Delapouite |
| saint | [custodian-helmet](https://game-icons.net/1x1/delapouite/custodian-helmet.html) | Delapouite |
| seedling | [sprout](https://game-icons.net/1x1/lorc/sprout.html) | Lorc |
| thorn | [thorny-vine](https://game-icons.net/1x1/lorc/thorny-vine.html) | Lorc |
| coreBranch | [tree-branch](https://game-icons.net/1x1/lorc/tree-branch.html) | Lorc |

## 其他

- 主任立牌、意圖圖示：程式畫的 SVG（`src/ui/director-art.ts`、`src/ui/stage-art.ts`），沒有外部素材。
- 字型：Noto Serif TC、Noto Sans TC（SIL OFL 1.1）、Big Shoulders Display（SIL OFL 1.1），透過 Fontsource 套件載入。

## 音效：Lumina SFX

戰鬥音效（`public/sfx/audio/`，16 種、每種 3 個變化的 WAV）用 [Lumina SFX](https://github.com/LuminaBench/lumina-sfx) 離線產生。授權允許用在個人和商業遊戲裡，免版稅、**不需要署名**；禁止把整套音效庫當成音效包、素材庫、訓練資料或 agent skill 再散布。原型只放了用到的 48 個檔案，各檔的種子和校驗碼在 `public/sfx/manifest.json`（產生工具的錄音來源署名也在裡面，保留這個檔）。

用到的音效：mechanical-ui-click、loadout-card-card-lift、card-reveal-flips-into-focus、dull-torso-hit-followed-by-cloth、flesh-impact、critical-hit-hard-ceramic-doublet、arcade-kill-confirm-dry-ceramic-stamp、energy-shield-block、loadout-card-slot-confirm、healing-spell-bloom、coin-counter-deposit-accept、loadout-card-deck-close、card-discard-closes-a-turn、loadout-card-fan-deck、quest-completed-chime、book-cover-shut。對應的遊戲事件在 `src/ui/sfx.ts`。
