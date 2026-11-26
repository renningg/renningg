# Hi, I’m renning 👋

I build AI agents, visual workflow editors, and interactive canvases for creating images and video. I previously worked at Alibaba and now build software at an AI company.

![Two workflow paths meet at a canvas and branch into a timeline.](assets/workflow.svg)

## Currently exploring

When one conversation updates a memory, will another use the correction even if its chat history still contains the old value? And when two projects have different preferences, can an agent keep them straight?

## Selected open-source contributions

- **Agent memory evaluation** · I wrote a GOAT benchmark that follows a memory edit through indexing and checks which revision a second thread retrieves. An optional model replay tests whether the correction makes it into the answer. [Benchmark PR](https://github.com/goat-si/goat/pull/3922)
- **Electron packaging** · I updated GOAT’s macOS build so an Apple Silicon release compiles only the ARM launcher for Computer Use. Universal builds still include both architectures. [Landed change](https://github.com/goat-si/goat/pull/3861)
