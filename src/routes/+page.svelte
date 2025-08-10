<!-- VapeDeviceInterface.svelte -->
<script lang="ts">
  import { onMount, createEventDispatcher } from 'svelte';

  // Type definitions for device state
  export interface DeviceStatus {
    nicotineMg: number;
    iceLevel: number; // 0-5
    batteryPercent: number; // 0-100
    liquidPercent: number; // 0-100
    micActive: boolean;
    isCharging: boolean;
  }

  // Props for the component
  export interface VapeDeviceInterfaceProps {
    status: DeviceStatus;
    onSettingsClick?: () => void;
  }

  // Default state (used if no prop passed)
  export let status: DeviceStatus = {
    nicotineMg: 20,
    iceLevel: 2,
    batteryPercent: 85,
    liquidPercent: 60,
    micActive: false,
    isCharging: false
  };

  export let onSettingsClick: () => void = () => {};

  const dispatch = createEventDispatcher();

  // UI state
  let showSettings = false;
  let simulating = false;
  let simTimer: ReturnType<typeof setInterval> | null = null;

  function handleSettingsPointerDown() {
    dispatch('settings');
    if (onSettingsClick) onSettingsClick();
    showSettings = true;
  }

  // Persistence
  const STORAGE_KEY = 'vap:device-status:v1';
  onMount(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const parsed = JSON.parse(raw) as Partial<DeviceStatus>;
        status = { ...status, ...parsed };
      }
    } catch {}
  });

  $: persist(status);
  function persist(s: DeviceStatus) {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(s));
    } catch {}
  }

  // Simulation of battery/liquid drain and charging
  $: manageSimulation(simulating, status.isCharging);
  function manageSimulation(run: boolean, charging: boolean) {
    if (simTimer) {
      clearInterval(simTimer);
      simTimer = null;
    }
    if (!run) return;

    simTimer = setInterval(() => {
      status = {
        ...status,
        batteryPercent: Math.max(0, Math.min(100, status.batteryPercent + (charging ? +0.5 : -0.3))),
        liquidPercent: Math.max(0, Math.min(100, status.liquidPercent + (charging ? 0 : -0.2)))
      };
    }, 500);
  }

  function closeSettings() {
    showSettings = false;
  }

  // Format helper: truncate decimals and show with .0 suffix
  function fmt0(n: number): string {
    return `${Math.trunc(n)}.0`;
  }
</script>

