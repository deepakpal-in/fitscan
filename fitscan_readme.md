
**How to run it**
- **Laptop:** run `python3 -m http.server` in the file's folder and open `localhost:8000/fitscan.html`.
- **Phone:** the camera needs HTTPS. Drop the file on Netlify, GitHub Pages or a Cloudflare tunnel.
- **Why a file, not an artifact:** the artifact sandbox blocks the camera and the model downloads.

**What it does**
- **Setup:** it takes the user's height and camera choice.
- **Capture:** for front, side and optional back poses it shows a ghost outline and checks the pose live: full body, distance, arms 25-55°, feet apart, facing, centred, upright and steady.
- **Auto-capture:** it holds the pose for about 1.2 s, counts down 3 s, then captures 8 frames. It uses the median of those frames and reports the frame-to-frame spread.
- **Measurements:** lengths come from landmarks, scaled by the entered height. Circumferences come from front width and side depth as an ellipse.
- **Results:** estimate with range, size suggestion by fit preference, and a thumbnail of the silhouette with the chest, waist, hip and crotch lines. A tape-measure column shows the error against your own tape measurements, and "Copy JSON" exports the numbers.

**Verified**
- The script has no syntax errors.
- I ran the measurement code on a synthetic body with known dimensions. Widths and lengths came back exact (chest 34.0, waist 28.6, hip 36.0, inseam 77.9 cm); side depths were within about 1.5%.
- The pose checks accept a correct pose and reject arms-down and wrong-facing poses.

**Not verified**
- **Pose model and CDN:** the MediaPipe version pins (0.10.14, with 0.10.0 as fallback) and the model URL come from my memory. If it fails on load, check those first.
- **Accuracy on real people:** none. The ±4% circumference and ±1.5% length ranges are placeholders, and the size chart is illustrative only. Tape-measure about 20 people through the tape column, then replace them with real numbers.
- **Chest width:** it is capped at 0.92× shoulder width to stop arms merging into the torso. That is a heuristic and may need tuning.

I changed the side pose to arms relaxed at the sides. Crossed arms, which I suggested earlier, inflate chest depth.

Next step: run it on 3-5 people with a tape measure. If waist or hip error is above about 5%, I'd add a learned correction on top of the ellipse model.