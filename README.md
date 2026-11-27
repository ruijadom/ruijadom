```ts
type Engineer = {
  location: string;
  role: string;
  stack: readonly string[];
  platforms: readonly ("web" | "desktop" | "mobile")[];
  workingOn: readonly string[];
  exploring: readonly string[];
  writingAt: `https://${string}`;
  sideProjects: Record<string, string>;
  offScreen: readonly string[];
  openTo: string;
};

const rui = {
  location: "Caminha, Portugal",
  role: "Frontend Engineer",
  stack: ["TypeScript", "React", "React Native", "Electron"],
  platforms: ["web", "desktop", "mobile"],
  workingOn: ["real-time comms (chat, softphone, video)", "design systems"],
  exploring: ["agentic engineering", "multi-agent pipelines", "WASM", "WebGPU"],
  writingAt: "https://ruijadom.com",
  sideProjects: {
    ramas: "Zed theme",
    devSpace: "tiny space game",
  },
  offScreen: ["running", "guitar"],
  openTo: "good conversations",
} as const satisfies Engineer;

export default rui;
```
