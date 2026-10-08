# AI Video Surveillance

Runs object detection over a video, frame by frame, the way a smart CCTV system would. Each detected person, car or object gets a labelled bounding box.

**[Live demo →](https://ayanprakash35.github.io/Video-analyser/)**

## Features

- Frame-by-frame detection with the **COCO-SSD** model
- Labels and confidence scores drawn on the video
- Live count of detected objects

## How to use

Open the page and press **Start**. The sample video loops while the model annotates it. Swap `video.mp4` for your own clip to analyse something else.

## Built with

[p5.js](https://p5js.org/), [ml5.js](https://ml5js.org/) (COCO-SSD)

## Run it locally

The webcam needs a page served over `http://localhost` (not opened as a file):

```bash
git clone https://github.com/Ayanprakash35/Video-analyser.git
cd Video-analyser
python3 -m http.server 8000
```

Then open <http://localhost:8000> and allow camera access.

Everything runs in the browser. No video leaves your machine.
