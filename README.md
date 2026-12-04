# Hi, I'm Victor 👋

Full-stack engineer who likes owning a product end to end: working out what people need, designing it, shipping it, and keeping it running in production.

- 🛠️ **Currently building:** [Parity](https://github.com/sn-Victor/parity-pipeline), a Maya and Blender → USD → Unreal Engine 5 pipeline where the viewport matches the game
- 🎓 **Studying:** Computer Science at Appalachian State (Dec 2027), Data Science Certificate
- 💼 **Open to:** SWE internships and new opportunities

---

## 📂 Case studies

Production systems I've designed, built, and run. Each case study covers the problem, the key decisions, real bugs, and results.

<!--
  ADD A NEW CASE STUDY:
  1. Copy one <tr>...</tr> block below
  2. Change the repo link (2 places), image, title, description, and stack
  3. Put the 1280x640 image in this repo's images/ folder
  Newest or strongest work goes at the top.
-->

<table>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/sn-Victor/headless-storefront-case-study"><img src="images/storefront.png" alt="Headless retail and wholesale storefront case study"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/sn-Victor/headless-storefront-case-study">Headless Retail and Wholesale Storefront</a></h3>
      <p>Two Shopify stores served from one React codebase, with commercial account switching, merged online and in-store order history, and build-time prerendering for SEO. Passes Core Web Vitals on real visitor data.</p>
      <p><code>React</code> <code>TypeScript</code> <code>Shopify</code> <code>AWS</code></p>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/sn-Victor/team-messaging-platform-case-study"><img src="images/messenger.png" alt="Team messaging platform case study"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/sn-Victor/team-messaging-platform-case-study">Team Messaging Platform</a></h3>
      <p>Took over a broken web app and rebuilt it for web, iOS, and Android. A shared customer texting inbox for a 9-person team, built so a text never fails when the database link drops.</p>
      <p><code>Next.js</code> <code>React Native</code> <code>Bun</code> <code>tRPC</code> <code>Twilio</code></p>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/sn-Victor/accounting-automation-case-study"><img src="images/accounting.png" alt="Accounting automation pipeline case study"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/sn-Victor/accounting-automation-case-study">Accounting Automation Pipeline</a></h3>
      <p>Hundreds of vendor bills a month from inbox to QuickBooks Online, unattended. Every bill is read twice and only posts when both reads agree to the cent, with a native Mac app for the bookkeeper.</p>
      <p><code>Python</code> <code>Claude API</code> <code>QuickBooks API</code> <code>SwiftUI</code></p>
    </td>
  </tr>
</table>

## 🧪 Projects

Side projects and experiments.

<!--
  ADD A NEW PROJECT: uncomment the line below, copy it for each project, and fill it in.
  Keep descriptions to one line. Move a project up to Case studies once it has a full write-up.

| [Project name](https://github.com/sn-Victor/repo-name) | One line on what it does and why it's interesting | `Tech` `Tech` |
-->

| Project | What it is | Stack |
|---------|------------|-------|
| [Parity](https://github.com/sn-Victor/parity-pipeline) | Takes assets and cinematic shots from Maya and Blender through OpenUSD into Unreal Engine 5: shots bake into Level Sequences, one generated shader stays within 1/255 of a Python reference renderer, and 38 validation rules run in every app | `Python` `OpenUSD` `Maya` `Blender` `Unreal Engine 5` `HLSL` `GLSL` |
| [Pressure Crew](https://sn-victor.github.io/#pressure-crew) *(closed testing)* | Co-op Roblox power-washing game: crews of 1 to 4 take jobs, clean properties to 100%, and spend what they earn on gear, a crew van and cosmetics | `Luau` `Rojo` `Wally` `Lune` |
| Local AI phone agent *(in progress)* | Answers phone calls with an open-source LLM running on two local GPUs, tuned for low latency | `Twilio` `vLLM` `SGLang` `Qwen3` |

## 🧰 Stack

**Languages:** Python, C++, TypeScript, JavaScript, SQL, HLSL, GLSL, Luau, Swift

**Animation and cinematic pipeline:** Autodesk Maya (Python, mayaUSD, Viewport 2.0 shaders), Blender (Python API, add-ons, custom render engine), Unreal Engine 5 (Editor Python, Level Sequences, Material Instances, Blueprints)

**Graphics and USD:** OpenUSD (UsdGeom, UsdShade, UsdSkel, UsdLux), PBR shading, shader code generation, FBX, glTF, Alembic, NumPy

**Frontend:** React, Next.js, Tailwind CSS, React Native (Expo)

**Backend:** Node.js, Bun, tRPC, Hono, REST APIs, WebSockets

**Data:** PostgreSQL, SQL Server, SQLite

**Cloud and tools:** Git, GitHub Actions, pytest, Playwright, Docker, Linux, AWS (Amplify, CloudFront, S3, Route 53)

**AI:** Claude API, local LLM serving

## 📫 Contact

[LinkedIn](https://linkedin.com/in/victor-curran)
