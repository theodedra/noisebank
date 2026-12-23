# noise.bank

noise.bank is an offline-first music player for Android. It is a personal, non-commercial project in development, and its source code is not public.

This page is the app's public contact address. The app names it in the `User-Agent` of its requests to online services:

```
noise.bank/<version> ( https://github.com/theodedra/noisebank )
```

## Contact

If you run a service the app uses and something is wrong, such as too many requests, please [open an issue](https://github.com/theodedra/noisebank/issues/new). Issues are public, so please leave out private details.

## How the app uses online services

- Lookups start when the listener asks for one, or confirms a batch.
- Requests to each service are spaced out, and the app waits when a service asks it to.
- The app uses MusicBrainz, Cover Art Archive, Wikidata, Wikimedia Commons, Wikipedia, LRCLIB, AcoustID, fanart.tv and, if the listener connects an account, ListenBrainz.