<style>
  :root {
    --color-bg: hsl(220 10% 10%);
    --color-accent: hsl(50 100% 50%);
    --color-fg: hsl(0 0% 100%);
    --color-secondary: hsl(220 80% 60%);
    --color-battery: hsl(120 80% 50%);
    --color-liquid: hsl(200 80% 60%);
    --color-mic: hsl(340 80% 60%);
    --color-charging: hsl(50 100% 60%);
    --border-radius: 1.2rem;
    --device-width: 320px;
    --device-height: 540px;
  }

  .device {
    width: var(--device-width);
    height: var(--device-height);
    background: var(--color-bg);
    border-radius: var(--border-radius);
    box-shadow: 0 4px 32px hsl(220 10% 5% / 0.5);
    border: 4px solid var(--color-accent);
    display: grid;
    grid-template-rows: 60px 1fr 80px;
    grid-template-columns: 1fr;
    overflow: hidden;
    position: relative;
    color: var(--color-fg);
    font-family: 'Inter', 'Segoe UI', sans-serif;
  }

  .header {
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    padding: 0 1.2rem;
    background: linear-gradient(90deg, var(--color-accent) 0%, var(--color-secondary) 100%);
    font-weight: bold;
    font-size: 1.3rem;
    letter-spacing: 0.05em;
  }

  .brand {
    text-shadow: 0 2px 8px hsl(50 100% 50% / 0.3);
  }

  .settings {
    cursor: pointer;
    padding: 0.3rem 0.6rem;
    border-radius: 0.6rem;
    background: hsl(0 0% 100% / 0.08);
    transition: background 0.2s;
    border: none;
    font-size: 1.2rem;
    color: var(--color-fg);
  }
  .settings:active { background: hsl(50 100% 50% / 0.2); }

  .main {
    display: grid;
    grid-template-rows: 1fr 1fr;
    grid-template-columns: 1fr;
    gap: 0.8rem;
    padding: 1.2rem;
    background: linear-gradient(180deg, var(--color-secondary) 0%, var(--color-bg) 100%);
    position: relative;
  }

  .graphic { display: grid; place-items: center; position: relative; height: 100%; }

  .landscape {
    width: 90%;
    aspect-ratio: 2.2/1;
    background: linear-gradient(180deg, hsl(220 80% 60% / 0.7) 0%, hsl(220 10% 10% / 0.8) 100%);
    border-radius: 1.2rem;
    position: relative;
    overflow: hidden;
    display: grid;
    grid-template-rows: 1fr;
    grid-template-columns: 1fr;
  }

  .sphere {
    position: absolute;
    top: 18%;
    left: 50%;
    transform: translateX(-50%);
    width: 56px;
    height: 56px;
    background: radial-gradient(circle at 60% 40%, hsl(220 100% 80%), hsl(220 80% 60% / 0.7));
    border-radius: 50%;
    box-shadow: 0 0 24px hsl(220 80% 60% / 0.5);
    z-index: 10;
    animation: float 4s ease-in-out infinite;
  }
  @keyframes float { 0%,100%{ transform: translate(-50%,0);} 50%{ transform: translate(-50%,-6px);} }

  .gridlines {
    position: absolute;
    bottom: 0; left: 0;
    width: 100%; height: 60%; z-index: 0;
    transform: perspective(400px) rotateX(45deg) skewY(-5deg);
    transform-origin: bottom center;
  }

  .labels {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.2rem;
    margin-top: 0.6rem;
    font-size: 1.1rem;
    justify-items: center;
  }

  .label {
    background: hsl(0 0% 100% / 0.08);
    padding: 0.4rem 1.2rem;
    border-radius: 0.8rem;
    font-weight: 500;
    color: var(--color-fg);
    display: flex; align-items: center; gap: 0.5rem;
  }

  .indicators {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 0.8rem; margin-top: 1.2rem;
    justify-items: center; align-items: center;
  }

  .indicator { display: flex; flex-direction: column; align-items: center; font-size: 1rem; gap: 0.2rem; color: var(--color-fg); }

  .footer {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    align-items: center;
    background: linear-gradient(90deg, var(--color-bg) 0%, var(--color-secondary) 100%);
    padding: 0.8rem 1.2rem;
    font-size: 1.1rem;
    border-top: 2px solid var(--color-accent);
  }
  .footer-icon { display: flex; flex-direction: column; align-items: center; gap: 0.2rem; color: var(--color-fg); font-size: 1.2rem; }

  /* Settings drawer */
  .overlay { position: fixed; inset: 0; background: hsl(220 10% 5% / 0.6); backdrop-filter: blur(2px); display: grid; place-items: end center; }
  .drawer {
    width: 100%; max-width: 420px;
    background: hsl(220 10% 14%);
    color: var(--color-fg);
    border-top-left-radius: 16px; border-top-right-radius: 16px;
    padding: 1rem; box-shadow: 0 -8px 30px hsl(220 10% 2% / 0.5);
    animation: slideUp 200ms ease-out;
  }
  @keyframes slideUp { from { transform: translateY(12px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
  .row { display: grid; grid-template-columns: 1fr auto; gap: 1rem; align-items: center; padding: 0.5rem 0; }
  .controls { display: grid; gap: 0.75rem; margin-top: 0.5rem; }
  .drawer h3 { margin: 0.5rem 0 0.25rem; font-size: 1rem; letter-spacing: 0.04em; color: hsl(220 20% 85%); }
  .btnbar { display: flex; gap: 0.5rem; margin-top: 0.5rem; }
  .btn {
    background: hsl(0 0% 100% / 0.08);
    border: 1px solid hsl(0 0% 100% / 0.1);
    color: var(--color-fg);
    padding: 0.5rem 0.75rem; border-radius: 10px; cursor: pointer;
  }
  .btn.primary { background: var(--color-secondary); border-color: transparent; color: #000; font-weight: 600; }
  .switch { display: inline-flex; align-items: center; gap: 0.5rem; }
  .switch input { accent-color: var(--color-secondary); }
  .range { width: 100%; }

  /* Responsive container queries for device */
  @container (max-width: 400px) { .device { --device-width: 100vw; --device-height: 80vh; } }
</style>

<div class="device">
  <div class="header">
    <span class="brand">IJoy</span>
    <button class="settings" on:pointerdown={handleSettingsPointerDown} aria-label="Settings">⚙️</button>
  </div>
  <div class="main">
    <div class="graphic">
      <div class="landscape">
        <div class="sphere"></div>
        <svg class="gridlines" viewBox="0 0 320 80" width="100%" height="100%">
          <g stroke="rgba(135, 206, 235, 0.4)" stroke-width="1" fill="none" transform="skewY(-10) perspective(400px)">
            {#each Array.from({ length: 9 }) as _, i}
              <line x1={i * 40} y1={0} x2={i * 40} y2={80} />
            {/each}
            {#each Array.from({ length: 6 }) as _, i}
              <line x1={0} y1={i * 16} x2={320} y2={i * 16} />
            {/each}
          </g>
        </svg>
      </div>
    </div>
    <div>
      <div class="labels">
        <div class="label">NIC <span>{fmt0(status.nicotineMg)}mg</span></div>
        <div class="label">ICE <span>{fmt0(status.iceLevel)}</span></div>
      </div>
      <div class="indicators">
        <div class="indicator" title="Battery">
          <span style="color: var(--color-battery);">🔋</span>
          <span>{fmt0(status.batteryPercent)}%</span>
        </div>
        <div class="indicator" title="Liquid">
          <span style="color: var(--color-liquid);">💧</span>
          <span>{fmt0(status.liquidPercent)}%</span>
        </div>
        <div class="indicator" title="Microphone">
          <span style="color: var(--color-mic);">{status.micActive ? '🎤' : '🎙️'}</span>
          <span>{status.micActive ? 'On' : 'Off'}</span>
        </div>
        <div class="indicator" title="Charging">
          <span style="color: var(--color-charging);">{status.isCharging ? '⚡' : '🔌'}</span>
          <span>{status.isCharging ? 'Charging' : 'Idle'}</span>
        </div>
        <div class="indicator" title="Settings">
          <span>⚙️</span>
          <span>Settings</span>
        </div>
      </div>
    </div>
  </div>
  <div class="footer">
    <div class="footer-icon" title="Liquid">
      <span style="color: var(--color-liquid);">💧</span>
      <span>{fmt0(status.liquidPercent)}%</span>
    </div>
    <div class="footer-icon" title="Microphone">
      <span style="color: var(--color-mic);">{status.micActive ? '🎤' : '🎙️'}</span>
      <span>{status.micActive ? 'Active' : 'Muted'}</span>
    </div>
    <div class="footer-icon" title="Battery">
      <span style="color: var(--color-battery);">🔋</span>
      <span>{fmt0(status.batteryPercent)}%</span>
    </div>
  </div>
</div>

{#if showSettings}
  <div class="overlay" role="dialog" aria-modal="true" aria-label="Device settings" on:click={closeSettings}>
    <div class="drawer" on:click|stopPropagation>
      <div class="row" style="justify-content: space-between;">
        <h3>Settings</h3>
        <button class="btn" on:click={closeSettings} aria-label="Close">✖</button>
      </div>

      <div class="controls">
        <div>
          <label for="nic">Nicotine (mg)</label>
          <input id="nic" class="range" type="range" min="0" max="50" step="1" bind:value={status.nicotineMg} />
          <div>{fmt0(status.nicotineMg)} mg</div>
        </div>
        <div>
          <label for="ice">Ice level</label>
          <input id="ice" class="range" type="range" min="0" max="5" step="1" bind:value={status.iceLevel} />
          <div>{fmt0(status.iceLevel)}</div>
        </div>
        <div class="row">
          <label class="switch"><input type="checkbox" bind:checked={status.micActive} /> Mic active</label>
          <label class="switch"><input type="checkbox" bind:checked={status.isCharging} /> Charging</label>
        </div>
        <div class="btnbar">
          <button class="btn primary" on:click={() => (simulating = !simulating)}>{simulating ? 'Stop' : 'Start'} simulation</button>
          <button class="btn" on:click={() => (status = { ...status, batteryPercent: 100 })}>Full charge</button>
          <button class="btn" on:click={() => (status = { ...status, liquidPercent: 100 })}>Refill</button>
        </div>
      </div>
    </div>
  </div>
{/if}
