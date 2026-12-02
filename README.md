# Neon Snake – Neon Arcade

Tio klassiska arkadspel i webbläsaren (Snake, Tetris, Breakout, 2048, Pong, Memory,
Minesweeper, Simon, Flappy, TicTacToe). Inget konto, poängen stannar i webbläsaren.

- Live: https://neon-snake.shipholm.dev/

## Vad som ligger här

Appen laddades upp direkt till Shipholm utan att källkoden sparades. Det här repot är
därför **den byggda versionen**, hämtad från den live-appen 2026-12-02, plus en
nginx-Dockerfile så att Shipholm kan bygga och köra den igen.

```
index.html                 startsidan (Vite-utdata)
assets/index-*.js|.css     den byggda appen (minifierad)
assets/<Spel>-*.js         spelen, laddas när de öppnas
favicon.svg, og.png        ikon och delningsbild
robots.txt
Dockerfile, deploy/nginx.conf
```
