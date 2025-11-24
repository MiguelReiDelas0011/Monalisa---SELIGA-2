# Monalisa---SELIGA-2

function setup() {
  createCanvas(400, 400);
}
let olhoX;
let olhoY;

function draw() {
  background("#FF0303");
  fill("#04F3F");
  circle(200, 200, 300);
  fill("#F2F0");
  circle(150, 150, 60);
  circle(250, 150, 60);
  line(150, 270, 250, 235);
  fill("#3FF");
  triangle(200, 180, 170, 220, 220, 220);
  line(123, 115, 178, 113);
  line(225, 116, 279, 106); 


  olhoX = map(mouseX, 0, 400, 130, 170);
  olhoY = map(mouseY, 0, 400, 130, 170);

  circle(olhoX, olhoY, 10);
  circle(olhoX + 100, olhoY, 10); 
  if (mouseIsPressed) {
    console.log(mouseX, mouseY);
  }
}
// Feito por Miguel N°25 1°B. As linhas são parte do rosto (olhos boca e sombrancelhas), sendo a parte "fill" usada para colorir. 
