<div align="center">

# ASCII Lotus Bloom

A lotus bud catches a drop of water, opens and turns, in braille dot art<br>
Written in Python with pygame

<br>

![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-4084FF?style=for-the-badge&logo=python&logoColor=white)
![pygame](https://img.shields.io/badge/pygame-2.1%2B-4EB65C?style=for-the-badge)
![numpy](https://img.shields.io/badge/numpy-1.21%2B-FF8C1E?style=for-the-badge)
[![by @lumeirene](https://img.shields.io/badge/by-%40lumeirene-E091B5?style=for-the-badge&labelColor=000000)](https://github.com/lumeirene)

<br>

<!-- preview -->

<sub>𖦹 made by <a href="https://github.com/lumeirene"><b>@lumeirene</b></a> 𖦹</sub>

</div>

<br>

## 🫧 What you'll see

1. A closed pink bud stands above dark water and you see it from the front
2. A drop falls from the top and hits the tip: a crown of water beads splashes out and glints flash
3. The bud shivers and opens ring by ring, outer petals first, while the camera rises
4. You look down at the open flower at a slant, see the golden seed pod, and the flower turns slowly
5. Streams of water beads circle the flower, shed glints and drip into the pond
6. More drops land on petals, leaves and water; some stay on the petals and catch the light as it turns
7. The pond fades out and a new bud waits

Every shape is made of braille dots (2 × 4 dots per text cell) in pink, cream, gold, green and water blue on black<br>
You don't need a special font

<br>

## 🫧 Quick start

You need **Python 3.9 or newer**<br>
On Windows, tick **Add Python to PATH** when you install it

```bash
git clone https://github.com/lumeirene/ascii-lotus-bloom.git
cd ascii-lotus-bloom
pip install -r requirements.txt
python lotus_bloom.py
```

On macOS or Linux, type `python3` instead of `python`<br>
On Windows, `py` works too: `py -m pip install -r requirements.txt` and `py lotus_bloom.py`

To start with another window size:

```bash
python lotus_bloom.py --size 800x500
```

**Using VS Code?** Install the Python extension, open the folder and press **F5**

<br>

## 🫧 Controls

| Key | What it does |
|:---:|---|
| `Space` | Start again from the bud |
| `D` | Let a drop fall now |
| `+` / `-` | Make the window bigger / smaller |
| `F` or `F11` | Fullscreen on / off |
| `S` | Save a screenshot (PNG) |
| `T` | Save the frame as braille text you can paste anywhere |
| `Esc` / `Q` | Quit |

You can also drag the window edge and the pond resizes to fit<br>
Saved files go into a `screenshots/` folder

<br>

## 🫧 Make it yours

Open `lotus_bloom.py` and look at the top of the file<br>
Each setting there has a short comment<br>
Good ones to try first:

| Setting | What it changes |
|---|---|
| `PALETTE` | All the colors |
| `RINGS` | How many petals each ring has, how long they are and how far they open |
| `VIEW_END` | How high the camera climbs (degrees above the water) |
| `SPIN_SPEED` | How fast the open flower turns |
| `BLOOM_TIME` | How long the bud takes to open |
| `ORBITS` | The streams of water beads around the flower |
| `RAIN_EVERY` | Seconds between drops once the flower is open (0 = no rain) |
| `PADS` | Where the lotus leaves float |
| `REFLECTION` | The flower's reflection in the water |

**Running slow?** `AUTO_QUALITY` turns off the reflection, then the glow, then draws a smaller picture when frames take too long, and prints a line in the terminal each time<br>
You can also make the window smaller, set `REFLECTION = False` or `GLOW = False`, or lower `MAX_RENDER_PIXELS`

<br>

## 🫧 Credits

<div align="center">

Made by **[@lumeirene](https://github.com/lumeirene)**

Using this in a video or project? Please credit @lumeirene, I'd love to see it!

<sub>Released under the MIT License</sub>

</div>