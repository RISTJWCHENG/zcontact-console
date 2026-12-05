# zcontact Console

English-language administration console for the zcontact social app. The console defaults to a dark theme. Choose the sun or moon in the account menu to switch between light and dark. The interface uses simulated traffic, canister health, alerts and directory records. The demo session does not authenticate production administrators.

This repository is the development and release target for zcontact Console.

## Preview

Run `python3 -m http.server 8080 --directory public` and open http://localhost:8080/.

## Deploy to ICP

From the repository root, use a dfx identity authorized to deploy to the console canister.

```sh
dfx canister id zcontact-console --network ic
dfx deploy zcontact-console --network ic
```

Production asset canister: `a4gmv-qiaaa-aaaac-bgmfa-cai`. Open https://a4gmv-qiaaa-aaaac-bgmfa-cai.icp0.io/.

The root configuration publishes the browser assets in `public/`. The standalone Motoko prototype in `backend/` has a separate local project configuration and is not connected to this demo.
