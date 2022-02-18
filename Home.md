Welcome to the Click_Carrot_Game wiki!

`gameBtn.addEventListener('click', ()=> {
  // 게임이 시작됐다면 게임을 멈추면되고, 게임이 멈춘다면 게임을 시작하면됨. 
  if(started) {
    stopGame();
  } else {
    startGame();
  }
  started = !started;  //started가 true라면 반대인 false가 할당되고, false라면 true가 할당된다. 
});`