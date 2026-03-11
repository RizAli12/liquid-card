
<script>
    import LiquidCard from "./LiquidCard.svelte";
</script>

<section>
     <div class="grid-container">
    <!-- Card 1 -->
    <LiquidCard>
      <div class="icon-box">💧</div>
      <h3>Fluid Physics</h3>
      <p>
        Unlike standard CSS hover effects, this light source has mass and
        momentum using Svelte Springs.
      </p>
    </LiquidCard>

    <!-- Card 2 -->
    <LiquidCard>
      <div class="icon-box">⚡</div>
      <h3>Zero Lag</h3>
      <p>
        Logic runs in JS, rendering runs in CSS variables. Silky smooth 60fps
        even on mobile.
      </p>
    </LiquidCard>

    <!-- Card 3 -->
    <LiquidCard>
      <div class="icon-box">🎨</div>
      <h3>Pure CSS Scope</h3>
      <p>
        No Tailwind required. Drop this component into any Svelte 5 project and
        it just works.
      </p>
    </LiquidCard>
  </div>
 
        <!-- <h2>Project 1: Fluid Physics</h2>
        <div class="container">
            <LiquidCard><h3>Hover Me</h3></LiquidCard>
        </div> -->
    </section>

    <style>
        .grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
    max-width: 1200px;
    width: 100%;
  }

  /* Content Styling */
  h3 {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 1rem 0 0.5rem 0;
    color: #fff;
  }

  p {
    font-size: 0.95rem;
    line-height: 1.6;
    color: #a1a1aa;
    margin: 0;
  }

  .icon-box {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 48px;
    height: 48px;
    background: #1a1a1a;
    border-radius: 12px;
    font-size: 1.5rem;
    border: 1px solid #333;
  }
    </style>