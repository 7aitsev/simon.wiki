```
fmpeg -ss 2.6 -t 1.3 -i MVI_7035.MOV -i palette.png \
-filter_complex “fps=15,scale=400:-1:flags=lanczos[x];[x][1:v]paletteuse” sixthtry.gif
```

```
fmpeg -ss 2.6 -t 1.3 -i output.mp4 -i palette.png \
-filter_complex “fps=15,flags=lanczos[x];[x][1:v]paletteuse” sixthtry.gif
```

```
ffmpeg -ss 0.5 -i output.mp4 -vf \ fps=12,scale=780:-1:flags=lanczos,palettegen palette.png
```

```
ffmpeg -ss 0.4 -i output.mp4 -i palette.png \
-filter_complex "fps=15,scale=780:-1:flags=lanczos[x];[x][1:v]paletteuse" sixthtry.gif
```