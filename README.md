<!--
  GitHub Profile README for dugalcedo
  Commit this file as README.md on the default branch of a public repo named
  exactly github.com/dugalcedo/dugalcedo. GitHub will auto-pin it to your profile.
-->

<h1 align="center">Dug Alcedo</h1>

<p align="center">
  Web developer based in Stockholm, Sweden. Fluent in English and Swedish.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to%20work-2ea043?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117" alt="Open to work">
  <img src="https://img.shields.io/badge/Freelance-Available-0969da?style=for-the-badge&labelColor=0d1117" alt="Freelance available">
  <img src="https://img.shields.io/badge/Stockholm-6e7681?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=0d1117" alt="Stockholm">
</p>

<p align="center">
  <a href="https://dug.wtf">dug.wtf</a> ·
  <a href="mailto:dougalcedo@gmail.com">dougalcedo@gmail.com</a> ·
  <a href="https://linkedin.com/in/dalcedo">LinkedIn</a>
</p>

---

## Tech

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat&logo=svelte&logoColor=white" alt="Svelte">
  <img src="https://img.shields.io/badge/SvelteKit-FF3E00?style=flat&logo=svelte&logoColor=white" alt="SvelteKit">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Bun-000000?style=flat&logo=bun&logoColor=white" alt="Bun">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Mongoose-880000?style=flat&logo=mongoose&logoColor=white" alt="Mongoose">
  <img src="https://img.shields.io/badge/Drizzle-C5F74F?style=flat&logo=drizzle&logoColor=black" alt="Drizzle">
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white" alt="Zod">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white" alt="Vercel">
</p>

---

## Featured project

### [`@dugalcedo/moose`](https://github.com/dugalcedo/moose)

A minimal toolkit for full-stack SvelteKit. Server-side request handling, reactive fetching, and form state — with Zod validation and end-to-end type inference. Svelte 5.

```ts
// Typed server endpoint
export const POST = defineHandler({
    body: z.object({ x: z.number(), y: z.number() }),
    handler: async (evt) => {
        return { json: { result: evt.body.x + evt.body.y } }
    }
})

// Inferred on the client — no duplication, no drift
export type MathInput  = typeof POST.inferInput
export type MathResult = typeof POST.inferOutput
```

<a href="https://github.com/dugalcedo/moose">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=moose&theme=github_dark&hide_border=true&bg_color=0d1117" alt="moose">
</a>

---

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/dugwtf">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=dugwtf&theme=github_dark&hide_border=true&bg_color=0d1117" alt="dugwtf">
      </a>
      <p>Personal site, production app. SvelteKit + TypeScript + Drizzle, deployed on Vercel. <a href="https://dug.wtf">dug.wtf</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/american_ales_json">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=american_ales_json&theme=github_dark&hide_border=true&bg_color=0d1117" alt="american_ales_json">
      </a>
      <p>Typed JSON dataset: 700 pale ales from 232 American breweries, with generated pricing derived from Untappd ratings.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/react-blackjack">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=react-blackjack&theme=github_dark&hide_border=true&bg_color=0d1117" alt="react-blackjack">
      </a>
      <p>Blackjack built with React + TypeScript + Vite. <a href="https://react-blackjack-topaz.vercel.app">Live demo</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/geomoose">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=geomoose&theme=github_dark&hide_border=true&bg_color=0d1117" alt="geomoose">
      </a>
      <p>REST Countries explorer with search, region filter, and light/dark mode. Frontend Mentor challenge. <a href="https://geo.dug.wtf">geo.dug.wtf</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/pong">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=pong&theme=github_dark&hide_border=true&bg_color=0d1117" alt="pong">
      </a>
      <p>Pong in vanilla JavaScript, with sound. <a href="https://dugpong.vercel.app">dugpong.vercel.app</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/gameoflife">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=gameoflife&theme=github_dark&hide_border=true&bg_color=0d1117" alt="gameoflife">
      </a>
      <p>Conway's Game of Life implemented in JavaScript.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dugalcedo/node-weather">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=dugalcedo&repo=node-weather&theme=github_dark&hide_border=true&bg_color=0d1117" alt="node-weather">
      </a>
      <p>Weather app built on Node.js.</p>
    </td>
    <td width="50%" valign="top">
      <!-- Spare slot — add another repo here later or leave empty. -->
      &nbsp;
    </td>
  </tr>
</table>

---

## Stats

<p align="center">
  <a href="https://github.com/dugalcedo">
    <img height="180" src="https://github-readme-stats.vercel.app/api?username=dugalcedo&show_icons=true&count_private=true&theme=github_dark&hide_border=true&bg_color=0d1117" alt="GitHub stats">
  </a>
  <a href="https://github.com/dugalcedo">
    <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dugalcedo&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&langs_count=8" alt="Top languages">
  </a>
</p>

<p align="center">
  <a href="https://github.com/dugalcedo">
    <img src="https://streak-stats.demolab.com?user=dugalcedo&theme=github-dark-blue&hide_border=true&background=0d1117" alt="GitHub streak">
  </a>
</p>

<p align="center">
  <a href="https://github.com/dugalcedo">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=dugalcedo&theme=github-dark&hide_border=true&bg_color=0d1117&color=58a6ff&line=58a6ff&point=ffffff&area=true&area_color=1f6feb" alt="Contribution activity graph">
  </a>
</p>
