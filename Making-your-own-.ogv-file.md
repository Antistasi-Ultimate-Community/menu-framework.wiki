# You need some common sense and technical knowledge.

### Note: _ogv files tend to be lower quality than the source they come from (e.g. mp4)._

You may have noticed this with the custom videos I implemented. I do not currently know if there is a way to get them higher quality.

I have been using [FFmpeg](https://www.ffmpeg.org/download.html) to convert .mp4 to .ogv

I then made a folder and put the ffmpeg installation in there.

I used a batch file (fight me if needed) with these parameters:

```
bin\ffmpeg -i input.mp4 -q:v 10 output.ogv

pause
```