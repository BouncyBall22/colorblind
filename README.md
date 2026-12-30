# Colorblind

A web page that shows the live phone camera as a person with red-green color blindness sees it.

This is a first test. It simulates one type: deuteranopia (no green cones).

- All video stays on the phone. The page sends no video and saves no video.
- The color model is Brettel 1997, with the values from [libDaltonLens](https://github.com/DaltonLens/libDaltonLens).
- The result is an approximation.

The full page is `index.html`. There is no build step. The camera operates only on an HTTPS address or on `localhost`:

    python3 -m http.server 8000
