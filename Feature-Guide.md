# Feature guide

### Shape the material simulation
Choose an assembly style under **Lifecycle & Break → Assemble**; new settings default to Fall. Use the offline sandbox to observe material breakup and collisions. In **Advanced → Material & Reaction Overrides**, edit a draft then Apply Overrides to activate it. Settings → Access controls role-based matter access and Bits intensity.

### Add your own emotes
Open **Emotes → Custom Emotes**. Enter a replacement code and HTTPS image URL or upload an image; click Add Emote. Custom text matches work across Twitch/Kick, while supplied native emote ranges take precedence.

### Tune the browser source
Append `?stats=true` for a frame-rate readout. Start with a small particle workload and test under chat load. WebGPU is preferred when available, WebGL is the fallback. Local Vite offers the local Kick relay; static Pages builds do not. Keep credentials outside the public build's exposed environment variable namespace.

## Detailed references

- [README](https://github.com/myrqyry/hitumote/blob/f563631a255bc3f868af8b0002e2ac9bb46c42d3/README.md)

---

Documented against [public source f563631](https://github.com/myrqyry/hitumote/tree/f563631a255bc3f868af8b0002e2ac9bb46c42d3) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/hitumote/blob/main/README.md).
