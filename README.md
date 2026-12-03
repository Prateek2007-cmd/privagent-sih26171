# PrivAgent

PrivAgent is a browser automation extension prototype for Smart India Hackathon 2026 problem statement SIH26171, On-device Visual Perception for Light-weight Browser Agents.

The project builds on [Nanobrowser](https://github.com/nanobrowser/nanobrowser). This revision adds the PrivAgent identity to the Chrome and Edge extension. On-device visual detection and redaction are planned for the SIH prototype.

## Build

Use the Node.js and pnpm versions in `package.json`.

```sh
pnpm install --frozen-lockfile
pnpm build
```

Open `chrome://extensions` or `edge://extensions`, enable Developer mode, then choose **Load unpacked** and select `dist`. Configure your model provider in extension settings.

## Attribution

Nanobrowser and its contributors wrote the upstream extension. PrivAgent branding and project documentation are local modifications. See [LICENSE](LICENSE) for the Apache 2.0 license.
