# Buddha Machine

![Buddha Machine cover](buddha-machine-cover.png)

A minimal browser-based Buddha machine made with ASCII art, sound, and motion.

## Features

- Animated ASCII rays while the audio is playing
- Playback speed and pitch control from 0.50× to 1.50×
- Mouse, trackpad, touch, and keyboard controls
- Responsive layout for desktop and mobile screens
- Reduced-motion support
- No build step or external dependencies

## Run locally

Clone the repository and start a local web server:

```sh
git clone https://github.com/bobtianqiwei/buddha-machine.git
cd buddha-machine
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

## Controls

| Control | Action |
| --- | --- |
| Play button | Play or pause the mantra |
| Drag the knob up or down | Change speed and pitch |
| Scroll over the knob | Fine-tune speed and pitch |
| Arrow keys on the knob | Fine-tune speed and pitch |

## Project structure

```text
.
├── .gitignore
├── audio/
│   └── great-compassion-mantra.mp3
├── buddha-machine-cover.png
├── buddha-machine.css
├── buddha-machine.js
├── index.html
├── LICENSE
└── README.md
```

## License

The source code and original project artwork are available under the [MIT License](LICENSE).

The bundled audio recording was sourced from the internet and is included for educational and discussion purposes only. It is not covered by the MIT License. All rights to the recording belong to its respective copyright holder.
