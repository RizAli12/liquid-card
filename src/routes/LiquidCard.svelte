<script>
  // 1. Import the new Class (Capital 'S')
  import { Spring } from "svelte/motion";

  let { children, className = "" } = $props();

  /** @type {HTMLDivElement} */
  let card;

  // 2. Create Spring instances using 'new'
  // Note: These are NOT stores anymore, so we don't use $ later.
  const coords = new Spring(
    { x: 0, y: 0 },
    {
      stiffness: 0.04,
      damping: 0.2,
    },
  );

  const opacity = new Spring(0, {
    stiffness: 0.1,
    damping: 0.4,
  });

  /** @param {MouseEvent} e */
  function handleMove(e) {
    if (!card) return;
    const rect = card.getBoundingClientRect();

    // 3. Update by setting .target (No .set() method)
    coords.target = {
      x: e.clientX - rect.left,
      y: e.clientY - rect.top,
    };
    opacity.target = 1;
  }

  function handleLeave() {
    opacity.target = 0;
  }
</script>

<div
  bind:this={card}
  class="liquid-card {className}"
  onmousemove={handleMove}
  onmouseleave={handleLeave}
  role="presentation"
  style="
		/* 4. Access values via .current (Remove the $) */
		--x: {coords.current.x}px;
		--y: {coords.current.y}px;
		--opacity: {opacity.current};
		--spotlight-size: 500px;
		--border-color: oklch(0.8 0.1 240);
	"
>
  <div class="glow-layer"></div>
  <div class="card-content">
    {@render children()}
  </div>
</div>

<style>
  .liquid-card {
    position: relative;
    border-radius: 16px;
    background: #323232;
    padding: 2px;
    overflow: hidden;
    isolation: isolate;
    cursor: default;
    
    transition: transform 0.2s ease;
  }

  .glow-layer {
    position: absolute;
    inset: 0;
    z-index: 1;
    opacity: var(--opacity);
    background: radial-gradient(
      var(--spotlight-size) circle at var(--x) var(--y),
      var(--border-color) 0%,
      transparent 45%
    );
   
    will-change: opacity;
    pointer-events: none;
  }

  .card-content {
    position: relative;
    z-index: 2;
    background: #111111;
    border-radius: 15px;
    height: 100%;
    padding: 2rem;
  }

  .card-content::before {
    content: "";
    position: absolute;
    inset: 0;
    z-index: -1;
    border-radius: inherit;
    background: radial-gradient(
      800px circle at var(--x) var(--y),
      rgba(255, 255, 255, 0.06),
      transparent 40%
    );
    opacity: var(--opacity);
  }
</style>
