# Credits

## The clips

All 18 clips belong to the people who posted them. No clip, frame or prompt of theirs is stored here, only links.
"They said" is our short summary of public posts, read on 23 December 2026. We read the posts and part of the replies, so we may have missed something.
In what we read, none of them says they used the repo we pair with their clip.

**1. Big wave surfing game** by [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366)  
A big wave surfing game, 1 hour of work, no game engine, raw code and math in the browser. Later added: plain JavaScript with custom WebGL2 shaders, no Three.js or Blender, max effort.

**2. Night city in one Blender scene** by [@axultan](https://x.com/axultan/status/2135136532034093296)  
A whole city in one Blender scene: 10,960 objects, 29 million triangles, 2,231 lights. 148 million tokens, 10 hours. Opus 5.6 for code, Higgsfield MCP for assets, Blender for modeling and animation, Python for physics, 4K renders on Higgsfield GPUs.

**3. Racing in heavy rain** by [@alexalbert__](https://x.com/alexalbert__/status/2135115179168072052)  
One prompt: a 30 second clip of two invented open-wheel cars fighting for the last lap in heavy rain at night, shot like a broadcast, plus technical details on tool access. About 11 hours including rendering. Opus built its own airflow simulation so the droplets move around the cars.  
[Prompt shared by the author](https://x.com/alexalbert__/status/2135115181240066430)

**4. Bike ride through Manhattan** by [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435)  
100+ Opus 5.6 agents rebuilt Manhattan in code and you can bike through it. Lessons: tiny jobs work best, let agents build their own tester (a robot cyclist), give a small team one mission (loading went from 48 s to under 20 s).

**5. Desert walk in the wind** by [@semichenkko](https://x.com/semichenkko/status/2135450436022817118)  
Opus 5.6 in Blender over MCP. The trick: name the sand materials, volumetric light, cloth simulation and camera movement in the prompt. First prompt vs final prompt, same model.  
[Prompt shared by the author](https://x.com/semichenkko/status/2135451390851846419)

**6. Open world motorbike ride** by [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135126951614689371)  
Open-world game: Higgsfield MCP made characters and vehicles, Opus 5.6 rebuilt them in Blender, the game was put together in Unreal Engine. 6,580 objects, 779 NPCs, 8 hours, 171 million tokens.

**7. Falling toward a black hole** by [@Avenoxai](https://x.com/Avenoxai/status/2135303038168686971)  
The ask was 'make me feel the singularity', given as one short voice message with plenty of time and budget. 3 hours later it was done. All code, even the sound. Max mode, with review agents.  
[Prompt shared by the author](https://x.com/Avenoxai/status/2135303038168686971)

**8. Everyday objects, strange factory** by [@DaLucasGonzalez](https://x.com/DaLucasGonzalez/status/2135110849840972190)  
High level queries, 8 to 12 hours of code plus 3D software. When a video needs physics, Opus writes the simulation itself. Setup: xhigh effort and one instruction to keep rendering, zoom in, fix the worst part, then get a fresh subagent to critique it.  
[Prompt shared by the author](https://x.com/DaLucasGonzalez/status/2135119729278734461)

**9. Garden through a man's eyes** by [@RezAIT00](https://x.com/RezAIT00/status/2135379666839933154)  
Photoreal POV film built entirely in Blender, no camera and no AI video model. The prompts and source are public: 20 agents, 7 h 19 min, 682 million tokens, Blender 5.2 Cycles on one RTX 3090.  
[Prompt shared by the author](https://github.com/RezAIT00/agent-demos/tree/main/prompts/backyard-pov)

**10. Rally car cockpit** by [@matthewabides](https://x.com/matthewabides/status/2135180140103790744)  
Claude built every 3D model itself. 5 hours, 8% of a weekly limit, max effort. Opus and 13 subagents wrote about 20k lines of Python for headless Blender 5.2 and checked their own renders 1,100+ times. Suspension runs at 1200 Hz, windshield rain is a water sim in C.  
[Prompt shared by the author](https://x.com/matthewabides/status/2135217887941947581)

**11. Night cruise in a red car** by [@laurgrowth](https://x.com/laurgrowth/status/2135405034997506299)  
A 3D night racing game from one prompt, built from scratch in 20 minutes. Playable link in the post.

**12. Tokyo train station** by [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135383850373238887)  
Tokyo train station in 3D: Opus 5.6 built the whole environment in Blender through code and turned images of 29 passengers into 3D models with Higgsfield MCP.

**13. Sneaker knitted from one thread** by [@chetaslua](https://x.com/chetaslua/status/2135152253741011212)  
Same prompt for two models, one shot: a 36 second sneaker commercial where one thread knits the upper, in pure code. The author liked the other model's version more.  
[Prompt shared by the author](https://x.com/chetaslua/status/2135152253741011212)

**14. 500 cities in snow globes** by [@edwinarbus](https://x.com/edwinarbus/status/2135116148907888835)  
500 cities as snow globes, nested in each other, all explorable. Each globe has its own style and material: Tokyo is glass, Budapest gingerbread, Reykjavik knitted. 4.6 million snowflakes, 1 million light bulbs, 120,000 figurines, 3 GB. Made with Blender.

**15. Ticket motion design** by [@atlastwts](https://x.com/atlastwts/status/2135113217105895428)  
Motion design in one shot, in a few minutes. The post links the author's own free skill.

**16. Flat cartoon explainer** by [@EmperorYTA](https://x.com/EmperorYTA/status/2135146928929456352)  
One shot with Opus 5.6. In replies: a 20 minute mini project. The author gave only a direction: create the images in the style of a known channel, then animate them. Not just pure code.

**17. Music app ad** by [@whothefukboris](https://x.com/whothefukboris/status/2135271918433362227)  
An ad style clip in one shot, 7 minutes. The post links the author's own free skill.

**18. Film and music from code only** by [@nayuengin](https://x.com/nayuengin/status/2135157348918603994)  
Opus 5.6 max made the film with code only, no image or music generation. The prompt: surprise me with a 2 to 3 minute video, no MCP and no other tools, show me everything you have.  
[Prompt shared by the author](https://x.com/nayuengin/status/2135157348918603994)

## The repos

- [patriciogonzalezvivo/lygia](https://github.com/patriciogonzalezvivo/lygia): Prosperity 3.0.0, **noncommercial**
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender): GPL-3.0
- [Alchemist0823/three.quarks](https://github.com/Alchemist0823/three.quarks): MIT
- [CesiumGS/cesium](https://github.com/CesiumGS/cesium): Apache-2.0, map data has own terms
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills): MIT
- [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp): **no licence file**, last update April 2025
- [mrdoob/three.js](https://github.com/mrdoob/three.js): MIT
- [Genesis-Embodied-AI/genesis-world](https://github.com/Genesis-Embodied-AI/genesis-world): Apache-2.0
- [princeton-vl/infinigen](https://github.com/princeton-vl/infinigen): BSD-3-Clause
- [dimforge/rapier](https://github.com/dimforge/rapier): Apache-2.0
- [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing): Zlib
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig): MIT
- [gkjohnson/three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer): MIT
- [zeux/meshoptimizer](https://github.com/zeux/meshoptimizer): MIT
- [greensock/GSAP](https://github.com/greensock/GSAP): own free licence, not open source
- [airbnb/lottie-web](https://github.com/airbnb/lottie-web): MIT
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): Apache-2.0
- [Tonejs/Tone.js](https://github.com/Tonejs/Tone.js): MIT

We copied no code or text from them. Each one keeps its own licence. The moving pictures in our README are drawn by us to show the idea, they are not output from these repos.

## Fonts in our pictures

Bricolage Grotesque, Hanken Grotesk and JetBrains Mono, all under the SIL Open Font License. Only drawn into images, no font files here.

## Your clip is here and you want it gone?

Open an issue and we remove the link.
