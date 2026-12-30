<p align="center"><a href="https://www.senyo-labs.xyz/motion-studio"><img src="assets/banner.webp" width="100%" alt="Motion Studio. 18 viral clips, 18 free repos, one skill for Claude Code."></a></p>

<p align="center">People make wild films with Opus 5.6. Here is a free repo that helps you get each look,<br>and one skill that makes Claude check its own frames until it stops looking fake.</p>

<p align="center">
<a href="https://www.senyo-labs.xyz/motion-studio"><img src="assets/btn-page.png" height="46" alt="Open the page with all prompts"></a>
<a href="https://x.com/seeconvm/status/2135124526451294633"><img src="assets/btn-course.png" height="46" alt="Read the full course"></a>
</p>

<h3><img src="assets/head-start.webp" width="100%" alt="Start in one minute"></h3>

**Mac and Linux**

```bash
git clone https://github.com/seeconever/motion-studio.git
mkdir -p ~/.claude/skills
cp -r motion-studio/skills/motion-studio ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone https://github.com/seeconever/motion-studio.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force motion-studio\skills\motion-studio "$HOME\.claude\skills\"
```

Open Claude Code in an empty folder and say what you want to see:

```text
/motion-studio a brass lamp builds itself on dark linen, 8 seconds, 1080x1350
```

You need Python with Playwright, Chrome and ffmpeg. The skill tells you what is missing and asks before it installs anything.
No Blender or Unreal needed unless your shot wants them.

<h3><img src="assets/head-wall.webp" width="100%" alt="The 18"></h3>

The moving pictures are **our own drawn demos** of the idea behind each repo, not output from the repos. Tap one to open the repo.

<p align="center">
<a href="https://github.com/patriciogonzalezvivo/lygia"><img src="assets/cards/surf.webp" width="400" alt="LYGIA: Ready shader blocks for water and light. Our drawn demo of the idea: without it flat blue plane, with it rolling waves with foam."></a>
<a href="https://github.com/ahujasid/mcp-for-blender"><img src="assets/cards/city.webp" width="400" alt="MCP for Blender: Claude drives Blender by itself. Our drawn demo of the idea: without it one grey cube, with it a whole lit street."></a>
<a href="https://github.com/Alchemist0823/three.quarks"><img src="assets/cards/rain.webp" width="400" alt="three.quarks: Spray, sparks and smoke that fly. Our drawn demo of the idea: without it a dry car, with it a car dragging a wall of spray."></a>
<a href="https://github.com/CesiumGS/cesium"><img src="assets/cards/nyc.webp" width="400" alt="CesiumJS: Real cities from real map data. Our drawn demo of the idea: without it random boxes, with it a real street grid with its skyline."></a>
<a href="https://github.com/arjun988/blender-skills"><img src="assets/cards/dune.webp" width="400" alt="Blender Skills: 95 skills for sand, cloth and light. Our drawn demo of the idea: without it plastic dunes, with it grainy sand, dust and a cloth cape."></a>
<a href="https://github.com/chongdashu/unreal-mcp"><img src="assets/cards/moto.webp" width="400" alt="Unreal MCP: Claude builds levels inside Unreal. Our drawn demo of the idea: without it an empty level, with it an open world you can ride."></a>
<a href="https://github.com/mrdoob/three.js"><img src="assets/cards/hole.webp" width="400" alt="Three.js: 3D worlds in one browser tab. Our drawn demo of the idea: without it a flat circle, with it a glowing black hole you orbit."></a>
<a href="https://github.com/Genesis-Embodied-AI/genesis-world"><img src="assets/cards/egg.webp" width="400" alt="Genesis: Physics for metal, water and sand. Our drawn demo of the idea: without it things pass through each other, with it they dent, splash and drip."></a>
<a href="https://github.com/princeton-vl/infinigen"><img src="assets/cards/tree.webp" width="400" alt="Infinigen: Trees and rooms grown from code. Our drawn demo of the idea: without it one copied tree, with it every leaf different."></a>
<a href="https://github.com/dimforge/rapier"><img src="assets/cards/rally.webp" width="400" alt="Rapier: Wheels that grip, bounce and slide. Our drawn demo of the idea: without it a car gliding on rails, with it suspension, grip and a drift."></a>
<a href="https://github.com/pmndrs/postprocessing"><img src="assets/cards/night.webp" width="400" alt="Postprocessing: Bloom, blur and grain over any scene. Our drawn demo of the idea: without it flat lights, with it headlights that glow."></a>
<a href="https://github.com/VAST-AI-Research/UniRig"><img src="assets/cards/train.webp" width="400" alt="UniRig: Puts bones into any 3D model. Our drawn demo of the idea: without it stiff statues, with it a skeleton ready to move."></a>
<a href="https://github.com/gkjohnson/three-gpu-pathtracer"><img src="assets/cards/shoe.webp" width="400" alt="GPU Pathtracer: Real light for product shots. Our drawn demo of the idea: without it hard flat shading, with it soft shadows and bounce light."></a>
<a href="https://github.com/zeux/meshoptimizer"><img src="assets/cards/globe.webp" width="400" alt="meshoptimizer: Huge scenes that still run fast. Our drawn demo of the idea: without it millions of triangles, slideshow, with it same look, far fewer triangles, smooth."></a>
<a href="https://github.com/greensock/GSAP"><img src="assets/cards/ticket.webp" width="400" alt="GSAP: Every move lands on the beat. Our drawn demo of the idea: without it straight robotic moves, with it snap, overshoot, settle."></a>
<a href="https://github.com/airbnb/lottie-web"><img src="assets/cards/toon.webp" width="400" alt="Lottie: Cartoons that play anywhere. Our drawn demo of the idea: without it a still drawing, with it the drawing comes alive."></a>
<a href="https://github.com/heygen-com/hyperframes"><img src="assets/cards/wave.webp" width="400" alt="HyperFrames: Plain HTML in, finished video out. Our drawn demo of the idea: without it a static web page, with it a cut launch film."></a>
<a href="https://github.com/Tonejs/Tone.js"><img src="assets/cards/song.webp" width="400" alt="Tone.js: Music written in code. Our drawn demo of the idea: without it silence, with it a melody that drives the picture."></a>
</p>

