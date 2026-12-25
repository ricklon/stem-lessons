# STEM lessons

Interactive lessons to go with hands-on builds. Plain HTML, with no build step.

**Site:** https://ricklon.github.io/stem-lessons/

## Lessons

- [Catapults and the arc they throw](catapults/): levers and the Law of the Lever, stored energy, catapult and trebuchet history, a trebuchet physics sandbox, a craft-stick catapult build, sine and cosine, the parabola, and predicting your own throw.
- [Calibrate your robot car](calibrate-car/): tuning a model to match a car, how sure we are of each number, rolling a wheel, skidding and turning width, tire grip on a ramp, floor tests, driving several simulated cars at once, and predicting where the car stops. Made for the ELEGOO Smart Robot Car V4.0 in [smartcar4activities](https://github.com/ricklon/smartcar4activities).

## Run it locally

```sh
python3 -m http.server
```

Then open http://localhost:8000/.

## Add a lesson

1. Make a folder with an `index.html` in it.
2. Use relative paths for its files, such as `lib/thing.js`.
3. Add a link to it in the top-level `index.html` and in this README.

## Deploying

Every push to `main` deploys the site through `.github/workflows/pages.yml`. In Settings > Pages, the source is set to "GitHub Actions".

## Credits

The trebuchet sandbox uses [planck.js](https://github.com/piqnt/planck.js) 1.5.1 (MIT license), included in `catapults/lib/`.
