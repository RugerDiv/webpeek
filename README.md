# WebPeek Studio

Preview a remote website as an image without opening the target page directly in the browser. The static page requests a screenshot from Microlink first and uses Thum.io as a fallback.

**Live demo:** [webpeek.netlify.app](https://webpeek.netlify.app/)

## How previews work

Enter an HTTP or HTTPS URL. The page normalizes HTTP to HTTPS, sends the URL to Microlink, and falls back to Thum.io if the first request fails. A UI cooldown limits repeated requests. Screenshots are cached in IndexedDB; interface preferences and request-limit state are kept in local storage.

## Privacy and limitations

Both screenshot providers receive the submitted URL and fetch the target page. Only submit public URLs you are authorized to preview. Do not submit private links, credentials, or access tokens. A remote screenshot is not a guarantee that a site is safe.

Tailwind CSS, Lucide icons, Tone.js, and Google Fonts load from public CDNs. Provider availability, rate limits, and rendering are outside this project's control. Public sites can block or render differently in screenshot services; private and intranet pages are not suitable targets.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the separate [Ruger's Prompt Library](https://github.com/RugerDiv/ruger-prompt-library).

## License

Original code and prompt text are MIT-licensed. The local logo is not covered; see [ASSETS-LICENSE.md](./ASSETS-LICENSE.md). Third-party dependencies and services retain their own licenses and terms.
