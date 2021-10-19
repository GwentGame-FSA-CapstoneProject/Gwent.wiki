this feature enables the game to end once a player wins 2 rounds out of 3, once the game is over a new scene is displayed with an appropriate message

once the playerWon message is received twice and a player has won 2 rounds the sockets will emit the endGame message to the socket handler 
```javascript
            socket.on('playerWon', function (socketId) {
            players[socketId].roundsWon++;
            console.log(players[socket.id].roundsWon);
            if (players[socketId].roundsWon === 2){
            io.emit('endGame', socketId)
            }
            });
```
once we receive the endgame message we will start a new scene depending whether the player won or lost

           scene.socket.on('endGame',(socketId)=>{
            if (socketId === scene.socket.id) {
                scene.scene.start('GameWon')
            }else {
                scene.scene.start('GameLost')
            }
            })

for example if the player has won the following scene will start 
this scene will load a victory image as well as some text to display that the user won 

      export default class GameWon extends Phaser.Scene
      {
      constructor(){
      super('GameWon')
      }
      preload()
     { 
      this.load.image('queen','/assets/queen.jpg')
     }
     create()
     {
      this.add.image(640,1000,'queen')
      this.add.text(640,200,'You Won!',{
     fontSize: 90,
      color: 'DarkGoldenRod'
     }).setOrigin(0.5)
     }
     }

