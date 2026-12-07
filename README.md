# WebPeek Studio

Preview a remote website as an image without opening the target page directly in the browser. The static page requests a screenshot from Microlink first and uses Thum.io as a fallback.

**Live demo:** [webpeek.netlify.app](https://webpeek.netlify.app/)

![WebPeek logo](logo/web-screenshot-logo.svg)

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## How previews work

Enter an HTTP or HTTPS URL. The page normalizes HTTP to HTTPS, sends the URL to Microlink, and falls back to Thum.io if the first request fails. A UI cooldown limits repeated requests. Screenshots are cached in IndexedDB; interface preferences and request-limit state are kept in local storage.

## Privacy and limitations

Both screenshot providers receive the submitted URL and fetch the target page. Only submit public URLs you are authorized to preview. Do not submit private links, credentials, or access tokens. A remote screenshot is not a guarantee that a site is safe.

Tailwind CSS, Lucide icons, Tone.js, and Google Fonts load from public CDNs. Provider availability, rate limits, and rendering are outside this project's control. Public sites can block or render differently in screenshot services; private and intranet pages are not suitable targets.

## Clone, run, and update

This is a static browser app: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/webpeek.git
cd webpeek
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `webpeek`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/webpeek.git
cd webpeek
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `webpeek`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. The local logo is not covered; see [ASSETS-LICENSE.md](./ASSETS-LICENSE.md). Third-party dependencies and services retain their own licenses and terms.
