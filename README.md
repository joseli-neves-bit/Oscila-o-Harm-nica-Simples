# Projeto: Oscilação Harmônica Simples 🔄🎶

Este projeto faz parte do curso de **Simulações Naturais na Khan Academy**.  
Ele demonstra como aplicar o conceito de **movimento harmônico simples** para oscilar a posição de um círculo.  
A cada quadro, a posição horizontal do círculo é calculada usando uma função seno, criando um movimento oscilatório suave.  

## Conceitos aplicados
- **Movimento harmônico simples (MHS)** com função seno.  
- **Amplitude** controlando a distância máxima da oscilação.  
- **Período** definindo o tempo de um ciclo completo.  
- **Transformações de matriz** (`translate`) para centralizar o movimento.  
- **Desenho geométrico** com linha e círculo representando a oscilação.  

## Código completo

```javascript
// Adapted from Dan Shiffman, natureofcode.com

angleMode = "radians";

var period = 120;     // length of one period in frames
var amplitude = 100;  // in pixels
stroke(0, 0, 0);
strokeWeight(2);
fill(127);
    
draw = function() {
    background(255);
    
    // Calculating horizontal location according to
    // formula for simple harmonic motion
    var x = amplitude * sin(TWO_PI * frameCount / period);
    pushMatrix();
    translate(width/2, height/2);
    line(0, 0, x, 0);
    ellipse(x, 0, 48, 48);
    popMatrix();
};
