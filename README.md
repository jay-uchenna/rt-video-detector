# rt-video-detector

Real-time object detection on live video, written in C++ with GStreamer and ONNX Runtime.

The program takes a video source (file, webcam, or RTSP camera), runs YOLOv8 on each
frame, draws the detections, and writes the result to a file, a window, or a network
stream (RTP, RTSP, HLS, or WebRTC to a browser). It also reports how long each stage
of the pipeline takes, so performance changes can be measured rather than guessed.

## Why

Most object detection examples are a Python loop that reads a frame, runs a model, and
shows the result. That works for a demo but hides the problems a real video system has
to solve: decoding efficiently, keeping latency low when inference is slower than the
camera, and not leaking resources over hours of runtime.

This project tackles those problems directly in C++.

## Design

The pipeline runs in three threads connected by bounded queues:

```
capture (GStreamer)  ->  inference (ONNX Runtime)  ->  output (GStreamer)
```

- **Capture.** A GStreamer pipeline decodes the source and hands frames to the
  application through `appsink`.
- **Inference.** Letterbox resize and normalization, model execution, output decoding,
  and non-maximum suppression. Pre- and post-processing are implemented in the project
  rather than taken from a library.
- **Output.** Detections are drawn and the frames are pushed back into GStreamer for
  encoding and output.

When inference can't keep up with a live source, the oldest frames are dropped so the
output stays current instead of falling further behind.

GStreamer objects are wrapped in RAII types, so ownership is explicit and nothing is
released by hand.

## Planned features

- File, webcam, and RTSP input
- File, window, RTP, RTSP, HLS, and WebRTC output
- YOLOv8n detection via ONNX Runtime (CPU, with optional CUDA)
- Per-stage timing, FPS, and end-to-end latency reporting
- Frame-dropping for live sources
- Unit tests for pre-processing and NMS
- Clean runs under AddressSanitizer and ThreadSanitizer
- CI build and test, and a Docker image

Later:

- Multiple camera streams
- Object tracking
- A GStreamer plugin element (`... ! yolodetect ! ...`)
- A TensorRT backend

## Building

Requirements: CMake, a C++20 compiler, GStreamer 1.x (base, good, and app plugins),
ONNX Runtime, OpenCV, and GoogleTest.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/rt-video-detector --input video.mp4 --model yolov8n.onnx --output out.mp4
```

## Performance

Results will be added here with the hardware they were measured on.

| Configuration       | Pre (ms) | Inference (ms) | Post (ms) | FPS | Latency (ms) |
|---------------------|----------|----------------|-----------|-----|--------------|
| CPU, single thread  |          |                |           |     |              |
| CPU, pipelined      |          |                |           |     |              |
| CUDA, pipelined     |          |                |           |     |              |

## Status

In progress.
