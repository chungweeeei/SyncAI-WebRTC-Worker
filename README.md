# SyncAI WebRTC Worker

A Go-based WebRTC session core for real-time robot audio/video streaming: WHIP-style audio ingestion, WHEP-style video egress, and a duplex session carrying both on one peer connection, with GStreamer handling media capture and processing.

> **Architecture note** — this module is transitioning from a standalone HTTP
> service to an embeddable library. The Gin HTTP layer has been removed; the
> WHIP/WHEP endpoints will be served by a host application (Python/FastAPI)
> that calls into the Go session core through a c-shared library
> (`go build -buildmode=c-shared`).

## Features

- **WebRTC Sessions (Pion)**
  - Audio input session (WHIP-style): receives client audio tracks, processes them through GStreamer, and outputs RTP
  - Video output session (WHEP-style): sends H264 video + Opus audio tracks captured from the physical camera
  - Duplex session: camera out and browser microphone in over a single peer connection (one ICE/DTLS handshake)
- **Video Source**
  - Direct camera access (`VIDEO_DEVICE`, default `/dev/syncai/camera0`) via GStreamer (NVIDIA `nvv4l2h264enc` on supported hardware)
  - Or RTP/JPEG from the camera feeder (`VIDEO_FORMAT=rtpjpeg`), so ROS can stream the same camera at the same time
  - Or an RTSP stream another computer serves (`VIDEO_FORMAT=rtsp`, the Lynx M20's cameras), decoded by `nvv4l2decoder` and re-encoded to H.264
- **Audio Processing**
  - GStreamer audio pipeline with volume control

## Tech Stack

| Category | Technology |
|----------|------------|
| Language | Go 1.25 |
| WebRTC | Pion WebRTC v4 |
| Media Processing | GStreamer 1.20 (go-gst v1.0.0, pinned) |
| Containerization | Docker (Ubuntu 22.04 builder stage) |

## Requirements

- Go 1.25+
- GStreamer 1.0 development libraries (build) and runtime plugins (run)
- Docker (optional, for building)

> **Do not upgrade `go-gst`.** The deployment target (Ubuntu 22.04 robot
> container) ships GStreamer 1.20.3 with the NVIDIA Tegra elements built
> against it. Every go-gst release after v1.0.0 calls a 1.22-only symbol, so a
> library built against a newer GStreamer compiles fine and then fails to load
> in the host with `undefined symbol: gst_debug_message_get_id`. v1.0.0 is
> retracted upstream, so `go get -u` will try to move off it.

## Installation

### Build the shared library (for the Python/FastAPI host)

```bash
# Local build — outputs dist/libsyncai_worker.so and dist/libsyncai_worker.h
# (requires the GStreamer dev libraries below)
go build -buildmode=c-shared -o dist/libsyncai_worker.so ./cmd/lib

# Or via Docker (builds for Linux inside the builder stage)
docker-compose up build-lib
```

### GStreamer dependencies (Debian/Ubuntu)

```bash
sudo apt-get install -y \
    pkg-config \
    libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly
```

## Configuration

Configure via environment variables or `.env` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `AUDIO_RTP_PORT` | Audio RTP port | `5004` |
| `VIDEO_RTP_PORT` | Video RTP port | `5006` |
| `VIDEO_AUDIO_RTP_PORT` | Video audio track RTP port | `5007` |
| `AUDIO_VOLUME` | Playback gain for the WHIP branch; 1.0 is unity, above it amplifies and clips | `1.0` |
| `AUDIO_SINK` | Complete GStreamer sink element the WHIP branch plays into | `alsasink device=plughw:CARD=CD002AUDIO` |
| `STUN_SERVERS` | Comma-separated STUN server URLs | `stun:stun.l.google.com:19302` |
| `TURN_SERVERS` | Comma-separated TURN server URLs | |
| `TURN_USERNAME` | TURN authentication username | |
| `TURN_PASSWORD` | TURN authentication password | |
| `VIDEO_DEVICE` | V4L2 capture node | `/dev/syncai/camera0` |
| `VIDEO_FORMAT` | Source branch: `mjpeg` (v4l2src → nvjpegdec), `uyvy` (v4l2src → videoconvert) `rtpjpeg` (RTP/JPEG from the camera feeder → nvjpegdec) or `rtsp` (an RTSP stream → nvv4l2decoder) | `mjpeg` |
| `VIDEO_RTP_IN_PORT` | Port the `rtpjpeg` branch listens on (127.0.0.1); must match the feeder's `rtp_port` | `5008` |
| `VIDEO_RTSP_URL` | Stream the `rtsp` branch plays (e.g. `rtsp://10.21.31.103:8554/video1` on the M20); required by `rtsp` | |
| `VIDEO_RTSP_URL_2` | A second camera for `rtsp`, sent as a second video track to a client that offers a second video m-line (see below) | |
| `VIDEO_RTP_IN_PORT_2` | A second camera for `rtpjpeg`: the port its feeder sends to, sent like `VIDEO_RTSP_URL_2` | |
| `VIDEO_RTP_PORT_2` | Port the second camera's pipeline sends its RTP to | `5010` |
| `VIDEO_RTSP_CODEC` | What the RTSP stream carries: `h265` or `h264` | `h265` |
| `VIDEO_RTSP_LATENCY_MS` | `rtspsrc` jitter buffer in ms (its own default is 2000) | `50` |
| `VIDEO_WIDTH` | Capture width | `1280` |
| `VIDEO_HEIGHT` | Capture height | `720` |
| `VIDEO_FRAMERATE` | Capture framerate (fps) | `60` |
| `VIDEO_BITRATE` | H.264 bitrate (bps) | `4000000` |
| `VIDEO_AUTO_EXPOSURE` | `0` = Auto Mode, `1` = Manual Mode (UVC menu numbering) | `0` |
| `VIDEO_EXPOSURE` | Exposure time in 100 us units; applied only when `VIDEO_AUTO_EXPOSURE=1` | `330` |
| `VIDEO_AUTO_WB` | `1` = automatic white balance, `0` = manual | `0` |
| `VIDEO_WB_TEMP` | White balance temperature in K (2300–15000); applied only when `VIDEO_AUTO_WB=0` | `5200` |
| `VIDEO_GAIN` | Sensor gain | `1` |
| `VIDEO_BRIGHTNESS` | Sensor brightness | `16` |
| `VIDEO_POWER_LINE_FREQ` | Flicker correction: `0` disabled, `1` = 50 Hz, `2` = 60 Hz | `1` |
| `VIDEO_AUDIO_SRC` | Full GStreamer source element for the microphone branch; empty drops the branch | |

The video source is the camera at `VIDEO_DEVICE`. The default is a udev symlink
rather than `/dev/videoN` — each camera exposes two nodes, and probe order
decides which minor numbers they get.

### Sharing the camera with ROS (`VIDEO_FORMAT=rtpjpeg`)

A V4L2 capture device takes one streaming opener at a time, so a session that
opens the camera itself and a ROS node publishing the same camera cannot both
run — whichever starts second fails with `EBUSY`. With `VIDEO_FORMAT=rtpjpeg`
the worker opens no device at all: the camera feeder
([SyncAI-Robot-Camera-Feeder](https://github.com/chungweeeei/SyncAI-Robot-Camera-Feeder))
is the camera's only opener and sends its MJPEG, undecoded, as RTP/JPEG to
`127.0.0.1:$VIDEO_RTP_IN_PORT`. The branch is `udpsrc ! rtpjpegdepay !
nvjpegdec`, and everything from `nvjpegdec` on is the same as `mjpeg`.

In this mode:

- `VIDEO_DEVICE` and the sensor controls are ignored; the feeder writes the
  same controls with the same defaults.
- `VIDEO_FRAMERATE` should match what the feeder sends (60): it sets the
  encoder's IDR interval.
- A feeder that is not running is not an error — `udpsrc` simply receives
  nothing. The bus watcher logs `no RTP from the camera feeder` every 3 s while
  that lasts, so a black view has a log line explaining it.

### A camera served over RTSP (`VIDEO_FORMAT=rtsp`)

The Lynx M20's two cameras are not on this host: its perception board
(`10.21.31.103`) encodes them as H.265, 1280x720 at 30 fps, and serves them as
`rtsp://10.21.31.103:8554/video1` and `/video2`. The branch is
`rtspsrc protocols=tcp ! rtph265depay ! h265parse config-interval=-1 !
nvv4l2decoder`, and everything from `nvvidconv` on is the same as `mjpeg`.

- **Re-encoded, not passed through.** The WHEP track is H.264, browsers'
  H.265 WebRTC support is uneven, and the worker never answers a PLI — so only
  an encoder this pipeline owns can give a joining browser an IDR within half a
  second. The M20's own GOP is one second. The decode and the encode are both
  the Orin's hardware blocks.
- **`config-interval=-1` is required.** The M20 sends its VPS/SPS/PPS only in
  the SDP, never in-band. `nvv4l2decoder` ignores the parser's `codec_data`, so
  without the parser re-inserting them before every IDR it decodes nothing
  (`No valid frames decoded before end of stream`, and only at EOS).
- `VIDEO_FRAMERATE` should be the stream's rate (30 on the M20): it sets the
  encoder's IDR interval. `VIDEO_DEVICE` and the sensor controls are ignored.
- `VIDEO_FORMAT=rtsp` without `VIDEO_RTSP_URL`, or a codec other than
  `h265` / `h264`, is refused by `CreateVideoSession` before a pipeline is
  built. An unreachable stream is not: it is a `rtspsrc` ERROR in the log
  (the `video pipeline:` line before it names the URL).

#### Both cameras in one session (`VIDEO_RTSP_URL_2`)

`VIDEO_RTP_IN_PORT_2` does the same for `rtpjpeg` — the M20 with one camera
feeder node per camera (front on 5008, rear on 5018) — with everything below
holding for it, the second pipeline listening on that port.

With `VIDEO_RTSP_URL_2` set, a video session sends the second camera as a
**second H.264 track on the same peer connection** — one ICE/DTLS handshake,
and the console decides which of the two is the large view and which the
inset, swapping them without renegotiating.

- **The client asks for it** by offering two video m-lines
  (`addTransceiver("video", {direction: "recvonly"})` twice). The first video
  m-line, in the offer's order, gets `VIDEO_RTSP_URL` and the second
  `VIDEO_RTSP_URL_2`, wherever the audio line sits. Tell them apart by that
  order (`transceiver.mid`), not by track id.
- **A client that offers one video m-line** (today's console) gets the first
  camera alone, and the second pipeline is never started: an answer cannot add
  an m-line, so there is nowhere to send it.
- **The two cameras are two pipelines**, not two branches of one: an ERROR
  from either `rtspsrc` stops the pipeline it is in, and the rear camera
  dropping out must not take the front one with it. The microphone branch
  (`VIDEO_AUDIO_SRC`) rides on the first only.
- Same codec, latency, size and bitrate as the first camera, because either
  can be the large view. Measured on robot01: both M20 streams transcoded side
  by side at 30 fps with no errors.

`VIDEO_WIDTH` / `VIDEO_HEIGHT` / `VIDEO_FRAMERATE` must be a combination the
sensor actually advertises (`v4l2-ctl -d $VIDEO_DEVICE --list-formats-ext`); the
AR0234 offers 640x480 at 120/60 fps but **not** at 30. A pair it does not offer
fails as a `not-negotiated` error on the GStreamer bus, which the pipeline's bus
watcher logs — `SetState(PLAYING)` itself still returns success.

The sensor controls are written through `v4l2src extra-controls` at capture
start (by the two `v4l2src` branches), and they are not decorative. UVC control state lives in the camera
firmware and survives open/close, so a pipeline that sets nothing inherits
whatever the last process left behind — on this fleet that was manual exposure
at 4 ms and manual white balance frozen at 4000 K, an image so dark and so blue
it reads as a broken encoder. Note the two auto switches disagree on polarity:
`VIDEO_AUTO_EXPOSURE=0` and `VIDEO_AUTO_WB=1` both mean "automatic". Each
manual value is gated by its auto switch — the driver rejects the write while
the automatic mode is on, so the pipeline emits it only when that mode is off.

`VIDEO_AUDIO_SRC` is empty by default because the robot has no capture device
and the deployment container ships no `alsasrc` element; an audio branch that
cannot be parsed fails the whole pipeline string and takes the video with it.
The WHEP session still offers an Opus track when it is empty — the track simply
carries no packets.

## Session API

The host application creates and tears down WebRTC sessions through the
functions exported by `libsyncai_worker.so` (implemented in `cmd/lib`, backed
by the `internal/webrtc` package). Every export returns a JSON string —
`{"ok":true,...}` on success or `{"ok":false,"error":"..."}` on failure — that
the host must release with `FreeString`:

| Export | Description |
|--------|-------------|
| `InitWorker()` | Initialize GStreamer + load config from env/`.env`; call once before anything else |
| `CreateAudioSession(offerSDP)` | Create audio input session → `{"ok":true,"session_id":"...","answer_sdp":"..."}` |
| `DeleteAudioSession(id)` | Close audio session (unknown ID → not-found error) |
| `CreateVideoSession(offerSDP)` | Create video output session → same envelope as audio |
| `DeleteVideoSession(id)` | Close video session (idempotent — deleting an already-gone session succeeds) |
| `CreateDuplexSession(offerSDP)` | Create bidirectional session (camera out, mic in) → same envelope; offer must carry `m=video recvonly` + `m=audio sendrecv` |
| `DeleteDuplexSession(id)` | Close duplex session (idempotent) |
| `FreeString(ptr)` | Release a string returned by any export |

Notes for hosts:

- `Create*Session` blocks until ICE gathering completes (up to a few seconds) —
  call it from a worker thread, not an async event loop.
- Video and duplex sessions clean themselves up on WebRTC connection failure,
  which is why their delete calls treat a missing session as success.
- The camera and the speaker are one device each, so a duplex session contends
  with video/audio sessions for them. The library does not arbitrate this — the
  host must ensure only one owner at a time.
- A Go c-shared library cannot be unloaded — restarting the worker requires
  restarting the host process.

## Project Structure

```
├── cmd/
│   └── lib/                 # c-shared entry point (libsyncai_worker.so)
├── internal/
│   ├── config/              # Configuration management
│   ├── proc/                # GStreamer pipeline construction
│   └── webrtc/              # WebRTC session management (public surface)
├── scripts/                 # Build / legacy deploy scripts
├── Dockerfile               # Build environment (builder stage only)
└── docker-compose.yml
```

## Testing

```bash
# Run all tests
go test ./...

# Run with race detection
go test -v -race ./...

# Lint
go vet ./...
```

Tests use interface-based mocks and run without GStreamer pipelines or robot
hardware.

## Legacy Deployment (systemd)

`scripts/deploy.sh` dates from the standalone HTTP-service era (its
`syncai-webrtc-worker.service` unit has since been removed): it installs a
release tarball (binary + systemd unit) to `/opt/syncai-webrtc-worker/`. The standalone binary and its build
targets have been removed, so this flow is currently non-functional; it will
be replaced once the c-shared/FastAPI integration owns deployment.

## License

© SyncRobotic