The clips are not in this repo. They live with the people who made them: see [credits](#credits).

<h3><img src="assets/head-how.webp" width="100%" alt="How the skill works"></h3>

<p align="center"><img src="assets/how-it-works.webp" width="100%" alt="Brief, pick 1 to 3 repos, block out in grey, then render, look and fix the most fake thing again and again. After that motion check, sound, export and an honest report. The pictures show one test scene: grey, look 1 with leopard rocks, look 2, look 4."></p>

These stills are from one real test of the skill: three.js, no GPU, four rounds of looking. Not finished, and you can see why it keeps looking.

| Inside | What it is |
|---|---|
| [`SKILL.md`](skills/motion-studio/SKILL.md) | the whole workflow, about 200 lines |
| [`references/`](skills/motion-studio/references) | briefs, the 18 repos, fake looks and fixes, motion, sound and export |
| [`scripts/shoot.py`](skills/motion-studio/scripts/shoot.py) | takes exact frames, a contact sheet, repeat and loop tests |
| [`scripts/motion.py`](skills/motion-studio/scripts/motion.py) | finds sudden jumps and sliding feet in numbers |
| [`examples/`](examples) | 3 prompts ready to paste |

The other 15 prompts are on [the page](https://www.senyo-labs.xyz/motion-studio). Free, no sign-up, the page opens at once.

<h3><img src="assets/head-course.webp" width="100%" alt="Full course"></h3>

How to think about a shot, light, motion and sound, step by step: **[read the full course on X](https://x.com/seeconvm/status/2135124526451294633)**.

<a id="credits"></a>
<h3><img src="assets/head-credits.webp" width="100%" alt="Credits and licences"></h3>

Every clip belongs to its author. They did not make this repo and are not part of it. We pair each clip with a repo that helps you get
**that kind of look**. It does not mean the author used it. What they said about their tools is in [CREDITS.md](CREDITS.md).

| Clip | Repo | What it adds | Licence |
|---|---|---|---|
| Big wave surfing game by [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366) | [LYGIA](https://github.com/patriciogonzalezvivo/lygia) | Ready shader blocks for water and light | Prosperity 3.0.0, **noncommercial** |
| Night city in one Blender scene by [@axultan](https://x.com/axultan/status/2135136532034093296) | [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | Claude drives Blender by itself | GPL-3.0 |
| Racing in heavy rain by [@alexalbert__](https://x.com/alexalbert__/status/2135115179168072052) | [three.quarks](https://github.com/Alchemist0823/three.quarks) | Spray, sparks and smoke that fly | MIT |
| Bike ride through Manhattan by [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435) | [CesiumJS](https://github.com/CesiumGS/cesium) | Real cities from real map data | Apache-2.0, map data has own terms |
| Desert walk in the wind by [@semichenkko](https://x.com/semichenkko/status/2135450436022817118) | [Blender Skills](https://github.com/arjun988/blender-skills) | 95 skills for sand, cloth and light | MIT |
| Open world motorbike ride by [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135126951614689371) | [Unreal MCP](https://github.com/chongdashu/unreal-mcp) | Claude builds levels inside Unreal | **no licence file**, last update April 2025 |
| Falling toward a black hole by [@Avenoxai](https://x.com/Avenoxai/status/2135303038168686971) | [Three.js](https://github.com/mrdoob/three.js) | 3D worlds in one browser tab | MIT |
| Everyday objects, strange factory by [@DaLucasGonzalez](https://x.com/DaLucasGonzalez/status/2135110849840972190) | [Genesis](https://github.com/Genesis-Embodied-AI/genesis-world) | Physics for metal, water and sand | Apache-2.0 |
| Garden through a man's eyes by [@RezAIT00](https://x.com/RezAIT00/status/2135379666839933154) | [Infinigen](https://github.com/princeton-vl/infinigen) | Trees and rooms grown from code | BSD-3-Clause |
| Rally car cockpit by [@matthewabides](https://x.com/matthewabides/status/2135180140103790744) | [Rapier](https://github.com/dimforge/rapier) | Wheels that grip, bounce and slide | Apache-2.0 |
| Night cruise in a red car by [@laurgrowth](https://x.com/laurgrowth/status/2135405034997506299) | [Postprocessing](https://github.com/pmndrs/postprocessing) | Bloom, blur and grain over any scene | Zlib |
| Tokyo train station by [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135383850373238887) | [UniRig](https://github.com/VAST-AI-Research/UniRig) | Puts bones into any 3D model | MIT |
| Sneaker knitted from one thread by [@chetaslua](https://x.com/chetaslua/status/2135152253741011212) | [GPU Pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) | Real light for product shots | MIT |
| 500 cities in snow globes by [@edwinarbus](https://x.com/edwinarbus/status/2135116148907888835) | [meshoptimizer](https://github.com/zeux/meshoptimizer) | Huge scenes that still run fast | MIT |
| Ticket motion design by [@atlastwts](https://x.com/atlastwts/status/2135113217105895428) | [GSAP](https://github.com/greensock/GSAP) | Every move lands on the beat | own free licence, not open source |
| Flat cartoon explainer by [@EmperorYTA](https://x.com/EmperorYTA/status/2135146928929456352) | [Lottie](https://github.com/airbnb/lottie-web) | Cartoons that play anywhere | MIT |
| Music app ad by [@whothefukboris](https://x.com/whothefukboris/status/2135271918433362227) | [HyperFrames](https://github.com/heygen-com/hyperframes) | Plain HTML in, finished video out | Apache-2.0 |
| Film and music from code only by [@nayuengin](https://x.com/nayuengin/status/2135157348918603994) | [Tone.js](https://github.com/Tonejs/Tone.js) | Music written in code | MIT |

Checked on 23 December 2026. Licences change, read them before paid work.

Our own text, scripts and demo pictures are [MIT](LICENSE). This is an independent project, not made or approved by Anthropic.
