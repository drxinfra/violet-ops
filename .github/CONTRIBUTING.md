# Contributing

A screenshot of a file where the colors get in the way is the best report. По-русски тоже можно.

## Bugs and ideas

Open an [issue](https://github.com/drxinfra/violet-ops/issues/new/choose) or write in [Telegram](https://t.me/drxinfra_bot). Issues are public: remove host names, logins, tokens and other private data. Vulnerabilities go [by email](SECURITY.md).

## Code

Discuss a big change in an issue first. Send small fixes right away.

The theme files are generated, so edit `build.py` and not the JSON. Then run `python3 -I build.py --no-preview` and check the result on the files in `samples/`.

The build fails if a code color drops below 7:1 against the background. Keep it that way.

Code is accepted under the [MIT](../LICENSE) license.
