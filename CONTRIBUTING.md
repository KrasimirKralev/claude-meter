# Contributing

Bug reports and focused pull requests are welcome.

## Before you report

- Say your operating system, the app version (bottom left of the dashboard) and how you installed it.
- **Never paste `.credentials.json`, a token or a Google client secret.** Blur e-mail addresses in
  screenshots.
- Security problems go through [SECURITY.md](SECURITY.md).

## Run it and test it

```bash
npm install
npm run bundle:maps    # builds maps/ once; without it there is no Maps section
npm start
npm test
npm run test:maps:install && npm run test:maps
```

Maps needs Node 24.

## Rules for a change

- A fix comes with a test where the code can be tested.
- Page code stays safe-DOM: no `innerHTML`.
- The Claude Code token goes to Anthropic only.
- `clx/` is a copy of [clx](https://github.com/KrasimirKralev/clx): change it there.
