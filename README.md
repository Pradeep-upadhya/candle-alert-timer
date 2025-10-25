# Candle Alert Timer

A simple web app I built to help with trading. It alerts you before each candle closes so you don't miss your entry/exit.

## What does it do?

If you're trading and following candle charts (1-min, 5-min, 15-min, etc.), you know how easy it is to miss the moment when a new candle is about to form. This app keeps track of that for you and beeps continuously before each candle closes.

The best part? **It works even when the browser tab is in the background.**

## Features

- **Works anywhere**: Uses your local timezone, so whether you're trading Indian stocks, US markets, or anything else, just set it to your market open time
- **Background alerts**: Keeps beeping even when you switch tabs - uses Web Audio API scheduling instead of regular JavaScript timers
- **Clean and simple**: No login, no ads, no tracking. Just open and use
- **Mobile friendly**: Works great on phones and tablets
- **Auto-saves your settings**: Choose your interval once, and it remembers next time you open it

## How to use

1. Open the app
2. Select your candle interval (1, 3, 5, 10, 15, or 30 minutes)
3. Set how many seconds before candle close you want the alert (default is 10 seconds)
4. Click "Start Alerts"
5. Do your thing - the app will beep when it's time

When the alarm starts, you can click "Stop Alarm Sound" to silence it, or just wait for the candle time to arrive.

## Try it

**Live Demo**: [https://pradeep-upadhya.github.io/candle-alert-timer/](https://pradeep-upadhya.github.io/candle-alert-timer/)

Just download `index.html` and open it in your browser. That's it. No installation needed.

## Technical stuff

- Single HTML file - no dependencies, no build process
- Vanilla JavaScript (no frameworks)
- Uses Web Audio API for reliable background timing
- Settings stored in browser's localStorage
- Fully responsive CSS

## Contributing

Feel free to fork it and modify however you want. If you find bugs or have ideas, open an issue.

## License

MIT - do whatever you want with it.

---

Happy trading! 📈
