Have Played Card snap into correct position on the board depending on the combat range of the card 

example card:

```
export class Cow extends Card {
  constructor(scene) {
    super(scene);
    this.name = "cow",
    this.strength = 0,
    this.type = "Unit",
    this.row = 'Range',
    this.image = 'cow'
  }
}
```

this.row represents the range of the card 

the switch statement below determines the y value in which the card should snap to depends on card.row value

```
                    let yValue;
                    let xOffset = 0;
                    switch (card.row) {
                        case 'Close':
                            yValue = 560;
                            scene.GameHandler.opponentClose.push(card);
                            xOffset = scene.GameHandler.opponentClose.length;
                        break;
                        case 'Range':
                            yValue = 458;
                            scene.GameHandler.opponentRange.push(card);
                            xOffset = scene.GameHandler.opponentRange.length;
                            break;
                        case 'Siege':
                            yValue = 355;
                            scene.GameHandler.opponentSiege.push(card);
                            xOffset = scene.GameHandler.opponentSiege.length;
                        break;
                        default:
                        console.log(`SocketHandler Switch Statement Problem`);
                    }

                        scene.GameHandler.opponentField.push(card)
                        scene.GameHandler.opponentHand.shift().destroy();
                        scene.DeckHandler.dealCard(425 + 70 * xOffset, yValue, cardName, "opponentCard").setCrop(0, 0, 300, 370).inPlay=true
                }
            }
        })
    }
}
```

the drop zone seen above is pre-made in its own zone handler file as seen below:
where the a new zone is rendered with certain coordinates as well as an outline with its own style to be able to drop the cards inside of it

          export default class ZoneHandler {
          constructor(scene) {
          this.renderZone = () => {
              let dropZone = scene.add.zone(765, 760, 615, 300).setRectangleDropZone(615, 300);
              dropZone.setData({
                  "cards": 0
              });
              return dropZone;
              }
              this.renderOutline = (dropZone) => {
               let dropZoneOutline = scene.add.graphics();
                dropZoneOutline.lineStyle(4, 0xff69b4);
                dropZoneOutline.strokeRect(dropZone.x - dropZone.input.hitArea.width / 2, dropZone.y - dropZone.input.hitArea.height / 2,            dropZone.input.hitArea.width, dropZone.input.hitArea.height)
                dropZone.setData("outline", dropZoneOutline);
             }
          }
          }
