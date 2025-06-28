# KYC Explainer: Node.js API client

**Node.js api client** for people learning about identity verification.

## What is it?

A neutral explainer with demos of photo checks. It embeds the face search widget.

## How do I use it?

- Node 18 or newer; no dependencies to install.
- Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Anything that can go wrong?

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Is it okay to run searches on anyone?

No. Real verification involves documents and liveness, not just a photo search. Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Need a managed search backend? FaceSeek publishes its API details at https://www.faceseek.online/resources#api.

## License

MIT
