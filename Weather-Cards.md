Weather cards are different from Unit cards in that they turn static game effects on/off and do not remain on the board after being played.

When a card is played the InteractiveHandler matches the name of the played card against an array to check if the card is a weather card or not. It also emits a socket message so the server can notify the other player that a card has been played, and the opponents SocketHandler can also call the weatherPlayed method. 

```javascript
let gameHandler = scene.GameHandler;
if (gameHandler.isMyTurn && gameHandler.gameState === 'Ready' && gameHandler.playerPassed === false){
   let weather = ['biting_frost', 'clear_weather', 'impenetrable_fog', 'skellige_storm', 'torrential_rain'];
   if(weather.includes(gameObject.data.values.name)){
       scene.WeatherHandler.weatherPlayed(gameObject.data.values.name);
       scene.socket.emit('cardPlayed', gameObject.data.values.name, scene.socket.id);
       gameObject.setVisible(false).setInteractive(false);
   }else {...
```

If it is a weather card, the WeatherHandler weatherPlayed method will activate the effect of the card.

```javascript
this.weatherPlayed = (cardName) => {
            switch(cardName){
                case 'biting_frost':
                    this.frost = true;
                    scene.frost.setVisible(true).depth = 100;
                    break;
                case 'impenetrable_fog':
                    this.fog = true;
                    scene.fog.setVisible(true).depth = 100;
                    break;
                case 'torrential_rain':
                    this.rain = true;
                    scene.rain.setVisible(true).depth = 100;
                    break;
                case 'skellige_storm':
                    this.storm = true;
                    scene.storm.setVisible(true).depth = 100;
                    break;
                case 'clear_weather':
                    this.clearWeather();
                    break;
            }
        }
```

Finally the effects of the weather are taken into account during the calculation of the total strength in play in the GameHandler. All the weather effect reduce the strength of units in a certain row to 1. (Aside from Clear Weather, which turns all other weather off.) This is accomplished by adding up the length of the arrays containing all the units in a given row instead of adding up the individual strength of those units. 

```javascript
this.totalStrength = (close, range, siege) => {
            const reducer = (accu, currentUnit) => {
                return accu + currentUnit.strength
            }
            let total = 0;
            const weather = scene.WeatherHandler;
            
            if(weather.frost) 
                total += close.length;
            else
                total += close.reduce(reducer, 0);
            if(weather.fog === true || weather.storm === true) 
                total += range.length;
            else
                total += range.reduce(reducer, 0);
            if(weather.rain === true || weather.storm === true) 
                total += siege.length;
            else
                total += siege.reduce(reducer, 0);

            console.log('total:', total);
            return total;
        }
```

 