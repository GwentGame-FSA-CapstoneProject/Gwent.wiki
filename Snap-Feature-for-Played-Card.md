Have Played Card snap into correct position on the board depending on the combat range of the card 

example card:

    `export class Cow extends Card {
     constructor(scene) {
     super(scene);
     this.name = "cow",
     this.strength = 0,
     this.type = "Unit",
     this.row = 'Range',
     this.image = 'cow'
     }
     }`



this.row represents the range of the card 

the switch statement below determines the y value in which the card should snap to depends on card.row value


                    switch (card.row) {
                        case 'Close':
                            yValue = 670;
                            gameHandler.playerClose.push(card);
                            xOffset = gameHandler.playerClose.length;
                            break;
                        case 'Range':
                            yValue = 770;
                            gameHandler.playerRange.push(card);
                            xOffset = gameHandler.playerRange.length;
                            break;
                        case 'Siege':
                            yValue = 875;
                            gameHandler.playerSiege.push(card);
                            xOffset = gameHandler.playerSiege.length;
                            break;
                        default:
                        console.log(`InteractiveHandler Switch Statement Problem`);
                    }
                    gameHandler.playerField.push(card);
                    gameObject.x = dropZone.x - 340 + xOffset * 70;
                    gameObject.y = yValue;
                    gameObject.setCrop(0, 0, 300, 370); //removes bottom text on card
                    scene.socket.emit('cardPlayed', gameObject.data.values.name, scene.socket.id);
                    scene.input.setDraggable(gameObject, false);
                }

the drop zone seen above is pre-made in its own zone handler file as seen below:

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
