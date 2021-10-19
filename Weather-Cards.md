Weather cards are different from Unit cards in that they turn static game effects on/off and do not remain on the board after being played.

When a card is played the InteractiveHandler matches the name of the played card against an array to check if the card is a weather card or not.
```
let gameHandler = scene.GameHandler;
if (gameHandler.isMyTurn && gameHandler.gameState === 'Ready' && gameHandler.playerPassed === false){
   let weather = ['biting_frost', 'clear_weather', 'impenetrable_fog', 'skellige_storm', 'torrential_rain'];
   if(weather.includes(gameObject.data.values.name)){
       scene.WeatherHandler.weatherPlayed(gameObject.data.values.name);
       scene.socket.emit('cardPlayed', gameObject.data.values.name, scene.socket.id);
       gameObject.setVisible(false).setInteractive(false);//destroying them causes a bug with the pointer off function
   }else {...
```
 