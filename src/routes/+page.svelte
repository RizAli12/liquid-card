<script>
  import LiquidWrap from "./liquidWrap.svelte";
</script>

<main>
  <section>
    <LiquidWrap />
  </section>
  <div class="divider"></div>
</main>

<style>
  /* Page Layout Styling */
  :global(body) {
    background: #111;
    color: #fff;
    font-family: sans-serif;
    margin: 0;
  }
  main {
    padding: 4rem 2rem;
    max-width: 1000px;
    margin: 0 auto;
  }
 
  .divider {
    height: 1px;
    background: #333;
    margin: 4rem 0;
  }
  :global(body) {
    background-color: #050505;
    color: #ffffff;
    font-family: "Inter", sans-serif;
    margin: 0;
  }

  main {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 2rem;
  }
</style>
