# Colorblind

A web app that shows the live phone camera as a colorblind person sees it. It can also help colorblind people to see the difference between colors.

- **Simulate:** shows the view as a colorblind person sees it.
- **Help me see:** changes the colors that a colorblind person mixes up, so that they look different.
- **Types:** red (protan), green (deutan), blue (tritan) and total (achromatopsia).
- **Strength:** from weak color vision to full color blindness, or the quantity of help.
- **Split:** normal colors on the left, changed colors on the right. Move the line with your finger.
- **Photo:** save or share the view that is on the screen.
- **Privacy:** all video stays on the device. The page sends no video.

The red, green and blue types use the Brettel 1997 model, with the values from [libDaltonLens](https://github.com/DaltonLens/libDaltonLens). The total type shows only the brightness of each color. The help mode calculates the part of each color that the person does not see, and moves it into a part that the person sees. The result is an approximation, and it is not a medical test.

The full app is `index.html`. There is no build step. The camera operates only on an HTTPS address or on `localhost`:

    python3 -m http.server 8000
