::: Long project :::

It will a GUI simple => with agent Luna which you can connect to any LLM via API key and use it.
will handle everything agent loop skills, task, to-do, planing all agentic dev stuff feature
## High level aims of project
- Give more control of code to the programmer by providing skill, graphs and ask many many question no guessing what to do by AI => everything explicit and clear
- that is opinionated way of using LLM for fast save and controlled development(analogies to controlled nuclear reaction)
## Step 1
It is supposed to be a great GUI before we add any agent features on top 

---
Question
- how to make GUI for all platforms accessible => cross platform more importantly work with my arch Linux also
  - Use **Rust + GPUI** for the GUI, **embed Neovim via msgpack-RPC**
  - Skip Electron (Chromium RAM/disk bloat) and Tauri (WebKitGTK on Arch Linux Wayland lacks true native text-rendering performance).
- how to distribute 1 file and get working in all places 
  - **one self-contained binary per OS** (with an **AUR package + AppImage** for Arch Linux) rather than trying to force a single cross-OS executable.

---
Requirements functional
- should have all every each and every key binding that is in nvim
- fast motion and minimal NO BLOT ALLOWED => run what is required and make sure have performance at place

---
Requirement Non-functional
- salable code
- clean and follow standard design pattern and principle
- no single file is tightly coupled 
- very plug and play design

---
![[Pasted image 20261212152528.png]]
- **`meow-core`**: Defines editor traits (`Buffer`, `Command`, `Event`, `Plugin`). Zero GUI or LLM dependencies.
    
- **`meow-engine`**: Implements `meow-core` using either `nvim --embed` over msgpack-RPC or a custom rope + Vim keymap engine. Swappable later without touching UI code.
    
- **`meow-ui`**: Your GPUI (or Iced) window, renderer, and layout. Dispatches typed actions to `meow-core` and renders state updates.
    
- **`meow-luna`**: Plugs in during Step 2 via the `Plugin` trait—subscribing to buffer/file events, registering custom UI panels, and running your provider-agnostic LLM loop (skills, todos, planning) completely decoupled from editor rendering.
## Version 1
### target
- make a text editor that just works
- need to have nvim binding in it
will use GPUI
now just work on the text editor side of things.
skills
```bash
npx skills add longbridge/gpui-kit
npx skills add cnwzhu/gpui-skills --skill gpui-elements
npx skills add cnwzhu/gpui-skills --skill gpui-troubleshooting
npx skills add leonardomso/rust-skills
npx skills add mrpointer/dotfiles --skill configuring-github-actions
```
start scaffolding the project
for control
```bash
npx skills@latest add mattpocock/skills --skill=grill-me --skill=grilling --skill=grill-with-docs
```
#### Scaffolding
done now setup and make this working application
making first build
![[Pasted image 20261212233151.png]]
opened a black window 
![[Pasted image 20261213132045.png]]
now try to make other color
will be making a minimal text editor from scratch.
initial version(mostly broken)
![[Pasted image 20261213194108.png]]
basically working 
![[Pasted image 20261214000140.png]]
now working on file system and nvim shortcuts
```bash
npx skills add dammyjay93/interface-design --skill interface-design
npx skills add anthropics/skills --skill frontend-design
npx skills add superplanehq/superplane --skill clean-code
```

63/63 passing against real `nvim v0.13.0`

need more skills
```bash
npx skills add dammyjay93/interface-design --skill interface-design
```
It should be use able and fun to use on daily bases
## Version 2
now it is a good text editor now need to have the AI in the mix.
##### Do's
- need to make as many things deterministic as possible.
- AI should never speak or think on you behave.(you should own you idea not a blind token-maxing).
- It should ask before making any decision of what every magnitude.
- will have feature like
	- prompt proxy => write a prompt and click prompt proxy it will take all resource(like project screenshots) and original prompt give to an agent whose has all skills to make the best prompt and that made prompt is passed to main agent
	- Image: take image and screenshots and make videos of workflow of the project so can attach in PR description and anything else for smooth work flow 
	- Human : feed it with text written by you like all you obsidian notes it will make a skill of you language and then, when need to reply to some one it will draft a message based on you language and context(which should be editable and before sending) => mainly used for GitHub reply and stuff
- 
##### Don't's
- AI slop factor => because LLM will make the most generic things which where never part of plan
##### How will achieve this
- Skill using skill prompt proxy and timely check using deterministic code.
- will have a market place for skill so, user can put there own skill
- To get a LLM via `BYOK`(bring your own key) and will integrate all the RAG and system around that raw LLM.
- Will embrace multi-agent by making modular code => different agent work on different part of the code like UI, backend, infra etc(strict determininstic code to prevent agent from interferance)
- Multiple agent fight for same resource like edit a file and trapped in `sed` loop ==>> make them coordinate using deterministic code.
















![[Pasted image 20261224193451.png]]