this feature enables the players to play a full round of gwent and see who wins or loses the round depending on the total attacks of each player

in the code below the endOfRound function will compare the total attack of each player and decide who wins the round 

            this.endOfRound = (playerStr, OpponentStr) => {
            
            let playerWon = false;
            if(playerStr > OpponentStr){
                playerWon = true;
                console.log('you won the round!')
                this.playerRoundWins += 1;
                scene.socket.emit('playerWon', scene.socket.id);
            } else if (OpponentStr > playerStr){
                console.log('you lost the round!')
                this.opponentRoundWins += 1;
            }else {
                console.log('A draw!');
                this.playerRoundWins += 1;
                this.opponentRoundWins += 1;
                if(this.opponentRoundWins > 1){
                    scene.scene.start('GameLost'); 
                }else if (this.playerRoundWins > 1 ){
                    scene.scene.start('GameWon');
                }else{
                    scene.socket.emit('draw', scene.socket.id);
                }

            }
once the round is over the function will reset each players attack as well as clear the weather 

            this.playerField = [];
            this.opponentField = [];
            this.opponentClose = [];
            this.opponentRange = [];
            this.opponentSiege = [];
            this.playerClose = [];
            this.playerRange = [];
            this.playerSiege = [];
            scene.WeatherHandler.clearWeather();
            if(playerWon){
                this.isMyTurn = true;
            }else{
                this.isMyTurn = false;
            }
            this.playerPassed = false;
            scene.passTurn.setInteractive(true).setVisible(true);
           }
          }

once the round is over and the socket message is recieved we also need to clear the board by iterating over the phaser object and setting whatever has the inPlay property to be invisible

            scene.socket.on('endRound', () => {
            console.log("End of Round placeholder");
            let playerStr = gameHandler.totalStrength(gameHandler.playerClose, gameHandler.playerRange, gameHandler.playerSiege);
            let opponentStr = gameHandler.totalStrength(gameHandler.opponentClose, gameHandler.opponentRange, gameHandler.opponentSiege);
            scene.GameHandler.endOfRound(playerStr, opponentStr)
            for(let i=0;i<scene.children.list.length;i++){
                if(scene.children.list[i].inPlay){
                    scene.children.list[i].setVisible(false)
                }
            }
            scene.socket.emit('endRound');
        })
