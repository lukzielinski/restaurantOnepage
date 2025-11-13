<script>
  import Router from 'svelte-spa-router';
  import './app.css';
  import '@tailwindplus/elements';
  

  const routes = {     
  };
</script>

<main class="min-h-screen">
  <Router {routes} />
  <button class="btn btn-xs">Xsmall</button>
  <button class="btn btn-xl">Xlarge</button>
  <button class="btn btn-warning">Warning</button>
  <div class="chat chat-start">
  <div class="chat-bubble">
    It's over Anakin,
    <br />
    I have the high ground.
  </div>
</div>
<div class="chat chat-end">
  <div class="chat-bubble">You underestimate my power!</div>
</div>
</main>

<style lang="postcss">
  @import "tailwindcss";
  @plugin "daisyui";
</style>