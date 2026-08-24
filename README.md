# The Voyager - HyperDart Tourism Explorer

The Voyager uses the resolved location in HyperDart `searchData` to show nearby tourist sights, landmarks and cultural attractions.

## Setup

Copy `.env.example` to `.env` and add a domain-restricted Geoapify Places key. Add a Pexels key if you want photo-backed attraction cards:

```text
VITE_GEOAPIFY_API_KEY=your_geoapify_key
VITE_PEXELS_API_KEY=your_pexels_key
```

Vite only exposes `VITE_` variables to this browser component. Configure both keys with the smallest practical domain and API restrictions; never commit `.env`. Pexels is optional: if its key is missing or rejected, The Voyager still renders Geoapify places.

## Run and build

```bash
npm run start
npm run build
```

For local preview, replace `searchData.json` with a HyperDart payload that includes `entities[].entityInfo.geo.lat`, `long`, and `city`. In production, HyperDart supplies this prop via `withHD`.
